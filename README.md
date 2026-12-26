# Dual Voltage Power Supply (12V & 5V)

## Project Overview

This project is a dual-output regulated DC power supply designed to provide two different voltage levels, **12V DC and 5V DC**, from a single AC input source.

The circuit uses a bridge rectifier for AC-to-DC conversion, filter capacitors to reduce voltage ripple, and two voltage regulator ICs (7812 and 7805) to obtain regulated DC outputs.

Both outputs are provided through dedicated 2-pin screw terminal connectors for easy and secure wire connections.

## Circuit Design

The power supply consists of the following stages:

1. **AC Input:** A step-down transformer provides a low-voltage AC supply.
2. **Bridge Rectifier:** Four 1N5408 diodes convert AC into pulsating DC.
3. **Filtering:** A capacitor smooths the rectified DC voltage.
4. **12V Regulation:** The 7812 voltage regulator provides a regulated 12V DC output.
5. **5V Regulation:** The 7805 voltage regulator provides a regulated 5V DC output.
6. **Output Connections:** Separate 2-pin screw terminal connectors provide 12V and 5V outputs with common ground.

## Components Required

| Sr. No. | Component | Quantity |
|---|---|---:|
| 1 | Step-down Transformer | 1 |
| 2 | 1N5408 Diodes | 4 |
| 3 | 7812 Voltage Regulator | 1 |
| 4 | 7805 Voltage Regulator | 1 |
| 5 | Electrolytic Capacitors | 3 |
| 6 | 2-Pin Screw Terminal Blocks | 2 |

## Output Specifications

| Parameter | Output 1 | Output 2 |
|---|---|---|
| Output Voltage | 12V DC | 5V DC |
| Regulator IC | 7812 | 7805 |
| Output Connector | 2-Pin Screw Terminal | 2-Pin Screw Terminal |
| Terminal 1 | Positive (+) | Positive (+) |
| Terminal 2 | GND (−) | GND (−) |

## Circuit Simulation

The circuit is designed using **KiCad 10**.

The simulation uses an AC sinusoidal voltage source to represent the transformer's secondary output. The circuit can be verified using the built-in ngspice simulator.

Planned verification:
- AC input waveform
- Bridge rectifier output
- Filtered DC voltage
- 12V regulator output
- 5V regulator output
- Output ripple under load

## Applications

- Arduino and microcontroller projects
- Embedded systems
- Sensor-based electronic circuits
- DIY electronics projects
- Low-voltage electronic prototypes
- General-purpose laboratory power supply

## Design Software

- **KiCad 10** – Circuit schematic design
- **ngspice** – Circuit simulation

## Future Improvements

- PCB design and fabrication
- Short-circuit and overload protection
- Reverse-polarity protection
- Thermal management using heatsinks
- Output voltage and current monitoring
- Improved filtering and ripple reduction

## Safety Note

Use an appropriately rated isolated step-down transformer. Verify regulator input voltage, capacitor voltage ratings, output current limits, and heat dissipation before connecting external loads.

**Note:** Actual output performance depends on the transformer rating, component values, load current, and regulator specifications.

---

**Project:** Dual Voltage Regulated Power Supply  
**Outputs:** 12V DC and 5V DC  
**Output Connections:** 2-Pin Screw Terminal Blocks  
**Designed Using:** KiCad 10
