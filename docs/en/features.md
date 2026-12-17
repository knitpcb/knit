# What Knit does

[Documentation home](../../README.md) · [简体中文](../zh/features.md)

Available features vary by EDA tool and version. Check [compatibility](compatibility.md) or ask about a specific task when you [request a trial](https://knitpcb.com/en/#trial).

## Takes instructions in four ways

- Text
- Voice
- A reference image
- Markup on the board

Use text or voice to describe how parts should relate to each other. Mark an area on the board or attach an image when you want to specify a region or orientation.

## Places related parts

Knit reads components, pins, and nets from the schematic and PCB layout, then groups parts by circuit function. Connectors and locked parts stay where they are.

On a [data acquisition board](../../cases/en/ethernet-daq.md), the engineer moved the FPGA and locked it. Knit placed the Ethernet PHY between the port and the FPGA, then aligned the ADC with its RF connector.

![Parts placed around the FPGA in Altium Designer](../../media/fpga-placement.jpg)

In the [feature video](video-chapters.md), Knit also creates a Room for each circuit block and places 76 components on a 75 × 75 mm board.

## Routes to your design rules

Knit routes across the copper layers using the rules in your project. On the six-layer acquisition board, unrouted connections fell from 551 to one, and Knit added 389 vias. The engineer still had about 3 hours of finishing work.

## Reuses a finished channel

Finish one channel, and Knit can match nets across the others to copy its placement and local routing. In the video, it applies the layout to 64 channels on each side of a board and reads back all 128.

## Cleans up the silkscreen

Knit repositions reference designators and checks silkscreen clearances. In the video, it updates 222 labels across both sides and adds 2 leader lines.

## Reads every edit back

In Altium Designer, the change log lists the components and traces Knit changed, what it skipped, and what it read back from the project. A matching readback confirms that the edit was applied. It doesn't replace a design rule check.

## Undoes supported edits

| Tool | Edits you can undo |
| --- | --- |
| Altium Designer | Component placement, routing, and added ground stitching vias |
| Cadence Allegro | Component position changes |

## What stays with the engineer

You make the design decisions and sign off on the board. Before production, check connectivity and DRC results, confirm the stackup and impedance targets, and evaluate signal integrity, power integrity, thermal performance, and EMC.
