# Daniel Keyboard

A custom keyboard designed with **SolidWorks** (case/plate) and **KiCad** (PCB).

> Status: In development

<!-- Add a render or photo: ![Render](docs/images/render.png) -->

## Specs

| | |
|---|---|
| Layout | TBD (e.g. 65%, 75%, TKL) |
| Switches | TBD (e.g. MX-compatible hotswap) |
| MCU | TBD (e.g. RP2040, ATmega32U4) |
| Firmware | TBD (QMK / ZMK / other) |
| Case | TBD (material, mount style) |

## Repository Structure

```
pcb/          KiCad project, custom libraries, fabrication outputs
cad/          SolidWorks parts, assemblies, drawings, and exports (STEP/DXF/STL)
firmware/     Keyboard firmware config
docs/         Build guide, notes, images
datasheets/   Component datasheets
```

## Tools

- KiCad (version TBD)
- SolidWorks (version TBD)
- Git LFS (required for CAD files)

## Getting Started

```bash
git lfs install
git clone https://github.com/dannypanda-hub/daniel-keyboard.git
```

Open `pcb/daniel-keyboard.kicad_pro` in KiCad. Custom symbols and footprints are
referenced relative to the project (`${KIPRJMOD}/libs/...`).

If you do not have SolidWorks, use the STEP/DXF/STL files in `cad/exports/`.

## Fabrication

Gerbers, drill files, BOM, and pick-and-place files live in `pcb/fabrication/`.
Releases are tagged (e.g. `v0.1-prototype`) so you can see exactly what was ordered.

## Roadmap

- [ ] Schematic
- [ ] PCB layout
- [ ] Plate + case design
- [ ] Firmware
- [ ] Prototype order
- [ ] Build guide

## License

TBD. See https://choosealicense.com. Hardware projects often use CERN-OHL or CC BY-SA.
