# Evaluating AI PCB layout and routing on three boards

[Documentation home](../../README.md) · [简体中文](../zh/README.md) · [KnitPCB evaluation guide](https://knitpcb.com/en/ai-pcb.html)

Knit places components and routes traces in existing Altium Designer and Cadence Allegro projects. To compare AI PCB design tools, give each one the same board, libraries, placement constraints and design rules. Save a separate copy of each result and reopen it in your PCB editor.

On the six-layer acquisition board, Knit reduced the unrouted count from 551 to one. Two clock pads lie between the endpoints of the remaining connection. On the 64-channel monitor, 93 short-circuit violations involving copper pours remained. Record open connections and rule violations separately.

## How much work was left?

| Board | Manual estimate | Knit runtime | Finishing estimate |
| --- | --- | --- | --- |
| [Gigabit Ethernet data acquisition, 6 layers](ethernet-daq.md) | 8.5 h | 40 min | 3 h |
| [4G dual-camera main board, 4 layers](dual-camera.md) | 7 h | 2 h | 1 h |
| [64-channel voltage and current monitor, 2 layers](64-channel-monitor.md) | 15 h | 6 h | 2 h |

The Knit team reported runtimes for these three jobs. Engineers estimated the time for a fully manual revision and for the work left after each run. The three tasks differ, so compare times within each row.

On the acquisition board, **40 minutes of runtime plus an estimated 3 hours of finishing work** comes to about 3 hours 40 minutes if done in sequence. Include any additional setup, instruction and rework time before comparing that total with the 8.5-hour manual estimate.

[Download the three records with source links (CSV)](https://knitpcb.com/en/knitpcb-ai-pcb-trials.csv) · [Try your own times](https://knitpcb.com/en/ai-pcb.html#worksheet)

## What remained on each board

| Board | What changed | Work remaining |
| --- | --- | --- |
| Data acquisition | The PHY and ADC moved after the FPGA. Unrouted connections fell from 551 to one. | Connect 3V3_ADC, refine high-speed, differential, and power routing, finish the ground pour, run DRC, and export Gerbers. |
| Dual camera | A second SIM was added, and J17 moved to I²C2. The mounting holes stayed in place. | Complete the ground pour and export Gerbers. |
| 64-channel monitor | The ADCs moved to opposite sides, and the board width went down to 47 mm. | Resolve 93 shorts involving copper pours, rerun the checks, and export Gerbers. |

These are project reports from the Knit team. [Inspect the board images at full size](https://knitpcb.com/en/cases.html).

## Check the saved files in Altium Designer

### Where would the last trace go?

[Download the DAQ projects before and after routing (ZIP, 7.4 MB)](https://github.com/knitpcb/pcb-case-01/raw/13f031a6876f62224030bab94ff842c947e75ba8/PCB-01-DAQ-AD.zip) · [Project notes](https://github.com/knitpcb/pcb-case-01)

Both files use the same placement. Open `DAQ_1G_Ethernet.PcbDoc` from `02-after`. In PCB Filter, enter `IsConnection And InNet('3V3_ADC')`. Zoom in on U15. The centers of pads 57 and 60 are 1.5 mm apart. A straight trace on that layer would cross pads 58 and 59, the differential clock pair. Compare the route you would take with the available layers and clearance rules.

[See the U15 pin map](https://knitpcb.com/en/case-ethernet-daq.html#project)

### Does the copper fit inside the outline?

A separate 128-channel layout illustrates a placement check. It has no timing entry in the table above.

[Download both 128-channel layouts (ZIP, 2 MB)](https://github.com/knitpcb/pcb-case-02/raw/5a992edc25bee379355ad3bde5880fabda798ee3/PCB-02-128CH-AD.zip) · [Project notes](https://github.com/knitpcb/pcb-case-02)

1. Open `Matrix_SHDQ_20261208.PcbDoc` in each folder, one at a time. Show bottom copper. The right board edge is at X = 210.068 mm. Locate `R1_CH24` beside it.
2. In `02-after`, the footprint origin is 0.762 mm inside the outline, yet pad 2 is centered 0.023 mm outside it. Half the pad width adds 0.400 mm. The copper extends about **0.423 mm** beyond the outline.
3. [Simulate a 0.200 mm inward shift](https://knitpcb.com/en/pcb-layout.html#edge-check). All 17 CH24 pad centers are then inside. Five pads still overhang. This shift only changes the plot.

## Worksheet for a trial

Copy the table for each candidate. Use the same endpoint for every run, such as passing the agreed design rules and preparing the manufacturing files. If tasks overlap, record elapsed time separately.

| Record | Starting board | Saved tool output | After manual edits |
| --- | --- | --- | --- |
| Project, revision and EDA version | | | |
| Locked parts that moved | | | |
| Unrouted connections | | | |
| Shorts and clearance violations, by type | | | |
| Nets or components needing attention | | | |
| Elapsed time and engineer time, separately | | | |
