# Hardware Documentation

This document summarizes the supplied KiCad design and project information; it does not provide electrical analysis or measured performance.

## Project

- Application: Control board for the Beatle demonstration robot
- Organization: TomiRobo, University of Toyama
- Development period: Late October 2026
- Status: Functional testing reported complete
- PCB manufacturing support: JLCPCB

## Hardware

| Subsystem | Component or interface |
|---|---|
| Microcontroller | STM32F446RETx |
| External crystal | 8 MHz |
| CAN | 2 × ATA6561 transceivers |
| DC-DC converter | AP64502QSP-13 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| Power switch | MIC2005A-1YM5-TR |
| USB | USB Type-A |
| Debugging | SWD |
| External interfaces | PWM and I2C |

The PCB design specifies two copper layers and a nominal thickness of 1.6 mm. Existing project notes record two 120-ohm resistors, decoupling capacitors, and four mounting holes. The supplied files use the KiCad 10 file format.

## Verification

Functional testing is reported complete. Detailed test conditions, waveforms, and quantitative measurements are not documented.
