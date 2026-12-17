# 64-channel voltage and current monitor

[All case studies](README.md) · [简体中文](../zh/64-channel-monitor.md) · [Interactive version](https://knitpcb.com/en/case-voltage-monitor.html)

Two layers.

An 85 mm board had to fit into a space 47 mm wide without losing a channel. Knit placed the two ADCs on opposite sides of the PCB and lined up the five pairs of input and output terminals along the long edges.

| Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- |
| 15 h | 6 h | 2 h |

## Before and after

| Before | After |
| --- | --- |
| <img src="../../media/monitor-before.png" alt="Original board, 85 mm wide" width="340"> | <img src="../../media/monitor-after.png" alt="Revised board, 47 mm wide" width="188"> |

| Parameter | Before | After |
| --- | --- | --- |
| Width × length | 85 × 168 mm | 47 × 186 mm |
| Board area | 14,280 mm² | 8,742 mm² |
| Mounting hole spacing | 143 mm | 170 mm |
| U14 / U15 | Bottom / bottom | Bottom / top |
| Channels | 64 | 64 |

The bounding box is 38.8% smaller. All 604 pads stayed on their original nets, and the 5 V input and output traces are each 6 mm wide.

## What the engineer still had to do

- Resolve 93 shorts involving copper pours, then rerun the checks
- Export the Gerber files
