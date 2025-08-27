# IOT-LEDS
aqui irei te mostrar uma Iot simples de leds

**COMO O BREADBOARD DEVE FICAR:**

<img width="500" height="500" alt="6" src="https://github.com/user-attachments/assets/e8a025be-8dd5-4a75-8b15-a1be58b08110" />

<img width="500" height="500" alt="7" src="https://github.com/user-attachments/assets/164c4345-c5b1-494f-8596-90301938211c" />

<img width="500" height="500" alt="8" src="https://github.com/user-attachments/assets/89c5c5ac-27c4-42b3-bac6-7533cab10b83" />

<img width="500" height="500" alt="9" src="https://github.com/user-attachments/assets/32303fdb-b4c0-4f57-a450-a1ca6805495d" />

<img width="500" height="500" alt="10" src="https://github.com/user-attachments/assets/4ea4005c-3e5e-4c9a-9edc-3883f8ce6869" />

<img width="500" height="500" alt="11" src="https://github.com/user-attachments/assets/b23ab676-666f-48fb-a6ac-a8434efd9f34" />

<img width="500" height="500" alt="12" src="https://github.com/user-attachments/assets/78f3a114-30b8-4214-8a52-e436ba44b3b0" />

**CÓDIGO ARDUINO IDE:**

#include <ESP32Servo.h>  // Biblioteca para ESP32
Servo meuMotor;


void setup() {
  meuMotor.attach(13);  // Define o pino do servo
  meuMotor.write(0);   // Inicializa o servo na posição 0
 
  // Define os pinos das LEDs como saída
  pinMode(25, OUTPUT);  // LED 1 no pino D25
  pinMode(32, OUTPUT);  // LED 2 no pino D32
}


void loop() {
  // Movimento do Servo para 180 graus
  meuMotor.write(180);
  digitalWrite(32, LOW);  // Desliga a LED 1
  digitalWrite(25, HIGH); // Acende a LED 1
  delay(1000);
 
  // Movimento do Servo para 90 graus
  meuMotor.write(90);
  digitalWrite(25, LOW);  // Desliga a LED 1
  digitalWrite(32, HIGH); // Acende a LED 2
  delay(1000);
}


