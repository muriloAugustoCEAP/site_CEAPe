<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Carrinho Seguidor de Linha - Passo a Passo</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background-color: #f0f0f0;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    h2 {
      color: #333;
    }
    .card {
      background-color: #fff;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      margin-bottom: 20px;
    }
    pre {
      background-color: #eee;
      padding: 10px;
      border-radius: 5px;
      overflow-x: auto;
    }
  </style>
</head>
<body>

  <h1>Carrinho Seguidor de Linha</h1>

  <div class="card">
    <h2>Materiais Necessários</h2>
    <ul>
      <li>1 Arduino Uno ou Nano</li>
      <li>1 Ponte H (L298N)</li>
      <li>2 Motores DC</li>
      <li>1 Módulo sensor de linha (2 sensores IR)</li>
      <li>1 Chassi com rodas e rodinha livre</li>
      <li>Fios jumper</li>
      <li>Bateria 6V a 9V</li>
    </ul>
  </div>

  <div class="card">
    <h2>Passo a Passo</h2>
    <ol>
      <li>Monte o chassi e prenda os motores.</li>
      <li>Conecte os motores à ponte H.</li>
      <li>Ligue a ponte H e o Arduino (GNDs em comum).</li>
      <li>Conecte os sensores de linha aos pinos digitais do Arduino.</li>
      <li>Alimente o circuito e teste os motores individualmente.</li>
      <li>Envie o código abaixo para o Arduino.</li>
    </ol>
  </div>

  <div class="card">
    <h2>Código Arduino</h2>
    <pre>
const int sensorEsq = 2;
const int sensorDir = 3;
const int in1 = 5;
const int in2 = 6;
const int in3 = 9;
const int in4 = 10;

void setup(){
  pinMode(sensorEsq, INPUT);
  pinMode(sensorDir, INPUT);
  pinMode(in1, OUTPUT);
  pinMode(in2, OUTPUT);
  pinMode(in3, OUTPUT);
  pinMode(in4, OUTPUT);
}

void loop(){
  int e = digitalRead(sensorEsq);
  int d = digitalRead(sensorDir);

  if(e == 1 && d == 1){
    frente();
  } else if(e == 0 && d == 1){
    esquerda();
  } else if(e == 1 && d == 0){
    direita();
  } else {
    parar();
  }
}

void frente(){
  digitalWrite(in1, HIGH);
  digitalWrite(in2, LOW);
  digitalWrite(in3, HIGH);
  digitalWrite(in4, LOW);
}

void esquerda(){
  digitalWrite(in1, LOW);
  digitalWrite(in2, HIGH);
  digitalWrite(in3, HIGH);
  digitalWrite(in4, LOW);
}

void direita(){
  digitalWrite(in1, HIGH);
  digitalWrite(in2, LOW);
  digitalWrite(in3, LOW);
  digitalWrite(in4, HIGH);
}

void parar(){
  digitalWrite(in1, LOW);
  digitalWrite(in2, LOW);
  digitalWrite(in3, LOW);
  digitalWrite(in4, LOW);
}
    </pre>
  </div>

  <div class="card">
    <h2>Dica</h2>
    <p>Teste o carrinho em uma pista com fita isolante preta sobre fundo branco. Ajuste a posição dos sensores e a lógica (HIGH/LOW) se o comportamento estiver invertido.</p>
  </div>

</body>
</html>
