# Arduino-Based Automatic Light Detection and Buzzer Alert System

## Project Description

The Light Sensitive Analyzer is an electronic project that detects changes in surrounding light intensity using a Light Dependent Resistor (LDR). The LDR outputs a varying voltage through a voltage divider with a 10 kΩ resistor, and the Arduino Nano reads this voltage on analog pin A0.

The Arduino compares each reading with a predefined threshold. When light falls below the threshold, the Arduino activates a buzzer on digital pin D8 to produce an alert. When sufficient light is detected, the buzzer remains off.

## Working Principle

1. The LDR's resistance changes with light intensity.
2. The LDR and 10 kΩ resistor form a voltage divider, and the midpoint connects to A0.
3. The Arduino converts the voltage to a value between 0 and 1023.
4. If the value is below the threshold, the buzzer sounds. Otherwise, it stays silent.
5. Readings are printed to the Serial Monitor for calibration and debugging.

## Features

- Continuous light-level monitoring
- Adjustable threshold in a single line of code
- Audible alert output
- Live readings over serial at 9600 baud

## Applications

- Light-sensitive alarm systems
- Automatic lighting control
- Dark-room detection
- Basic security alert systems
- Sensor-based automation projects

## Objective

To build a simple, low-cost light detection system with an Arduino Nano that automatically activates a buzzer when the surrounding light falls below a set level.

## Learning Outcomes

- Reading analog sensors with `analogRead()`
- Understanding voltage dividers
- Using threshold logic in embedded code
- Generating tones with `tone()` and `noTone()`
- Debugging with the Serial Monitor
