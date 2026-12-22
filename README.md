# GNSS module board – u-blox MAX-M10, 4-layer PCB

<p align="center">
  <img src="images/pcb_3d.png" alt="3D view of the GNSS board" width="650">
</p>

A small GNSS receiver board designed in Altium Designer for the DTU course *34374 IoT Hardware and PCB Design* (Lecture 9 exercise, April 2026). The board is named **DTU GNSS-M10N v1.0** after the course specification: a u-blox MAX-M10 module powered from USB-C, with a coin-cell backup, a 50 Ω coplanar RF trace to a U.FL connector, and headers for UART and control signals.

The board was first designed as group work with Julian Würch, then I revised the whole layout in December 2026 (see [Section 5](#5-revision-december-2026)).

## 1. Specification

The course gave the following product specification:

- **GNSS module:** u-blox MAX-M10N-00B
- **Power:** 5 V from a USB-C connector or a 2-pin header, regulated to a 3.3 V main rail; a backup rail from an MS621FE coin cell
- **Antenna:** U.FL connector, compatible with both passive and active antennas
- **Interfaces:** a 4-pin UART header (3V3, GND, TXD, RXD) and a 4-pin control header (RST, EINT, PPS, SAFE)
- **Status LEDs:** exactly two, PWR (3.3 V present) and PPS (driven by the module time pulse)
- **Layout:** 4 layers, 50 Ω coplanar trace from the module to the U.FL connector, as short as possible, connectors on accessible board edges, and silkscreen labels for every signal

## 2. Design choices

The theory questions of the exercise were answered from the MAX-M10 datasheet and integration manual before drawing the schematic. The full answers are in [docs/design_analysis.pdf](docs/design_analysis.pdf).

- **Supply.** VCC (core and RF) and V_IO (digital IOs, clock, backup domain) both accept 3.3 V, so they are tied together on the 3.3 V rail. VIO_SEL is left open, which selects the 3.3 V IO range.
- **Regulator.** The module needs 9.5 mA during acquisition and up to 100 mA of inrush current. The Diodes AP2112M-3.3TRG1 accepts up to 6 V at its input and delivers 600 mA, with 1 µF capacitors on input and output.
- **Backup supply.** The MS621FE keeps the real-time clock and the orbit data alive when the main supply is off, so the receiver restarts in a few seconds (hot / warm start) instead of minutes. A Schottky diode stops the cell from discharging into the 3.3 V rail, and a 3.3 kΩ resistor limits its charge current.
- **Antenna.** The board supports an active antenna. VCC_RF feeds it through the u-blox reference network (integration manual, Figure 28): a 10 Ω resistor to limit the current if the antenna is short-circuited, a 10 nF capacitor to filter the supply, and a 27 nH inductor that keeps the RF signal out of the supply. A passive antenna also works on the same connector.
- **USB-C.** The connector is used for power only. CC1 and CC2 have the 5.1 kΩ pull-downs that tell a USB-C charger to supply 5 V; the data lines are not connected.

## 3. PCB layout

<p align="center">
  <img src="images/pcb_layers.png" alt="The four copper layers" width="800">
</p>

The board uses the JLCPCB 4-layer stackup JLC04161H-3313 (1.6 mm, 0.1 mm prepreg between the top layer and the first inner layer) and a set of Altium design rules for JLCPCB 4-layer, 1 oz boards (0.102 mm minimum track and clearance). Every layer carries a GND pour, and the first inner layer is a solid GND plane, the reference for the RF trace. A grid of GND vias every 2.5 mm stitches the four layers together.

<p align="center">
  <img src="images/rf_detail.png" alt="RF trace between the U.FL connector and the module" width="500">
</p>

**RF trace.** The U.FL connector sits at the board edge, right next to the RF_IN pin of the module, so the trace is only a few millimetres long. It is a grounded coplanar waveguide: the width (0.146 mm) was computed with the Altium impedance solver for 50 Ω, with a 0.2 mm gap to the top GND pour. The gap was chosen as a compromise between manufacturability and impedance tolerance, and a dedicated clearance rule keeps the pour exactly at that distance. The antenna supply components (R_ANT, C_ANT, L1) are grouped next to the trace, and GND vias run along it.

Other layout rules: 0.4 mm tracks for the 5 V and 3.3 V rails, USB-C, U.FL and both headers on the board edges, and silkscreen labels for PWR, PPS, RST, SAFE, EINT, TXD, RXD, 3V3, GND and VBAT. The DRC runs with **0 violations**.

<p align="center">
  <img src="images/pcb_top.png" alt="Top view of the board" width="420">
  <img src="images/pcb_bottom.png" alt="Bottom view of the board" width="420">
</p>

## 4. Work repartition

| Task | Who |
|---|---|
| Design analysis (theory questions) | Lyna Rebaï and Julian Würch |
| Schematic | Lyna Rebaï |
| Initial PCB layout | Julian Würch |
| Revision of the schematic and full layout revision (Dec 2026) | Lyna Rebaï |

## 5. Revision (December 2026)

Before publishing the board, I checked the submitted design against the assignment, the u-blox documentation and the JLCPCB rules.

| Issue found | Fix | Source |
|---|---|---|
| Unannotated designators (J?, BT?) | Annotated (J1, BT1) | - |
| USB-C CC resistors were 750 Ω (library placeholder): a USB-C charger would not supply 5 V | 5.1 kΩ on CC1 and CC2 | USB Type-C specification |
| Antenna supply was a single inductor | 10 Ω resistor and 10 nF capacitor added, as in the reference network | u-blox integration manual, Figure 28, Tables 52 and 53 |
| RF impedance profile set up as a simple microstrip, while the assignment asks for a coplanar waveguide | Coplanar profile, 0.146 mm width and 0.2 mm gap for 50 Ω | Assignment, Altium impedance solver |
| Only few vias on the whole board, and no complete ground planes | GND pour on all four layers, solid GND on the first inner layer, via stitching every 2.5 mm | - |

Possible improvements for a next revision: a horizontal USB-C receptacle instead of the vertical one, so that the cable lies flat; LNA_EN is not used, so the active antenna stays powered at all times (it could switch the antenna supply in power-save mode); the optional antenna supervisor (open / short detection) is not implemented; and the board could be made smaller. The board was designed but not manufactured, as the exercise only covered the design.

## Files

- `hardware/`: Altium project (`GNSS_M10.PrjPcb`), schematic, PCB, footprint library and JLCPCB stackup
- `outputs/GNSS_M10_schematic.pdf`: schematic
- `outputs/GNSS_M10_BOM.xlsx`: bill of materials
- `outputs/GNSS_M10_gerbers.zip`: Gerber files (RS-274X, mm) and NC drill files
- `outputs/GNSS_M10.step`: 3D model of the assembled board
- `docs/design_analysis.pdf`: answers to the design questions of the exercise

The footprint uses the MAX-M10M-00B library part. The MAX-M10N-00B required by the assignment is pin-compatible with it and can be fitted on the same footprint.
