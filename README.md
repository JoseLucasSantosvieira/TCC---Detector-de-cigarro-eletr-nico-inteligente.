//Código usado, configurado na Arduino IDE (C++)
#include <WiFi.h>                 // Permite conectar o ESP32 à rede Wi-Fi.
#include <WebServer.h>            // Cria um servidor HTTP para receber solicitações.
#include <WiFiUdp.h>               // Permite enviar anúncios UDP para localizar o detector.
#include "soc/soc.h"                // Contém definições de registradores do ESP32.
#include "soc/rtc_cntl_reg.h"       // Permite acessar o registrador de Brownout.

// ==================================================
// CONFIGURAÇÕES DA REDE WI-FI
// ==================================================

// Nome e senha da rede à qual o ESP32 será conectado.
const char* ssid = "Nome da rede wi-fi";
const char* password = "Senha da rede wi-fi";

// Cria o servidor web na porta 80.
WebServer server(80);

// Cria o objeto responsável pela comunicação UDP.
WiFiUDP udpDescoberta;

// Porta utilizada pelo aplicativo para localizar o detector.
const unsigned int PORTA_UDP = 4210;

// Intervalo entre os anúncios enviados pela rede: 3 segundos.
const unsigned long INTERVALO_UDP = 3000;

// Armazena o horário do último anúncio UDP.
unsigned long ultimoAnuncio = 0;


// ==================================================
// DEFINIÇÃO DOS PINOS DO ESP32
// ==================================================

// Entrada analógica conectada à saída do sensor MQ-2.
const int PINO_SENSOR = 34;

// Saída digital que controla o buzzer.
const int PINO_BUZZER = 25;

// LEDs que indicam visualmente o estado do ambiente.
const int LED_VERDE = 26;       // Estado normal: ar seguro.
const int LED_AMARELO = 27;     // Estado médio/atenção: possível fumaça.
const int LED_VERMELHO = 32;    // Estado crítico: perigo.


// ==================================================
// LIMITES DE LEITURA DO SENSOR
// ==================================================

// Normal: 0 até 1000
// Médio (Atenção): acima de 1000 (até 1799)
// Crítico: a partir de 1800
const int LIMITE_ATENCAO = 1000;
const int LIMITE_CRITICO = 3000;

// Valores de retorno com histerese para evitar trocas rápidas
// quando a leitura oscila perto do limiar.
const int RETORNO_CRITICO = 1500;
const int RETORNO_NORMAL = 900;

// A nova condição precisa permanecer por 1,5 segundo
// antes de ser confirmada.
const unsigned long TEMPO_CONFIRMACAO = 1500;


// ==================================================
// VARIÁVEIS DE CONTROLE
// ==================================================

// Guarda a última leitura média do sensor MQ-2.
int leituraGlobal = 0;

// Estados do detector:
// 0 = NORMAL (0 até 1000)
// 1 = MÉDIO / ATENÇÃO (> 1000 até 1799)
// 2 = CRÍTICO (>= 1800)

// Estado que está atualmente ativo no detector.
int estadoAtual = 0;

// Estado que está sendo avaliado para uma possível mudança.
int estadoCandidato = 0;

// Texto que descreve a situação do ambiente.
String statusGlobal = "Ar Seguro.";

// Controla o intervalo entre as leituras do sensor.
unsigned long ultimaLeitura = 0;

// Marca o início da contagem de confirmação de um novo estado.
unsigned long inicioCandidato = 0;

// Controla o intervalo entre as alternâncias do buzzer.
unsigned long ultimaAlternanciaBuzzer = 0;

// Faz uma nova leitura do sensor a cada 200 milissegundos.
const unsigned long INTERVALO_LEITURA = 200;

// Faz o buzzer alternar a cada 200 milissegundos.
const unsigned long INTERVALO_BUZZER = 200;

// Informa se o buzzer está ligado ou desligado.
bool buzzerLigado = false;


// ==================================================
// CONTROLE DOS LEDs E DO ESTADO DO DETECTOR
// ==================================================

