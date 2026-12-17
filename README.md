# Arduino LDR-Based Automatic Street Light

## Project Overview
This project demonstrates an automatic street light system using an Arduino Uno and an LDR (Light Dependent Resistor) sensor.

The system detects the surrounding light intensity and automatically controls an LED based on the detected light level.

## Components Used
- Arduino Uno R3
- LDR Sensor
- 10kΩ Resistor
- LED (Built-in LED, Pin 13)
- Breadboard and jumper wires

## Circuit Connections

| Component | Arduino Pin |
|---|---|
| LDR first leg | 5V |
| LDR second leg | A0 |
| 10kΩ resistor first leg | A0 |
| 10kΩ resistor second leg | GND |
| Built-in LED | D13 |

## Working Principle
- The LDR detects changes in surrounding light intensity.
- Arduino reads the analog value using `analogRead()`.
- When the sensor value is below the threshold (500), the LED turns ON.
- Otherwise, the LED turns OFF.

## Programming Concepts
- Analog input (`analogRead`)
- Digital output (`digitalWrite`)
- Conditional statements (`if-else`)
- Variables and sensor threshold control

## Simulation
Developed and tested using the Wokwi Arduino Simulator.

## Future Improvements
- Control multiple street lights.
- Adjust the light threshold dynamically.
- Implement the system using an external LED and a suitable driver circuit.

## Author
ANZIYA P S

## License
This project is open-source and available for learning purposes.
