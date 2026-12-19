# Light-Sensitive-Analyser
Light Sensitive Analyzer is a beginner-friendly Arduino Nano project. An LDR and 10 kΩ resistor form a voltage divider read on pin A0. When the light level falls below a threshold, a passive buzzer on D8 sounds. The repo includes the sketch, a full build guide, and a components list.
 # Light Sensitive Analyzer

An Arduino Nano project that detects changes in ambient light using a Light Dependent Resistor (LDR) and sounds a buzzer when the light level falls below a set threshold.

![Platform](https://img.shields.io/badge/platform-Arduino%20Nano-00979D)
![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

The LDR and a 10 kΩ resistor form a voltage divider. The Arduino reads the divider voltage on analog pin A0, converts it to a value from 0 to 1023, and compares it with a threshold. When the reading drops below the threshold, the Arduino drives a passive buzzer on digital pin D8. When light is sufficient, the buzzer stays silent.

This project is a practical introduction to:

- Analog sensor input and voltage dividers
- Threshold-based decision making
- Driving an audible output with `tone()` and `noTone()`
- Serial debugging with the Arduino IDE Serial Monitor

## Applications

- Automatic lighting control
- Dark-room or darkness detection
- Light-sensitive alarms
- Basic security alerts
- Sensor-based automation projects

## Hardware Requirements

| Component | Quantity | Purpose |
|---|---|---|
| Arduino Nano | 1 | Microcontroller |
| LDR (light-dependent resistor) | 1 | Light sensor |
| 10 kΩ resistor | 1 | Voltage divider |
| Passive piezo buzzer | 1 | Audible alert |
| Breadboard | 1 | Prototyping |
| Jumper wires | As needed | Connections |
| USB cable (Mini-B or USB-C, depending on your Nano) | 1 | Power and programming |

See [`components.md`](components.md) for details.

## Wiring

### Pin connections

| Part | Connect to |
|---|---|
| Nano 5V | Breadboard positive rail |
| Nano GND | Breadboard ground rail |
| LDR leg 1 | Positive (5V) rail |
| LDR leg 2 | A0 junction |
| 10 kΩ resistor, end 1 | A0 junction |
| 10 kΩ resistor, end 2 | Ground rail |
| Buzzer + | Nano D8 |
| Buzzer − | Ground rail |

The A0 junction is the point where the LDR's second leg, one end of the 10 kΩ resistor, and the A0 jumper wire meet.

### Circuit diagram

```
 5V ──── LDR ──┬── A0 ──┐
               │        │
               │      (Nano A0)
               │
              10kΩ
               │
              GND

 D8 ──── Buzzer (+)
 GND ─── Buzzer (−)
```

> **Note:** This code assumes a 2-pin passive piezo buzzer. Active buzzers and 3-pin modules may use different pinouts or behaviour. Check the labels on your part before wiring.

## Installation

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Clone or download this repository:
   ```bash
   git clone https://github.com/S-ABINAV-7/light-sensitive-analyser.git
   ```
3. Open `light_detection_alarm.ino` in the Arduino IDE.
4. Select **Tools → Board → Arduino AVR Boards → Arduino Nano**.
5. Select the processor that matches your board: **ATmega328P** or **ATmega328P (Old Bootloader)**.
6. Select the correct port under **Tools → Port**.
7. Click **Upload**.

## Usage

1. Open **Tools → Serial Monitor** and set the baud rate to **9600**.
2. Observe the readings. Each line shows the current LDR value.
3. Cover the LDR with your hand, then expose it to bright light. Note both values.
4. The buzzer sounds when the reading is below `threshold`.

## Configuration

The main settings are at the top of the sketch:

| Constant | Default | Description |
|---|---|---|
| `threshold` | `500` | Readings below this value trigger the buzzer |
| `buzzerPin` | `8` | Digital pin connected to the buzzer |
| `ldrPin` | `A0` | Analog pin connected to the voltage divider |

Your readings depend on the LDR, the resistor value, and ambient lighting. Set `threshold` to a value between your bright and dark readings.

## Troubleshooting

| Symptom | Possible cause and fix |
|---|---|
| Reading stays at 0 or 1023 | Check the voltage divider wiring. Make sure the A0 junction is not shorted to a rail. |
| Buzzer never sounds | Confirm it is a passive buzzer and that it is wired to D8 and GND. Lower the threshold check or test with a larger value. |
| Buzzer always sounds | Raise `threshold`, or check that the LDR is wired correctly. |
| Upload fails | Try the other Nano processor option. Check the USB cable and selected port. |

## Project Structure

```
light-sensitive-analyser/
├── light_detection_alarm.ino   # Arduino sketch
├── README.md                   # This file
├── components.md               # Parts list
└── project_description.md      # Project overview
```

## License

This project is released under the MIT License. See `LICENSE` for details.