void aplicarEstado(int novoEstado) {

  // Se o estado solicitado já estiver ativo, não faz nada.
  // Isso evita desligar e acender os LEDs repetidamente.
  if (novoEstado == estadoAtual) {
    return;
  }

  // Atualiza o estado atual do detector.
  estadoAtual = novoEstado;

  // Apaga os três LEDs antes de selecionar o novo estado.
  // Assim, somente o LED correspondente ficará aceso.
  digitalWrite(LED_VERDE, LOW);
  digitalWrite(LED_AMARELO, LOW);
  digitalWrite(LED_VERMELHO, LOW);

  // Desliga o buzzer ao mudar de estado.
  digitalWrite(PINO_BUZZER, LOW);
  buzzerLigado = false;

  // Estado 0: ambiente normal (0 até 1000).
  if (estadoAtual == 0) {
    digitalWrite(LED_VERDE, HIGH);
    statusGlobal = "Ar Seguro.";
  }

  // Estado 1: condição média / atenção.
  else if (estadoAtual == 1) {
    digitalWrite(LED_AMARELO, HIGH);
    statusGlobal = "Alerta!";
  }

  // Estado 2: condição crítica (>= 1800).
  else {
    digitalWrite(LED_VERMELHO, HIGH);
    statusGlobal = "PERIGO: FUMACA!";
  }

  // Registra a mudança de estado no Monitor Serial.
  Serial.print("MUDANCA CONFIRMADA: ");
  Serial.print(estadoAtual);
  Serial.print(" | ");
  Serial.println(statusGlobal);
}


// ==================================================
// CÁLCULO DO ESTADO DESEJADO E HISTERESE
// ==================================================

int calcularEstadoDesejado(int leitura) {

  // Se estiver em estado crítico (2), mantém enquanto acima de RETORNO_CRITICO.
  if (estadoAtual == 2) {
    if (leitura > RETORNO_CRITICO) {
      return 2;
    }
    if (leitura > RETORNO_NORMAL) {
      return 1;
    }
    return 0;
  }

  // Se estiver em médio/atenção (1), sobe para 2 em LIMITE_CRITICO ou volta para 0 em RETORNO_NORMAL.
  if (estadoAtual == 1) {
    if (leitura >= LIMITE_CRITICO) {
      return 2;
    }
    if (leitura <= RETORNO_NORMAL) {
      return 0;
    }
    return 1;
  }

  // Se estiver em normal (0), avalia os limites de subida.
  if (leitura >= LIMITE_CRITICO) {
    return 2;
  }
  if (leitura > LIMITE_ATENCAO) {
    return 1;
  }

  return 0;
}


// ==================================================
// ENDPOINT /estado — COMUNICAÇÃO COM O APLICATIVO
// ==================================================

void enviarEstado() {
  server.sendHeader("Cache-Control", "no-store");
  server.send(200, "text/plain", String(estadoAtual));
}


// ==================================================
// ENDPOINT /status — INFORMAÇÕES PARA DIAGNÓSTICO
// ==================================================

void enviarStatus() {
  String json = "{";
  json += "\"leitura\":" + String(leituraGlobal) + ",";
  json += "\"nivel\":" + String(estadoAtual) + ",";
  json += "\"estado\":\"" + statusGlobal + "\"";
  json += "}";

  server.sendHeader("Cache-Control", "no-store");
  server.send(200, "application/json", json);
}


// ==================================================
// PÁGINA WEB DO DETECTOR
// ==================================================

void enviarPaginaWeb() {
  String pagina =
    "<!DOCTYPE html><html><head><meta charset='UTF-8'>"
    "<meta name='viewport' content='width=device-width, initial-scale=1'>"
    "<meta http-equiv='refresh' content='2'>"
    "<title>Monitor de Fumaca</title>"
    "<style>"
    "body{font-family:Arial;text-align:center;background:#f4f4f4;padding:20px}"
    ".card{background:white;padding:30px;border-radius:15px;"
    "max-width:400px;margin:auto;box-shadow:0 4px 8px #ccc}"
    ".valor{font-size:48px;font-weight:bold}"
    ".status{font-size:24px;font-weight:bold;padding:12px;border-radius:8px}";

  if (estadoAtual == 0) {
    pagina += ".status{background:#d4edda;color:#155724}";
  } else if (estadoAtual == 1) {
    pagina += ".status{background:#fff3cd;color:#856404}";
  } else {
    pagina += ".status{background:#f8d7da;color:#721c24}";
  }

  pagina += "</style></head><body>";
  pagina += "<div class='card'><h1>Sensor de Fumaca</h1>";
  pagina += "<div class='valor'>" + String(leituraGlobal) + "</div>";
  pagina += "<div class='status'>" + statusGlobal + "</div>";
  pagina += "<p>Estado: " + String(estadoAtual) + "</p>";
  pagina += "</div></body></html>";

  server.send(200, "text/html", pagina);
}


