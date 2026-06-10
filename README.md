# Sistema IoT para Monitoramento de Cápsula Espacial
Global Solution 2026 / 1º Semestre - FIAP
Disciplina: Ciência da Computação

## Integrantes

André Santos de Azevedo - RM572236
Bruno Menezes Monegatto - RM570311
Fabiana Yumi Rodrigues Nakagawa - RM571249

## Links
Simulação no Tinkercad: https://www.tinkercad.com/things/eBbTwBZg2xd-fantabulous-robo/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=714lMdds9V5UhR7CH54l6WWjbcAkC-7tWTY7CBxLqjc
Vídeo no YouTube: https://youtu.be/h884ePGwKnk?si=FrhYzKIeX06LeTTR
GitHub: https://github.com/AndreAzevedoCoder/ComputerOrganizationandArchitecture-challenge

## 1. Introdução

Em uma missão espacial, qualquer problema dentro da cápsula pode colocar a vida dos astronautas em risco. A temperatura pode subir ou cair demais, pode acontecer alguma falha na estrutura ou uma turbulência mais forte, e tudo isso precisa ser detectado o quanto antes. Por isso esses módulos possuem sistemas de monitoramento que ficam lendo os sensores o tempo todo e avisam a tripulação quando algo sai do normal.

A ideia desse projeto é simular um sistema desse tipo usando conceitos de IoT. Usamos sensores ligados a um microcontrolador (Arduino) que faz a leitura dos dados, processa e mostra tudo em um display, parecido com o que acontece em sistemas embarcados de verdade, só que em uma versão bem mais simples e feita dentro do simulador.

## 2. Objetivo do Projeto

O objetivo é montar um sistema no Tinkercad que monitora em tempo real três grandezas importantes para a segurança de uma cápsula espacial:

* Temperatura do ambiente interno
* Luminosidade (simulando as condições de luz dentro e fora do módulo)
* Vibração (simulando impactos, turbulência ou falhas mecânicas)

Além de ler os valores, o sistema também classifica cada leitura em OK, ALERTA ou CRITICO, e mostra tudo em um LCD 16x2 que fica alternando entre os sensores. Assim dá pra saber rapidamente se está tudo certo na cápsula só olhando o display.

## 3. Componentes Utilizados

* 1 Arduino Uno R3
* 1 sensor de temperatura TMP36 (ligado no A0)
* 1 fotorresistor LDR (ligado no A1)
* 1 resistor de 10k para o divisor de tensão do LDR
* 1 potenciômetro (ligado no A2, usado para simular o sensor de vibração)
* 1 display LCD 16x2 com módulo I2C
* 1 protoboard
* jumpers

Obs: o Tinkercad não tem um sensor de vibração de verdade, então usamos o potenciômetro no lugar. Girando ele dá pra simular desde uma situação estável até uma vibração forte, o que serve bem para testar a lógica do sistema.

## 4. Desenvolvimento do Circuito

O circuito gira em torno do Arduino Uno. Os três sensores ficam nas entradas analógicas e o display vai no barramento I2C.

O TMP36 é alimentado com 5V e GND e o pino do meio (sinal) vai no A0. O Arduino lê um valor entre 0 e 1023 e o código converte isso para graus Celsius.

O LDR foi montado junto com o resistor de 10k formando um divisor de tensão, e o ponto do meio vai no A1. Quanto mais luz bate no LDR, maior a leitura.

O potenciômetro tem as pontas no 5V e no GND e o pino central vai no A2. Ele faz o papel do sensor de vibração, então girar o eixo é como se a cápsula estivesse tremendo mais ou menos.

O LCD usa o módulo I2C, então só precisa de 4 fios: VCC, GND, SDA e SCL. Isso deixou o circuito bem mais limpo do que ligar o LCD direto com um monte de fio.

A alimentação (5V e GND) foi distribuída pelas linhas da protoboard para organizar melhor as ligações.

O funcionamento segue um ciclo: o Arduino lê os três sensores, classifica cada valor nas faixas (OK, ALERTA ou CRITICO) e mostra no LCD. Cada sensor fica 2 segundos na tela e depois passa para o próximo, e isso se repete sem parar.

## 5. Código Desenvolvido

O código foi feito em C++. Para não repetir código três vezes (uma pra cada sensor), criamos uma struct que guarda as informações de cada grandeza:

