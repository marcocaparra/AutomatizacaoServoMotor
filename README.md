# Automação com Arduino — Controle de servomotores

Simulação desenvolvida por Marco Caparra no curso de férias do ENIAC, em julho de 2025, na aula de automação do professor **Luiz Felipe Delgado (Luizinho)**. O desafio foi controlar dois servomotores com apenas dois botões e acompanhar a seleção em um LCD.

[Assistir à demonstração original no YouTube](https://youtu.be/DpEKYPZQdKw) · O YouTube indicou que o vídeo estava indisponível na última consulta.

## Como funciona

O [programa em C++ para Arduino Uno](index.ino) guarda uma posição para cada servo. O LCD começa mostrando o servo 1 e o ângulo de 90°. Esse valor inicial vem da memória do programa. A primeira chamada a `Servo.write()` ocorre quando o usuário aciona o botão de ângulo.

- **D6 — selecionar servo.** Alterna entre os servos 1 e 2. Ao trocar a seleção, o LCD mostra o último ângulo registrado para aquele servo.
- **D7 — mudar ângulo.** Avança apenas o servo selecionado na sequência **90° → 180° → 0° → 90°**.

O programa reconhece a transição de `LOW` para `HIGH` e aguarda 200 ms após cada ação. Manter o botão pressionado não repete o comando. O LCD mostra o ângulo solicitado pelo programa, sem medir a posição real do eixo.

## Circuito no Tinkercad

Use um Arduino Uno, uma protoboard, dois servomotores, dois botões com resistores e um LCD 16 × 2 com interface I²C.

| Componente | Ligação no Arduino Uno |
| --- | --- |
| Servo 1 e servo 2 | Sinais em D3 e D5, respectivamente |
| Botões de seleção e de ângulo | D6 e D7, respectivamente. Ligue cada entrada ao GND por um resistor de pull-down e ao 5 V pelo botão. |
| LCD I²C | SDA em A4, SCL em A5 e endereço `0x20` |

Na simulação, ligue a alimentação dos servos e do LCD ao 5 V e compartilhe o GND. Abra o editor de código em modo texto, cole o conteúdo de [index.ino](index.ino) e inicie a simulação. O repositório contém o programa. A montagem precisa ser recriada no Tinkercad.

## Como conferir o controle independente

Pressione e solte cada botão antes do próximo passo. Aguarde mais de 200 ms entre os acionamentos.

| Ação | Leitura esperada no LCD |
| --- | --- |
| Iniciar | Servo 1 · 90° |
| Pressionar D7 uma vez | Servo 1 · 180° |
| Pressionar D6 | Servo 2 · 90° |
| Pressionar D7 duas vezes | Servo 2 · 0° |
| Pressionar D6 | Servo 1 · 180° |

A última leitura demonstra que o servo 1 manteve o valor anterior enquanto o servo 2 foi ajustado.

## Compilação local

Para conferir o código sem conectar uma placa, use a Arduino IDE com a placa **Arduino Uno** selecionada. Copie `index.ino` para uma pasta chamada `index`, abra a cópia e clique em **Verificar**.

A compilação local foi validada com Arduino AVR Boards 1.8.8, Wire incluída no pacote da placa, Servo 1.3.0 e LiquidCrystal I2C 1.1.2 de Frank de Brabander. A montagem documentada é uma simulação educacional no Tinkercad.
