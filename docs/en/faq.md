# FAQ

[Documentation home](../../README.md) · [简体中文](../zh/faq.md)

## What can Knit change in an existing project?

In Altium Designer or Cadence Allegro, you can keep connectors and critical parts in place while Knit adjusts other components and traces. In OrCAD Capture, Knit edits the schematic. See [compatibility](compatibility.md).

## How do I limit an edit to the parts around an FPGA?

Move the FPGA to the position you want, then tell Knit to keep it and the connectors fixed. Mark the region on the board, or describe it with text, voice, or a reference image.

## Will a trial change my original project?

Knit writes to the project you have open. For a first trial, copy the project, open the copy, and choose a small area to edit. Keep the original for comparison.

## What does the change log confirm?

The Knit panel in Altium Designer lists the components and traces it changed, the items it skipped, and what it read back. A readback confirms that the edit was applied. Check connectivity and design rules separately in the PCB project.

## Which edits can I undo?

In Altium Designer, you can undo placement, routing, and added ground stitching vias. In Allegro, you can undo component position changes. The undo command applies to the most recent supported edit.

## Where is the last unrouted connection on the six-layer board?

It's on the 3V3_ADC net, between pins 57 and 60 of ADC U15. The engineer still needs to connect it, review the high-speed, differential, and power traces, finish the ground pour, and run a design rule check. See the [case study](../../cases/en/ethernet-daq.md).

## Does Knit runtime include the engineering work after routing?

No. For the six-layer board, a fully manual revision was estimated at 8.5 hours. Knit ran for 40 minutes, and the engineer estimated another 3 hours of finishing work. The [three figures](../../cases/en/README.md) are listed separately.

## Is Knit open source?

No. Knit is commercial software. This repository holds its documentation.

## How do I get trial access?

Download the installer from the [official page](https://knitpcb.com/en/download.html). Each company can request one free trial account. Scan the WeChat code in the [trial section](https://knitpcb.com/en/#trial) and include your EDA tool, version, and intended task.

## Can we run Knit on our own network?

Contact us through the [website](https://knitpcb.com/en/#contact) to discuss your network requirements and the design software your team uses.
