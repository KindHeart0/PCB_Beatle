# Hardware design notes

## Scope
This document describes the KiCad hardware design, not measured electrical performance.

## Microcontroller and interfaces
The STM32F446RETx is paired with an 8 MHz crystal and SWD debug access. Two ATA6561 transceivers provide CAN physical interfaces. The design includes two 120-ohm resistors and a USB Type-A connector.

## Power
The AP64502QSP-13 buck converter, AZ1117CH-3.3TRG1 regulator and MIC2005A-1YM5-TR power switch are present in the layout. Input limits, current budgets and thermal margins have not been independently validated.

## PCB
Two copper layers, nominal thickness 1.6 mm, four M3 mounting holes. The board was designed in KiCad 10.

## Verification
Functional testing was reported complete. Detailed test conditions, waveforms and measurements are not available in this documentation.

## Suggested future records
Supply voltage and ripple, CAN communication tests, USB operation, firmware revision, and photographs of the assembled board.
