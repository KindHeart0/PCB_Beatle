# Beatle PCB

Custom control board for the Beatle demonstration robot, developed at TomiRobo, University of Toyama, in late October 2026.

**Status: Functional testing completed.**

## Hardware specifications

| Subsystem | Component / specification |
|---|---|
| MCU | STM32F446RETx |
| External crystal | 8 MHz |
| CAN | 2 × ATA6561 |
| Buck converter | AP64502QSP-13 |
| 3.3 V regulator | AZ1117CH-3.3TRG1 |
| Power switch | MIC2005A-1YM5-TR |
| USB connector | USB Type-A |
| Debug | SWD |
| PCB | 2 copper layers, 1.6 mm |
| CAD | KiCad 10 |

## Architecture

The board integrates an STM32 microcontroller, two CAN transceivers, power conversion, a USB interface and external connectors. The design includes CAN termination resistors, decoupling capacitors and four mounting holes.

## Design documentation

- [Hardware specifications and design notes](docs/hardware.md)
- [TomiRobo technical blog and board photographs](https://sites.google.com/view/tomirobo/activity/tech-blog/jlcpcb%E6%93%8D%E7%B8%A6%E4%BD%93%E9%A8%93%E7%94%A8%E6%A9%9F%E4%BD%93%E3%81%B3%E3%83%BC%E3%81%A8%E3%82%8B%E3%81%AE%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E5%9F%BA%E6%9D%BF)

## Validation

Functional operation has been confirmed by the developer. Quantitative test results and firmware are not documented here.

## Acknowledgements

PCB manufacturing support was provided by JLCPCB. Developed as part of TomiRobo.

## License

No open-source license has been specified.
