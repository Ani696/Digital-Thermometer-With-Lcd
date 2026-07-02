# Smart Dustbin with Servo using Arduino Uno

## Intern Details
- **Intern Name:** Aniket Srivastava
- **Intern ID:** CITS3416
- **Internship Duration:** 4 Weeks

## Project Overview
This project demonstrates a Smart Dustbin using an Arduino Uno, an HC-SR04 Ultrasonic Sensor, and a Servo Motor. The ultrasonic sensor detects the presence of a hand near the dustbin. When an object is detected within a specified distance, the servo motor automatically opens the lid. After a few seconds, the lid closes automatically.

## Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motor
- Jumper Wires
- Wokwi Simulator

## Pin Connections

### HC-SR04 Ultrasonic Sensor

| Sensor Pin | Arduino Uno |
|------------|-------------|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

### Servo Motor

| Servo Pin | Arduino Uno |
|-----------|-------------|
| Signal | D3 |
| VCC | 5V |
| GND | GND |

## Working Principle
- The HC-SR04 continuously measures the distance to nearby objects.
- If an object is detected within 20 cm, the Arduino sends a signal to the servo motor.
- The servo rotates to open the dustbin lid.
- After a short delay, the servo returns to its original position, closing the lid automatically.

## Software Used
- Arduino IDE
- Wokwi Simulator
- GitHub

## Project Files
- sketch.ino
- diagram.json
- wokwi.toml
- Circuit_Diagram.png

## Wokwi Simulation
https://wokwi.com/projects/468447407082647553

## Author
**Aniket Srivastava**
