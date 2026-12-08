# ZX Spectrum AY Stereo
This is *yet another* but opensource design of the ACB/ABC stereo enhancement for ZX Spectrum computers. Original electrical design by Ben Versteeg / [ByteDelight.com](https://www.bytedelight.com).

There are multiple variants of the wiring in the [docs](docs/) directory but the original installation manual from ByteDelight v2014 can be found [here](docs/bd-v2014-manual.pdf).

Added option to solder the additional resistors for +2/+3 models directly on board.

## Latest version
 - gerber data generated for JLCPCB are [here](r1/gerber/)
 - schematic for *r1* is [here](r1/ay-stereo-sch.pdf)

## Bill of materials (r1)
All resistors and capacitors are SMD 0805.

| Ref | Qty | Value | Package | Note |
|---|---|---|---|---|
| R1, R2, R3, R4 | 4 | 100k | 0805 | beeper / EAR / MIC mix from ULA |
| R5, R6 | 2 | 9k1 | 0805 | side channels |
| R7, R8 | 2 | 15k | 0805 | centre channel |
| R9, R10 | 2 | 2K2 (+2A / +3) or 820R (+2B) | 0805 | **+2A / +2B / +3 only**, leave empty on 128K / +2 |
| C1, C2 | 2 | 2.2nF | 0805 | low-pass to GND |
| C3, C4 | 2 | 220nF | 0805 | output coupling (X7R) |
| X1 | 1 | pin header 1×6, 2.54 mm | THT | soldered onto AY-3-8912 pins 1–6 |
| X2 | 1 | pin header 1×3, 2.54 mm (or wires) | THT | output to jack: R / GND / L |
| — | 1 | 3.5 mm stereo jack socket, panel mount | — | for 5 mm hole in the case |
| — | 2 | insulated wire | — | U34 / U35 pads to ULA pins 34 / 35 (or C202 / C204, R63 / R64, see schematic) |

SJ1 and SJ2 need no parts: they come pre-set to ACB by a copper trace. For ABC, cut the 1-2 links and bridge 2-3 with solder.

![Schematic of ay-stereo r1](r1/ay-stereo-sch.png)
![Top view of ay-stereo r1 PCB](r1/ay-stereo-top.png)
