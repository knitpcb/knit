# Get started

[Documentation home](../../README.md) · [简体中文](../zh/getting-started.md)

## 1. Check your EDA version

Knit works with Altium Designer, Cadence Allegro, and OrCAD Capture on 64-bit Windows. Look up your version in [compatibility](compatibility.md) first.

## 2. Download the installer

Download the Windows client from the [official download page](https://knitpcb.com/en/download.html). The page lists the current version, the file size, and the SHA-256 checksum.

## 3. Check the file

Open PowerShell in the download folder and run:

```powershell
Get-FileHash .\Knit-Windows-x64.exe -Algorithm SHA256
```

Compare the result with the checksum on the download page. The current build uses a self-signed development certificate, so Windows may not recognize the publisher.

## 4. Request a trial account

Each company can request one free trial account. Scan the WeChat code in the [trial section](https://knitpcb.com/en/#trial) and include:

- your EDA tool and its full version number
- layer count, component count, and pin count
- the edit you want to try, such as fixing an FPGA in place and moving the Ethernet PHY in Altium Designer 18

## 5. Make a first edit on a copy

Knit writes to the project you have open, so copy the project and open the copy. Keep the original for comparison.

1. Move the critical part, such as an FPGA, to where you want it.
2. Tell Knit which parts stay fixed. You can also mark the area it may change.
3. Describe the result you want. For example:

   > Keep U5 and the connectors fixed. Place U1 between the Ethernet jack and U5. Align U15 with RF1.

4. In Altium Designer, open the change log in the Knit panel. It shows which components and traces changed, what Knit skipped, and what it read back from the project.
5. Check connectivity and run a design rule check before you go further.
