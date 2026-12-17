# 4G dual-camera main board

[All case studies](README.md) · [简体中文](../zh/dual-camera.md) · [Interactive version](https://knitpcb.com/en/case-dual-sim-camera.html)

Four layers.

The board needed a second SIM and independent camera control, and it still had to fit the same enclosure. Knit added a surface-mount SIM (U20) beside the 4G module and moved the second camera to its own I²C bus. The board outline and mounting holes stayed the same.

| Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- |
| 7 h | 2 h | 1 h |

## The SIM area before and after

| Before | After |
| --- | --- |
| ![Original board](../../media/camera-before.png) | ![Revised board with the second SIM, U20](../../media/camera-after.png) |

| Parameter | Before | After |
| --- | --- | --- |
| Camera control bus | Shared I²C0 | I²C0 and I²C2 |
| Surface-mount SIMs | 1 | 2 |
| Board size | 38.13 × 52.53 mm | 38.13 × 52.53 mm |
| Mounting holes | 4 × Ø2.3 mm | 4 × Ø2.3 mm |

## What changed

- **Camera control:** the main image sensor (U5) still uses I²C0. The second camera connector (J17) now uses I²C2.
- **Second SIM:** the original SIM (U13) stayed in place. Knit connected the clock, reset, data, and power pins of U20.
- **Image sensor:** the SC231HAI replaced the original sensor at U5 on the same 35 pads.

Knit reused 1,765 trace segments and 588 vias from the original board, and 277 components stayed where they were.

## What the engineer still had to do

- Add the ground pours
- Export the Gerber files
