# Montagem do sensor Ultrassônico HC SR04

Robô com Sensor Ultrassônico

Este projeto consiste em um robô que utiliza o sensor ultrassônico HC-SR04 para identificar obstáculos à sua frente.

O sensor emite ondas ultrassônicas que, ao encontrarem algum objeto, retornam em forma de eco. Com o tempo que esse sinal leva para voltar, o Arduino Uno calcula a distância entre o robô e o obstáculo.

A partir dessa informação, o sistema consegue identificar objetos próximos e utilizar essa medição como base para desviar de obstáculos durante seu deslocamento.

O circuito utiliza um Arduino Uno para controlar o sensor, uma protoboard para as conexões e uma bateria de 9 V para alimentação.

Objetivo: desenvolver um robô capaz de detectar obstáculos sem precisar encostar neles, utilizando sensores ultrassônicos e programação em Arduino.

<img width="1200" height="509" alt="transferir" src="https://github.com/user-attachments/assets/5b2d8a2b-ccca-4c30-9406-f6939a977ac2" />

resume isso
Funcionamento do robô com sensor ultrassônico
O robô utiliza o sensor ultrassônico HC-SR04 para detectar obstáculos durante seu deslocamento.

Quando é ligado, o Arduino Uno executa a programação e envia um comando para o sensor emitir ondas ultrassônicas. Ao encontrar um objeto, essas ondas retornam ao sensor, que calcula o tempo de retorno do sinal.

Com essa informação, o Arduino calcula a distância do obstáculo e verifica se ele está próximo demais.

Caso identifique um obstáculo dentro do limite programado, o Arduino pode comandar os motores para parar ou mudar de direção, permitindo que o robô desvie e continue seu percurso.

Resumindo: o sensor identifica os obstáculos, o Arduino processa as informações e controla as ações do robô.


