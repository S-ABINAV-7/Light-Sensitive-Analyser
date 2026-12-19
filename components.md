# Components Used

## Bill of Materials

| # | Component | Quantity | Function |
|---|---|---|---|
| 1 | Arduino Nano | 1 | Controls the circuit and processes sensor readings |
| 2 | LDR (light-dependent resistor) | 1 | Detects changes in ambient light intensity |
| 3 | 10 kΩ resistor | 1 | Forms a voltage divider with the LDR |
| 4 | Passive piezo buzzer | 1 | Produces an audible alert when light falls below the threshold |
| 5 | Breadboard | 1 | Platform for assembling the circuit |
| 6 | Jumper wires | As required | Connect components |
| 7 | USB cable | 1 | Powers the Nano and uploads the program |

## Component Details

### 1. Arduino Nano
Reads the LDR voltage on analog pin A0, compares it with the threshold, and drives the buzzer on digital pin D8.

### 2. LDR (Light-Dependent Resistor)
Its resistance falls as light increases. In this circuit it forms the upper half of a voltage divider.

### 3. 10 kΩ Resistor
Forms the lower half of the voltage divider. It sets the voltage range that the Nano's analog input reads.

### 4. Passive Piezo Buzzer
Produces a tone when driven with `tone()`. Use a passive type, not an active buzzer.

### 5. Breadboard
Holds the components without soldering. Long power rails may be split in the middle on some boards.

### 6. Jumper Wires
Make the connections between the Nano, breadboard, LDR, resistor, and buzzer.

### 7. USB Cable
Powers the Nano from the computer and carries the compiled sketch to the board.
