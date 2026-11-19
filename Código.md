/**
  Robô nav (desvia obstáculos)
  @authors  JOÃO, TAINARA E CLAYTON
  @version 1.0
  @link  https://github.com/JCR7-2696/Robo-nav
*/

// Sensor ultrassônico
#define echo 11  // Recebe o pulso
#define trig 12  // Envia o pulso

// LED indicador
#define led 13

// Motores
#define M1A 5   // Motor esquerdo
#define M1B 6   // Motor esquerdo
#define M2A 9   // Motor direito
#define M2B 10  // Motor direito

// Variáveis para ajuste de velocidade
int velM1 = 255; // Velocidade do motor M1 (0 a 255)
int velM2 = 255; // Velocidade do motor M2 (0 a 255)

void setup() {
  pinMode(led, OUTPUT);
  pinMode(trig, OUTPUT);
  pinMode(echo, INPUT);

  pinMode(M1A, OUTPUT);
  pinMode(M1B, OUTPUT);
  pinMode(M2A, OUTPUT);
  pinMode(M2B, OUTPUT);

  Serial.begin(9600); // Teste do sonar (provisório)
}

void loop() {
  // Executa a função ping
  int distancia = ping();

  Serial.print(distancia);
  Serial.println(" cm");

  delay(60); // 60 ms entre leituras para evitar eco residual

  // Lógica principal
  if (distancia < 30) {
    digitalWrite(led, HIGH);
    parar();

    delay(1000); // Fica parado por 1 segundo

    direita(); // Gira no sentido horário
    delay(300); // Por 300 ms
  } else {
    digitalWrite(led, LOW);
    frente();
  }
}

// Função para ler o sensor e retornar o valor em cm
int ping() {
  // Inicia o TRIG desligado
  digitalWrite(trig, HIGH);
  delayMicroseconds(10);
  digitalWrite(trig, LOW);

  // Lê o tempo de duração do retorno no ECHO
  long duracao = pulseIn(echo, HIGH);

  // Converte para centímetros
  int distancia = duracao / 58.0;

  // Retorna o valor da distância em cm
  return distancia;
}

// Função para mover o robô para frente
void frente() {
  analogWrite(M1A, velM1);
  analogWrite(M1B, 0);
  analogWrite(M2A, velM2);
  analogWrite(M2B, 0);
}

// Função para mover o robô de ré
void re() {
  analogWrite(M1B, velM1);
  analogWrite(M1A, 0);
  analogWrite(M2B, velM2);
  analogWrite(M2A, 0);
}

// Função para girar o robô no sentido horário
void direita() {
  analogWrite(M1B, velM1);
  analogWrite(M1A, 0);
  analogWrite(M2A, velM2);
  analogWrite(M2B, 0);
}

// Função para girar o robô no sentido anti-horário
void esquerda() {
  analogWrite(M1A, velM1);
  analogWrite(M1B, 0);
  analogWrite(M2B, velM2);
  analogWrite(M2A, 0);
}

// Função para parar o robô
void parar() {
  analogWrite(M1A, 0);
  analogWrite(M1B, 0);
  analogWrite(M2A, 0);
  analogWrite(M2B, 0);
}