# Tiny RGB LED PCB

A 56 × 9 mm, 4-layer board whose RGB LED changes colour with the board's orientation.

![3D render of the Tiny RGB LED PCB](docs/images/rgb-pcb-3d.png)

## Overview

A microcontroller, a 3-axis accelerometer, an RGB LED, a push button and the power path all fit on a stick-shaped 4-layer board. The microcontroller reads the board's tilt from the accelerometer and sets the LED colour to match, so the colour shifts as the board is turned. It runs from a battery or from USB.

## Key specifications

| | |
|---|---|
| Board | 56 × 9 mm, 4 layers |
| Microcontroller | Microchip PIC16LF1829 (SSOP-20) |
| Accelerometer | ROHM/Kionix KXTJ3-1057, 3-axis (LGA-12, 2 × 2 mm) |
| RGB LED | ROHM SMLP34RGB2W3A, 1 × 1 mm |
| LED drive | 3 × 2N7002 N-MOSFET, one per colour channel |
| Power input | Micro-USB or battery (2-pin 2.54 mm header), diode-OR via BAT54C |
| Regulator | TI TPS76933, 3.3 V LDO |
| User input | Push button (SW1) |
| Indicator | Green power LED |
| Headers | 5-pin 2.54 mm right-angle (H2), 2 × 4-pin 1.27 mm (H3, H4), 2 × 2-pin 1.27 mm (H5, H6) |
| Parts | 20 BOM lines, 39 placements, all LCSC-stocked |
| EDA tool | EasyEDA (Standard, v6.5) |

## Repository contents

```
hardware/
  tiny-rgb-led-pcb_gerbers.zip   Gerbers + drill files, ready to upload to a fab
  gerbers/                       The same files, unzipped
  assembly/
    bom.csv                      Bill of materials with LCSC part numbers
    pick-and-place.csv           Component placement (CPL) for assembly
docs/images/                     Renders
```

## Ordering the board

1. Upload `hardware/tiny-rgb-led-pcb_gerbers.zip` to JLCPCB (or any fab that accepts Gerber RS-274X).
2. Set **4 layers**. The Gerbers are already panelised as a 1 × 2 panel with stamp holes (panel size 56 × 20 mm), so order it as one panel.
3. For assembly, upload `bom.csv` and `pick-and-place.csv`. Every part carries an LCSC number.

## Notes

- Manufacturing files are released (December 2025). The EasyEDA source project and the firmware are not included in this repository.
- The BOM and placement files were converted from EasyEDA's UTF-16 tab-separated export to UTF-8 CSV so they display on GitHub. The content is unchanged.

## License

Hardware design files are released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) (CERN-OHL-P-2.0).

---

Designed by **Mohamed Osman** · [Innovotype](https://innovotype.com) · Innovation made into prototypes
