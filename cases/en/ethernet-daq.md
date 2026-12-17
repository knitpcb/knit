# Gigabit Ethernet data acquisition board

[All case studies](README.md) · [简体中文](../zh/ethernet-daq.md) · [Interactive version](https://knitpcb.com/en/case-ethernet-daq.html)

Six layers, Altium Designer.

The engineer moved the FPGA (U5) and locked it. Knit moved the Ethernet PHY (U1) between the port and the FPGA, then aligned the ADC (U15) with RF1. After routing, one of the 551 unrouted connections remained.

| Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- |
| 8.5 h | 40 min | 3 h |

## Before and after routing

![Before routing: 551 unrouted connections](../../media/daq-before.png)

*Before routing: 551 unrouted connections*

![After routing: one unrouted connection](../../media/daq-after.png)

*After routing: one unrouted connection*

| Parameter | Before routing | After routing |
| --- | --- | --- |
| Unrouted connections | 551 | 1 |
| Vias | 0 | 389 |
| Components | 318 | 318 |
| Pads | 1,287 | 1,287 |
| Nets | 235 | 235 |

All 318 components kept their positions and orientations during routing, and all 1,287 pads stayed on their original nets.

## Twelve RGMII signals between the PHY and FPGA

Six transmit signals run directly from U5 to U1. Each of the six receive signals passes through a 22 Ω series resistor, R10–R15, on its way back to U5.

| Before | After |
| --- | --- |
| ![Unrouted connections between U1 and U5](../../media/daq-rgmii-before.jpg) | ![Traces and vias between U1 and U5](../../media/daq-rgmii-after.jpg) |

## What the engineer still had to do

- Route the last connection on 3V3_ADC, between pins 57 and 60 of U15
- Refine the high-speed traces, differential pairs, and power routing
- Add the ground pours
- Run a design rule check and export the Gerber files

The unrouted count tracks connectivity only. A design rule check covers trace width, clearance, and shorts from copper pours.
