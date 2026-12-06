# Analog Front-End (AFE) Sensor Conditioning PCB

A compact 2-layer (23×23 mm) Analog Front-End PCB designed in KiCad for conditioning low-level sensor signals prior to microcontroller ADC sampling (ESP32/STM32).

## Circuit Architecture
- **Op-Amp:** LMV358 (SOIC-8, Single-Supply +5V, Rail-to-Rail Output)
- **Stage 1 (Gain):** Non-inverting amplifier (`G = 1 + R2/R1 = 2` with `R1 = R2 = 10 kΩ`)
- **Stage 2 (Filtering & Buffering):** 1st-order passive RC low-pass anti-aliasing filter (`R3 = 1 kΩ`, `C2 = 10 nF`, `fc ≈ 15.9 kHz`) followed by a unity-gain buffer
- **PCB Design Highlights:** 0805 SMD passives, dedicated 100 nF local decoupling capacitor (`C1`), and an uninterrupted bottom-layer (`B.Cu`) Ground Plane.

## Visuals
### Schematic
![Schematic](docs/schematic.png)

### 3D PCB Render
| Top View | Bottom View |
| :---: | :---: |
| ![PCB Top](docs/pcb_top.png) | ![PCB Bottom](docs/pcb_bottom.png) |

## Repository Structure
- `hardware/afe_board/` — KiCad project, schematic, PCB layout, and Gerber fabrication files
- `sim/` — LTspice simulation files
- `docs/` — Documentation and renders
