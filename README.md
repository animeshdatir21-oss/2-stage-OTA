# 2-stage-OTA

## Project Overview
This repository contains the design, theoretical analysis, and SPICE simulation results of a two-stage Operational Transconductance Amplifier (OTA) implemented in TSMC 0.18µm (180nm) CMOS technology.

The design features a differential input stage with an active current mirror load, followed by a common-source second stage. To ensure stability across a wide bandwidth, the amplifier utilizes Lead Compensation via a Miller capacitor (C2) and a nulling resistor (R3) to push the Right-Half-Plane (RHP) zero into the Left-Half-Plane (LHP).


## Performance Summary (Simulated)
The amplifier was designed and tuned to achieve high open-loop DC gain (>60dB) while maintaining strict stability requirements (Phase Margin > 60°) for a closed-loop step response.

| Parameter | Simulated Value | Conditions |
| :--- | :--- | :--- |
| Technology Node | 180 nm | TSMC Level 49 Models |
| Supply Voltage (VDD) | 1.8 V | Single Supply |
| Open-Loop DC Gain (Av) | 69.29 dB | VCM = 0.9V |
| Unity Gain Bandwidth (UGB) | 21.57 MHz | CL = 5pF |
| Phase Margin (PM) | 64.65° | Uncompensated PM was unstable |
| Power Consumption | 689.92 μW | Total IDD = 383.29μA |
| Closed-Loop Gain | 2 V/V | Non-inverting setup (R1, R2 = 1MΩ) |

## Circuit Architecture & Design Choices
* **First Stage (Differential to Single-Ended):** Utilizes an NMOS differential pair (M1, M2) loaded by a PMOS current mirror (M3, M4). The input pair is biased in the strong inversion region with an overdrive voltage of ~167mV to maximize transconductance (gm) relative to current, providing the bulk of the voltage gain (~59.8 V/V).
* **Second Stage (Gain & Swing):** A PMOS common-source amplifier (M5) loaded by an NMOS current source (M6). Sized significantly larger (W/L = 72.5) to drive the compensation network and output load while providing an additional gain of ~48.6 V/V.
* **Compensation Network:** A 2pF Miller capacitor (C2) splits the dominant and non-dominant poles. A 289Ω nulling resistor (R3) is placed in series to cancel the RHP zero introduced by the feedforward path of the Miller capacitor, rescuing the phase margin.

## Simulation Results

### 1. DC Operating Point Analysis
All transistors are verified to operate in the saturation region.
* Tail Current (M0): 58.20 μΑ
* Input Pair Current (M1, M2): 29.10 μΑ
* Second Stage Bias (M5): 318.0 μΑ

### 2. AC Analysis (Open-Loop)
An AC sweep from 1 Hz to 100 MHz was performed with a 1V differential AC signal.
* Low-frequency gain flattens at exactly 69.29 dB.
* The magnitude crosses 0dB at 21.57 MHz.
* Phase at UGB is 115.35°, resulting in a highly stable Phase Margin of 64.65°.

### 3. Transient Analysis (Closed-Loop Step Response)
The OTA was wired as a non-inverting amplifier with a gain of 2 (using two 1 MΩ feedback resistors biased at 0.9V). A 200mV step (0.9V to 1.1V) was applied.
* **Output Step:** The output correctly steps from 0.9V to 1.3V (400mV delta).
* **Settling Behavior:** The output exhibits a brief, controlled initial overshoot (peaking at ~1.38V) before rapidly settling. The fast damping confirms the stability predicted by the 64.65° phase margin.

## Component Sizing Table

| Transistor / Component | Function | Value / Size (W/L) |
| :--- | :--- | :--- |
| M0 | Input Tail Current Source | 15 |
| M1, M2 | Input Differential Pair | 7.5 |
| M3, M4 | Active Current Mirror Load | 17.25 |
| M5 | Second Stage Amplifier | 72.5 |
| M6 | Second Stage Current Source | 75 |
| M7 | Bias Reference Mirror | 1.5 |
| I1 | Ideal Reference Bias Current | 6.9 μΑ |
| C2, R3 | Miller Cap & Nulling Resistor | 2 pF, 289 Ω |
| C1 | Output Load | 5 pF |

## Tools Used
* **LTspice:** Schematic capture and SPICE simulation (AC, DC, Transient).
* **TSMC 0.18µm Library:** Standard CMOS model files (tsmc018.lib).
