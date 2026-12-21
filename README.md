# ESP32-LED-Blinking
My first ESP32 LED project using Wokwi simulation.
ESP32 LED Blinking Project

1. Introduction

This is my first Embedded Systems project using an ESP32 microcontroller. The project demonstrates how to control an LED using a GPIO pin.

2. Objective

To turn an LED ON and OFF at regular intervals using ESP32.

3. Components Used

- ESP32
- LED
- 220Ω Resistor
- Connecting wires

4. Circuit Connections

- LED Anode (+) → GPIO 2 through a resistor
- LED Cathode (-) → GND

5. Working Principle

The ESP32 sends a HIGH signal to GPIO 2 to turn ON the LED and a LOW signal to turn it OFF. The LED changes its state every one second.

6. Tools Used

- Wokwi Simulator
- Arduino C++

7. Project Type

Simulation-based project. Not yet tested on physical hardware.

8. Learning Outcomes

- Understanding GPIO
- Digital output control
- Basic Embedded C programming
- Circuit connections

int led = 13;

void setup() {
  pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(led, HIGH); // LED ON
  delay(1000);

  digitalWrite(led, LOW); // LED OFF
  delay(1000);
}

https://wokwi.com/projects/484018554583531521