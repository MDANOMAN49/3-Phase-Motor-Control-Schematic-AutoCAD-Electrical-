# 3-Phase Motor Control Schematic (AutoCAD Electrical)

An industrial electrical schematic illustrating a **3-phase motor drive and brake control circuit** (`004.dwg`), designed in **AutoCAD Electrical**. This repository includes the native CAD source drawing alongside browser-friendly PNG and PDF exports for quick inspection without requiring CAD software.

![3-Phase Motor Control Schematic]<img width="959" height="572" alt="image" src="https://github.com/user-attachments/assets/b835539e-1983-45ec-b20b-31db4692d281" />

## Project Overview

This drawing represents a control and power schematic for a **0.33 HP 3-phase main drive motor** (`-M-M1`) with an associated drive/control unit (`-U1`), protective switching, relay/contactor logic, and an electromechanical brake circuit (`-M-DV2`).

### Key Circuit Highlights
* **3-Phase Power & Protection:** Three-phase supply bus (`4 mm²` / `2.5 mm²` wiring) routed through circuit protection/isolation devices (`-Q6`, `-Q7`, `25A`).
* **Main Drive Control (`-U1` & `-M-M1`):** Variable speed / drive module feeding the `0.33 HP` 3-phase main drive motor (`U, V, W` phases), with braking resistor terminals (`BR1, BR2`, `-R2`), digital/analog I/O (`DGT1`, `AO1`), and `+20V` control power.
* **Control Logic & Interlocks:** Relay/contactor contacts (`-K1`, `-K2`, `-Q7`) governing main drive enable and auxiliary brake/device switching.
* **Brake / Auxiliary Device (`-M-DV2`):** Dedicated branch feeding the brake coil assembly through terminal blocks (`-M-X2`).
* **Wire & Terminal Numbering:** Tagged terminals (`-X3`, `-M-X2`) and cross-referenced wire numbers following IEC-style industrial schematic conventions.

## Repository Structure

```text
autocad-3phase-motor-control/
├── README.md
├── cad/
│   └── 004.dwg               # Native AutoCAD Electrical source drawing
└── docs/
    ├── 004-schematic.png     # Quick-preview image export
    └── 004-schematic.pdf     # Zoomable PDF plot for detailed wire inspection
