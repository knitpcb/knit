<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/knit-logo-on-dark.svg">
  <img src="media/knit-logo-on-white.svg" alt="Knit" width="180">
</picture>

# Knit | AI PCB layout and routing

[简体中文](README.zh-CN.md) · [Download](https://knitpcb.ai/en/download.html) · [Video](https://youtu.be/-KCxW433rJo)

[knitpcb.com](https://knitpcb.com/en/) (main) · [knitpcb.ai](https://knitpcb.ai/en/) (international) · [knitpcb.cn](https://knitpcb.cn/) (China)

Knit places parts and routes traces in Altium Designer and Cadence Allegro, and edits schematics in OrCAD Capture. It works inside your own project, with your libraries and design rules.

You place the critical parts, then say what to change by text, voice, reference image, or board markup. Knit follows the schematic to find the related parts, places and routes them, and reads the result back from the project so you can check it.

[![Six-layer board before and after routing](media/video-en.jpg)](https://youtu.be/-KCxW433rJo)

*Watch the 1:27 feature video. [Chapter notes](docs/en/video-chapters.md) say what each part shows.*

## Supported tools

| Tool | Versions | What Knit works on |
| --- | --- | --- |
| Altium Designer | 6.9, 18, 22, 26 | PCB layout and routing |
| Cadence Allegro | SPB 16.6, 26.1 | PCB layout and routing |
| Cadence OrCAD Capture | SPB 16.6, 26.1 | Schematic edits |

Available features vary by tool and version. Typical boards have 1–8 layers, up to 1,000 components, and up to 3,000 pins. The client runs on 64-bit Windows. See [compatibility](docs/en/compatibility.md).

## Three boards, with the work that was left

| Board | Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- | --- |
| [Gigabit Ethernet data acquisition, 6 layers](cases/en/ethernet-daq.md) | 8.5 h | 40 min | 3 h |
| [4G dual-camera main board, 4 layers](cases/en/dual-camera.md) | 7 h | 2 h | 1 h |
| [64-channel voltage and current monitor, 2 layers](cases/en/64-channel-monitor.md) | 15 h | 6 h | 2 h |

Engineers estimated the manual and finishing times. Knit runtime was recorded during each task.

On the six-layer board, the engineer moved the FPGA and locked it in place. Knit repositioned the Ethernet PHY and the ADC, then routed the board. Of 551 unrouted connections, one remained on 3V3_ADC between pins 57 and 60 of U15. The finishing estimate includes high-speed routing adjustments, ground pours and design rule checks.

[AI PCB evaluation guide](https://knitpcb.ai/en/ai-pcb.html) · [Download timings and sources for all three boards (CSV)](https://knitpcb.ai/en/knitpcb-ai-pcb-trials.csv)

## Documentation

- [Get started](docs/en/getting-started.md): download, check the installer, request a trial, and make a first edit on a copy
- [What Knit does](docs/en/features.md): placement, routing, channel reuse, silkscreen, and the change log
- [Compatibility](docs/en/compatibility.md): EDA versions, board size, and what to check before a trial
- [FAQ](docs/en/faq.md): what Knit changes, what you can undo, and what a readback confirms
- [Case studies](cases/en/README.md): board images and before-and-after figures

## Free trial

Each company can request one free trial account. [Apply for Phase 2](https://knitpcb.ai/en/beta-phase2.html) on the website.

## About this repository

This repository holds product documentation. Knit is commercial software, and its source code isn't published here. If something differs from [knitpcb.com](https://knitpcb.com/en/), the website is current.

Knit is made by Shenzhen Qiyan Technology Co., Ltd. Altium Designer is a trademark of Altium. Allegro and OrCAD are trademarks of Cadence Design Systems. Knit is an independent product.
