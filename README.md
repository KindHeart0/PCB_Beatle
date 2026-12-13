# Beatle PCB

## 1. Overview

The Beatle PCB is a control board for the Beatle demonstration robot, developed by TomiRobo at the University of Toyama in late October 2026.

The official [TomiRobo technical article](https://sites.google.com/view/tomirobo/activity/tech-blog/jlcpcb%E6%93%8D%E7%B8%A6%E4%BD%93%E9%A8%93%E7%94%A8%E6%A9%9F%E4%BD%93%E3%81%B3%E3%83%BC%E3%81%A8%E3%82%8B%E3%81%AE%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E5%9F%BA%E6%9D%BF) includes project photographs and background.

## 2. PCB Overview

No approved local PCB photograph is included in this repository. Refer to the technical article above for photographs.

## 3. Hardware Specifications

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
| PCB stack-up | 2 copper layers, 1.6 mm nominal thickness |
| CAD | KiCad 10 |

## 4. Development Status

Functional testing is reported complete. Detailed test conditions, quantitative results, and firmware are not documented here.

## 5. Repository Structure

```text
.
├── README.md
├── .gitignore
├── hardware/
│   ├── beatle.kicad_pro
│   ├── beatle.kicad_sch
│   └── beatle.kicad_pcb
└── docs/
    ├── hardware.md
    └── schematic.pdf
```

## 6. Schematic

- [KiCad project](hardware/beatle.kicad_pro)
- [KiCad schematic](hardware/beatle.kicad_sch)
- [KiCad PCB layout](hardware/beatle.kicad_pcb)
- [Schematic PDF](docs/schematic.pdf)

## 7. Technical Documentation

- [Hardware documentation](docs/hardware.md)
- [TomiRobo technical article](https://sites.google.com/view/tomirobo/activity/tech-blog/jlcpcb%E6%93%8D%E7%B8%A6%E4%BD%93%E9%A8%93%E7%94%A8%E6%A9%9F%E4%BD%93%E3%81%B3%E3%83%BC%E3%81%A8%E3%82%8B%E3%81%AE%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E5%9F%BA%E6%9D%BF)

## 8. Acknowledgements

PCB manufacturing support was provided by JLCPCB. This project was developed as part of TomiRobo at the University of Toyama.

## 9. License

No open-source license has been specified.
