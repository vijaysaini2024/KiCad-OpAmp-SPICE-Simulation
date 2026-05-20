# Op-Amp SPICE Simulation

## Overview
A comprehensive circuit simulation project utilizing KiCad's integrated ngspice simulator. This project focuses on verifying analog circuit behavior—specifically an operational amplifier configuration—prior to committing to physical PCB routing and manufacturing.

## Key Features
* **Analog Verification:** Demonstrates the ability to validate circuit logic, gain, and signal integrity using software simulation.
* **Stimulus Modeling:** Utilizes AC and DC voltage sources (VSIN, VCC, VEE) to accurately model real-world power rails and input signals.
* **Analysis Types:** Configured for multiple simulation domains, including DC Operating Point and signal analysis, to ensure the amplifier operates within its linear region.

## Simulation Stack
* **EDA Tool:** KiCad 9.0
* **Simulation Engine:** ngspice (Integrated)
* **Core Components:** Operational Amplifier, Resistor Feedback Network, Ideal Voltage Sources

## Visual Documentation

### Simulation Schematic Setup
![Schematic Setup](Screenshot_2026-01-29_230715.png)

### Simulation Configuration Parameters
![Simulation Settings](Screenshot_2026-01-29_230753.png)

### Simulation Analysis & Results
*(Showing the waveform plots and data points from the analysis)*
![Simulation Plot 1](Screenshot_2026-01-29_230211.png)
![Simulation Plot 2](Screenshot_2026-01-29_224828.png)
![Simulation Plot 3](Screenshot_2026-01-29_224749.png)

## Repository Contents
* **`/`** - Contains the native `.kicad_sch` schematic file configured for immediate local simulation.