```cpp
struct Medicao {
  const char* rotulo;   // texto da linha 1
  uint8_t     pino;     // entrada analogica
  float       valor;    // ultima leitura
  const char* estado;   // OK / ALERTA / CRITICO
  bool        decimal;  // imprime com casa decimal?
};

Medicao sensores[3] = {
  { "Temp: ", A0, 0, "", true  },
  { "Luz: ",  A1, 0, "", false },
  { "Vib: ",  A2, 0, "", false }
};
```

Com isso, as funções de leitura e de exibição funcionam para qualquer sensor do array. Se quiséssemos adicionar um quarto sensor, seria só colocar mais uma linha ali.

O loop principal ficou bem simples:

```cpp
void loop() {
  capturar();
  classificar();
  for (int i = 0; i < 3; i++) {
    exibir(i);
    delay(2000);
  }
}
```

Primeiro lê tudo, depois classifica e por último mostra cada sensor no LCD por 2 segundos.

Na leitura, a única conversão diferente é a da temperatura, porque o TMP36 devolve uma tensão e não a temperatura direto:

```cpp
void capturar() {
  int bruto = analogRead(sensores[TEMP].pino);
  sensores[TEMP].valor = (bruto * (5.0 / 1023.0) - 0.5) * 100.0;
  sensores[LUZ].valor = analogRead(sensores[LUZ].pino);
  sensores[VIB].valor = analogRead(sensores[VIB].pino);
}
```

A conta converte o valor lido (0 a 1023) para volts, tira o offset de 0.5V do sensor e multiplica por 100, que é a relação de 10mV por grau do TMP36.

A classificação compara o valor de cada sensor com faixas que definimos. Exemplo da vibração:

```cpp
float v = sensores[VIB].valor;
if (v <= 350)
  sensores[VIB].estado = "OK";
else if (v <= 700)
  sensores[VIB].estado = "ALERTA";
else
  sensores[VIB].estado = "CRITICO";
```

A temperatura e a luminosidade seguem a mesma ideia, cada uma com suas faixas. Para a temperatura consideramos normal entre 10 e 30 graus, e para a luz entre 200 e 900 na escala analógica.

Por último, a função de exibição é uma só para os três sensores:

```cpp
void exibir(int i) {
  tela.clear();
  tela.setCursor(0, 0);
  tela.print(sensores[i].rotulo);
  if (sensores[i].decimal) {
    tela.print(sensores[i].valor, 1);
    tela.print(" C");
  } else {
    tela.print((int)sensores[i].valor);
  }
  tela.setCursor(0, 1);
  tela.print("Status: ");
  tela.print(sensores[i].estado);
}
```

A primeira linha do LCD mostra o nome e o valor (com casa decimal só na temperatura) e a segunda linha mostra o status.

## 6. Resultados Obtidos

O sistema funcionou como esperado no Tinkercad. O display fica alternando entre temperatura, luz e vibração a cada 2 segundos, sempre mostrando o valor atual e o status.

Nos testes, mudando a temperatura do TMP36 no simulador o valor em graus acompanha e o status muda entre OK, ALERTA e CRITICO. Com o LDR, ao aumentar ou diminuir a luz a leitura responde na hora. E girando o potenciômetro dá pra ver o status da vibração indo de OK até CRITICO.

(inserir aqui os prints da simulação: circuito completo e o LCD mostrando cada sensor)

## 7. Melhorias Futuras

Algumas coisas que dariam pra evoluir no projeto:

* Colocar um buzzer e LEDs (verde, amarelo e vermelho) para dar alerta sonoro e visual quando algo ficar em ALERTA ou CRITICO
* Trocar o Arduino por um ESP32 e mandar os dados por WiFi para um dashboard, simulando a telemetria que a cápsula enviaria para o controle da missão
* Salvar o histórico das leituras (em cartão SD ou banco de dados) para analisar depois
* Adicionar mais sensores, como pressão, umidade e CO2, que também são importantes em um ambiente fechado
* Ajustar melhor as faixas de OK/ALERTA/CRITICO com base em valores reais usados na área aeroespacial

## 8. Conclusão

No final o projeto atendeu o que foi pedido: um sistema que lê temperatura, luminosidade e vibração em tempo real, classifica cada leitura e mostra tudo no LCD, funcionando direto no simulador.

Para o grupo, o maior aprendizado foi juntar hardware e software em um sistema só: entender como funciona a leitura analógica, a conversão do TMP36, a comunicação I2C com o display e como organizar o código com struct para não ficar repetindo as mesmas linhas três vezes. Também deu pra ver na prática como a IoT se conecta com a área espacial, já que no fundo é isso que mantém uma missão funcionando: sensores simples ligados a um código bem feito transformando medições em informação útil.