// ==================================================
// DESCOBERTA AUTOMÁTICA DO DETECTOR POR UDP
// ==================================================

void anunciarDetector() {
  if (WiFi.status() != WL_CONNECTED) {
    return;
  }

  if (millis() - ultimoAnuncio < INTERVALO_UDP) {
    return;
  }

  ultimoAnuncio = millis();

  udpDescoberta.beginPacket(IPAddress(255, 255, 255, 255), PORTA_UDP);
  udpDescoberta.print("DETECTOR_FUMACA|");
  udpDescoberta.print(WiFi.macAddress());
  udpDescoberta.print("|");
  udpDescoberta.print(WiFi.localIP().toString());
  udpDescoberta.print("|80");
  udpDescoberta.endPacket();
}


// ==================================================
// SETUP — INICIALIZAÇÃO DO SISTEMA
// ==================================================

void setup() {
  WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0);

  Serial.begin(115200);
  analogReadResolution(12);

  pinMode(PINO_SENSOR, INPUT);
  pinMode(PINO_BUZZER, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_AMARELO, OUTPUT);
  pinMode(LED_VERMELHO, OUTPUT);

  digitalWrite(PINO_BUZZER, LOW);
  digitalWrite(LED_VERDE, LOW);
  digitalWrite(LED_AMARELO, LOW);
  digitalWrite(LED_VERMELHO, LOW);

  Serial.println();
  Serial.println("Iniciando detector de fumaca...");

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(250);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("Wi-Fi conectado!");
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());
  Serial.print("MAC: ");
  Serial.println(WiFi.macAddress());

  udpDescoberta.begin(PORTA_UDP);

  server.on("/", HTTP_GET, enviarPaginaWeb);
  server.on("/estado", HTTP_GET, enviarEstado);
  server.on("/status", HTTP_GET, enviarStatus);
  server.begin();

  estadoAtual = -1;
  aplicarEstado(0);

  estadoCandidato = 0;
  inicioCandidato = 0;

  Serial.println("Servidor HTTP iniciado.");
  Serial.println("Endpoint do app: /estado");
  Serial.println("Descoberta UDP ativa na porta 4210.");
}


// ==================================================
// LOOP — EXECUÇÃO CONTÍNUA
// ==================================================

void loop() {
  server.handleClient();
  anunciarDetector();

  if (millis() - ultimaLeitura >= INTERVALO_LEITURA) {
    ultimaLeitura = millis();

    long soma = 0;
    for (int i = 0; i < 30; i++) {
      soma += analogRead(PINO_SENSOR);
      delay(2);
    }

    leituraGlobal = soma / 30;
    int desejado = calcularEstadoDesejado(leituraGlobal);

    if (desejado == estadoAtual) {
      estadoCandidato = estadoAtual;
      inicioCandidato = 0;
    } else {
      if (desejado != estadoCandidato) {
        estadoCandidato = desejado;
        inicioCandidato = millis();
      } else if (inicioCandidato != 0 &&
               millis() - inicioCandidato >= TEMPO_CONFIRMACAO) {
        aplicarEstado(estadoCandidato);
        inicioCandidato = 0;
      }
    }

    Serial.print("Leitura: ");
    Serial.print(leituraGlobal);
    Serial.print(" | Estado atual: ");
    Serial.println(estadoAtual);
  }

  if (estadoAtual == 2) {
    if (millis() - ultimaAlternanciaBuzzer >= INTERVALO_BUZZER) {
      ultimaAlternanciaBuzzer = millis();
      buzzerLigado = !buzzerLigado;
      digitalWrite(PINO_BUZZER, buzzerLigado ? HIGH : LOW);
    }
  } else {
    buzzerLigado = false;
    digitalWrite(PINO_BUZZER, LOW);
  }

  server.handleClient();
}
