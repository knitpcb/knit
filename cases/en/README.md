# Case studies

[Documentation home](../../README.md) · [简体中文](../zh/README.md)

| Board | Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- | --- |
| [Gigabit Ethernet data acquisition, 6 layers](ethernet-daq.md) | 8.5 h | 40 min | 3 h |
| [4G dual-camera main board, 4 layers](dual-camera.md) | 7 h | 2 h | 1 h |
| [64-channel voltage and current monitor, 2 layers](64-channel-monitor.md) | 15 h | 6 h | 2 h |

The manual estimate covers the entire revision by an engineer. Knit runtime was recorded during the task. The finishing estimate is the engineering work still needed after that run.

## What remained on each board

| Board | What changed | Work remaining |
| --- | --- | --- |
| Data acquisition | The PHY and ADC moved after the FPGA. Unrouted connections fell from 551 to one. | Connect 3V3_ADC, refine high-speed, differential, and power routing, finish the ground pour, run DRC, and export Gerbers. |
| Dual camera | A second SIM was added, and J17 moved to I²C2. The mounting holes stayed in place. | Complete the ground pour and export Gerbers. |
| 64-channel monitor | The ADCs moved to opposite sides, and the board width went down to 47 mm. | Resolve 93 shorts involving copper pours, rerun the checks, and export Gerbers. |

The Knit team reports these figures, and they apply to these three boards. Zoom in on the full boards on the [website](https://knitpcb.com/en/cases.html).
