# Obstacle detector car with one sensor

Autonomous obstacle-avoidance robot car built on Arduino Uno using an H-bridge motor driver, four DC motors, and one HC-SR04 ultrasonic sensor.

## Required hardware

- Arduino Uno
- L298N or compatible H-bridge motor driver
- 4 DC motors with chassis and wheels
- 1 HC-SR04 ultrasonic sensor
- Battery power supply (12V to motor driver, shared ground with Arduino)

## Pinout

| Component | Signal | Arduino pin |
|---|---|---|
| HC-SR04 sensor | Trig | 4 |
| HC-SR04 sensor | Echo | 7 |
| Motor driver (left side) | IN1 | 5 |
| Motor driver (left side) | IN2 | 6 |
| Motor driver (right/back) | IN3 | 9 |
| Motor driver (right/back) | IN4 | 10 |

## Obstacle avoidance behavior

Every 100 ms, `obstacle_detector_car.ino` triggers an ultrasonic pulse and converts echo duration to centimeters (`distance = x / 58`):

- `distance > 20` cm: drives forward (`avance()`).
- `15 <= distance <= 20` cm: stops for 100 ms and turns right (`droite()`) for 400 ms.
- `distance < 15` cm: reverses (`recul()`) for 300 to 400 ms before rechecking.

## Upload

1. Open `obstacle_detector_car.ino` in the Arduino IDE.
2. Select Arduino Uno as the target board and choose the serial port.
3. Upload the sketch and disconnect the USB cable.
4. Power the chassis from the battery pack.
