# Universal Zigbee Sensor Board (ESP32-H2-Supermini)

![KiCad 10.0](https://img.shields.io/badge/KiCad-10.0-314CB0?logo=kicad&logoColor=white)
![PCB Layers](https://img.shields.io/badge/PCB-2--Layer%20(65.0%20x%2025.4%20mm)-2E7D32)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

![Board Render](./zigbee-universal-sensor-kicad.jpg)

## Overview

This repository contains the **KiCad 10** hardware design files for a universal Zigbee sensor carrier board built around the **ESP32-H2-Supermini** module. Every GPIO comes out on a 2.54 mm port with its own 3.3 V and GND pin, so a three-wire sensor plugs straight in. The board runs from USB-C, from any 5 to 20 V DC plug, or from a single lithium cell.

> **Rev 2.0 has not been built or tested yet.** It passes KiCad's electrical and design rule checks. See [What changed in rev 2.0](#what-changed-in-rev-20) before you reuse wiring or a case made for rev 1.

| Top | Bottom |
| --- | --- |
| ![Top](./images/board-top.jpg) | ![Bottom](./images/board-bottom.jpg) |

## Table of Contents

- [Features](#features)
- [Board Specifications](#board-specifications)
- [What changed in rev 2.0](#what-changed-in-rev-20)
- [Power Architecture](#power-architecture)
- [Header Pinout Reference](#header-pinout-reference)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Repository Structure](#repository-structure)
- [Hardware & Assembly Safety Notes](#hardware--assembly-safety-notes)
- [Getting Started](#getting-started)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Features

- **ESP32-H2-Supermini Core (`U1`):** Zigbee / IEEE 802.15.4 and Bluetooth LE. The USB-C socket sits at the board edge and the antenna sits over a cut-out.
- **Sensor Ports:** 17 GPIOs on `J1`–`J4` and `J7`, each with a 3.3 V and a GND pin beside it. `J6` carries the serial console, `+5V` and `GND`.
- **5 to 20 V Input:** Barrel jack (`J8`) into an `AP63205` switching regulator (`U2`), with a resettable fuse, reverse-plug protection and a surge diode. There is no jumper to set.
- **Battery Pads:** `B+` / `B-` (`TP1`, `TP2`) on the back, under the module.
- **Compact Form Factor:** 65.0 mm × 25.4 mm, 2 layers, rounded corners, four M2 holes in the corners.
- **Self-Contained KiCad Project:** Project-local symbols and footprints (`libs/`) and STEP models (`3d-models/`).

## Board Specifications

| Parameter | Specification |
| --- | --- |
| EDA Tool | KiCad 10 (files do not open in KiCad 9) |
| Board Dimensions | 65.0 mm × 25.4 mm, 3 mm corner radius |
| Copper Layers | 2 layers (`F.Cu`, `B.Cu`), ground on both |
| Board Thickness | 1.6 mm |
| Mounting Holes | 4× 2.2 mm for M2 screws, 59.8 mm × 20.2 mm apart, 2.6 mm from the edges |
| Smallest Track / Gap / Drill | 0.2 mm / 0.2 mm / 0.3 mm |
| Primary Module | ESP32-H2-Supermini (`U1`) |
| Voltage Regulator | AP63205WU-7 switching regulator (`U2`) |
| DC Input | 5 V to 20 V, center positive |
| Power Indicator | 0805 LED (`D1`) on `+5V` |

## What changed in rev 2.0

| Rev 1 | Rev 2.0 |
| --- | --- |
| 3.3 V reached no header, and there was one `GND` pin | Every GPIO on `J1`–`J4` and `J7` has its own 3.3 V and `GND` pin |
| The USB-C socket faced parts on the board | The USB-C socket sits at the board edge |
| Header `J4` sat about 2 mm in front of the antenna, over copper | The board is cut away under the antenna, with no copper around it |
| `JP1` sent the jack straight to `+5V` by default, so a 12 V plug would destroy the module | No jumper. Any 5 to 20 V plug gives 5 V |
| LM7805 linear regulator, which turns the extra voltage into heat | Switching regulator, which runs much cooler |
| No protection on the jack | Fuse, reverse-plug protection and surge diode |
| The regulator and a USB port could feed each other | `D2` stops USB power flowing back into the regulator |
| `C1`–`C5` and `R1` had no values | Every part has a value |
| 7 layout errors in the design rule check | 0 errors and 0 warnings |

**Check these before you reuse something made for rev 1:**

- The outline changed from 33.5 × 51.0 mm to 65.0 × 25.4 mm, and all four mounting holes moved. A rev 1 case will not fit.
- The signal order on `J1`, `J2`, `J3`, `J4`, `J6` and `J7` is the same, but the headers moved and have two more rows (`3V3`, `GND`), except `J6`.
- `J4` lost its unused fourth position.
- `+5V` pins read about 4.7 V when the board runs from the jack, because of `D2`. With a 5 V plug, expect about 4.5 V. These are calculated, not measured.
- `JP1` and `C5` are gone.

## Power Architecture

![Schematic](./images/schematic.png)

`J8` → `F1` (1.1 A resettable fuse) → `Q1` (blocks a reversed plug) → `D3` (surge diode) → `U2` (`AP63205`, 5 V) → `D2` → `+5V` → module, which makes the 3.3 V.

- **DC Input:** 5 V to 20 V, center positive. Plan on 0.8 A at most in total from `+5V`.
- **3.3 V Pins:** Fed by the small regulator on the module. Plan on 200 mA at most for all sensors together, and check your module's regulator if you need more.
- **USB and Jack Together:** `D2` keeps USB power out of the regulator. If the jack is powered while the USB cable goes to a computer that is off, the board can still push current into that computer's port, if your module joins its `5V` pin straight to USB, as most SuperMini boards do.
- **Battery Pads (`TP1`, `TP2`):** Wired to the module's `B+` and `B-` pads, with `C3` across them. Use one lithium cell with its own protection circuit. The module charges it.

## Header Pinout Reference

On `J1`–`J4` and `J7`, the row marked **S** is the GPIO, **V** is 3.3 V and **G** is `GND`. The square pad is pin 1.

| Connector | Type | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Power rows |
| --- | --- | --- | --- | --- | --- | --- |
| `J1` | 3×4 Port | `GPIO14` | `GPIO13` | `GPIO12` | `GPIO11` | 5–8 `3V3`, 9–12 `GND` |
| `J2` | 3×4 Port | `GPIO0` | `GPIO1` | `GPIO2` | `GPIO3` | 5–8 `3V3`, 9–12 `GND` |
| `J3` | 3×4 Port | `GPIO4` | `GPIO5` | `GPIO8` | `GPIO27` | 5–8 `3V3`, 9–12 `GND` |
| `J4` | 3×3 Port | `GPIO22` | `GPIO25` | `GPIO26` | — | 4–6 `3V3`, 7–9 `GND` |
| `J7` | 3×2 Port | `GPIO10` | `GPIO9` | — | — | 3–4 `3V3`, 5–6 `GND` |
| `J6` | 1×4 Socket | `GND` | `GPIO23` (RX) | `GPIO24` (TX) | `+5V` | — |
| `J8` | Barrel Jack | 5–20 V (center) | `GND` | `GND` (switch) | — | — |
| `TP1` / `TP2` | Battery Pads | `B+` / `B-` | — | — | — | — |

**Pins that need care:**

- `GPIO8` and `GPIO9` (marked `*`) choose how the chip starts. A sensor must not pull them low at power-up. `GPIO8` also drives the module's RGB LED.
- `GPIO13` also drives the module's blue LED.
- `GPIO25` is read at startup to choose the debug interface.
- `GPIO26` and `GPIO27` are the USB data lines. Using them for a sensor stops USB flashing.
- `GPIO1`–`GPIO5` can read analog voltages.

## Bill of Materials (BOM)

| Reference | Qty | Value | Footprint / Package | Role |
| --- | --- | --- | --- | --- |
| `U1` | 1 | ESP32-H2-Supermini | `libs:ESP32H2-Supermini` | Zigbee / BLE module |
| `U2` | 1 | AP63205WU-7 | TSOT-23-6 | 5 V switching regulator |
| `L1` | 1 | 4.7 µH, 2 A or more (Sunlord SWPA4030S4R7MT) | 4 × 4 × 3 mm | Regulator inductor |
| `F1` | 1 | 1.1 A, 33 V (Littelfuse 1812L110/33MR) | 1812 | Resettable fuse |
| `Q1` | 1 | AO3401A | SOT-23 | Reverse-plug protection |
| `D2` | 1 | B5819W | SOD-123 | Keeps USB power out of the regulator |
| `D3` | 1 | SMAJ20A | SMA | Surge protection |
| `D4` | 1 | 10 V Zener (MM3Z10V) | SOD-323 | Protects the gate of `Q1` |
| `D1` | 1 | Green LED | 0805 | `+5V` indicator |
| `R1` | 1 | 1 kΩ | 0603 | LED resistor |
| `R2` | 1 | 100 kΩ | 0603 | Turns on `Q1` |
| `C1`, `C2` | 2 | 22 µF, 25 V, X5R or X7R | 0805 | Regulator output |
| `C3`, `C7`, `C8` | 3 | 10 µF, 16 V, X5R or X7R | 0805 | Battery (on the back), 3.3 V and 5 V decoupling |
| `C4` | 1 | 10 µF, 35 V, X5R or X7R | 1206 | Regulator input |
| `C6` | 1 | 100 nF, 50 V | 0603 | Regulator bootstrap |
| `J1`–`J3` | 3 | three 1×4 sockets or pin strips each | `libs:Sensor_Port_3x04` | Sensor ports |
| `J4` | 1 | three 1×3 | `libs:Sensor_Port_3x03` | Sensor port |
| `J7` | 1 | three 1×2 | `libs:Sensor_Port_3x02` | Sensor port |
| `J6` | 1 | 1×4 socket | 2.54 mm | Serial console and 5 V |
| `J8` | 1 | DC barrel jack | `BarrelJack_Horizontal` | DC input |
| `TP1`, `TP2` | 2 | 4 mm pads | — | Battery solder pads |
| `H1`–`H4` | 4 | 2.2 mm holes | — | M2 screws |

All parts sit on the top except `C3`, which is soldered on the back with the battery wires.

## Repository Structure

```text
universal-zigbee-sensor-kicad/
├── zigbee-universal-sensor-kicad.kicad_pro          # KiCad 10 project file
├── zigbee-universal-sensor-kicad.kicad_sch          # Top-level schematic (references wireless_module)
├── wireless_module.kicad_sch                        # Main circuit schematic sheet
├── zigbee-universal-sensor-kicad.kicad_pcb          # 2-layer PCB layout (65.0 x 25.4 mm)
├── zigbee-universal-sensor-kicad.round-tracks-config # Round-tracks plugin configuration
├── zigbee-universal-sensor-kicad.jpg                # 3D render preview of the board
├── images/                                          # Board pictures and schematic
├── fp-lib-table                                     # Project-local footprint library table
├── sym-lib-table                                    # Project-local symbol library table
├── libs/
│   ├── ESP32H2-Supermini.kicad_mod                  # Custom ESP32-H2-Supermini footprint
│   ├── ESP32H2-Supermini.kicad_sym                  # Module and sensor port symbols
│   ├── Sensor_Port_*.kicad_mod, Socket_*, BarrelJack_* # Port, socket and jack footprints
│   └── esp32h2.kicad_sym                            # ESP32-H2 symbol library
├── 3d-models/
│   ├── ESP32 H2 Supermini.step                      # STEP model referenced by U1
│   └── ESP32-C3 SuperMini_TH--3DModel-STEP-56544.STEP # Reference SuperMini STEP model
├── SECURITY.md                                      # Vulnerability & safety reporting policy
└── LICENSE                                          # MIT License
```

## Hardware & Assembly Safety Notes

- **Rev 2.0 Is Untested:** Power the first board from a current-limited supply with the module left off, and check `+5V` before you solder the module on.
- **Input Range:** Never connect more than 20 V to `J8`. The surge diode starts to conduct above that.
- **Battery:** Use only a lithium cell with its own protection circuit, and check `B+` and `B-` before soldering. Nothing on this board protects against a reversed cell.
- **3.3 V Logic Levels:** ESP32-H2 GPIOs operate at **3.3 V logic** and are not 5 V tolerant. Use level shifting if connecting 5 V sensors to `J1`–`J4`, `J6`, or `J7`.
- **Pre-Fabrication Verification:** Run KiCad **ERC** (Electrical Rules Check) and **DRC** (Design Rules Check) and inspect generated Gerbers in a Gerber viewer before sending files to a PCB fab.

## Getting Started

### Prerequisites

- **KiCad 10** or later (Windows, macOS, or Linux).
- ESP32-H2-Supermini pinout / datasheet and datasheets for your target sensors.
- **ESP-IDF** (or another ESP32-H2 compatible toolchain) for developing and flashing Zigbee firmware.

### Setup & Workflow

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Zektopic/universal-zigbee-sensor-kicad.git
   cd universal-zigbee-sensor-kicad
   ```
2. **Open the Project in KiCad:**
   - Launch KiCad 10.
   - Select **File → Open Project...** and open `zigbee-universal-sensor-kicad.kicad_pro`.
3. **Inspect & Customize:**
   - **Schematic Editor:** Open `zigbee-universal-sensor-kicad.kicad_sch` (and descend into the `wireless_module` hierarchical sheet) to review the circuit.
   - **PCB Editor:** Open `zigbee-universal-sensor-kicad.kicad_pcb` to inspect placement, routing, and the 3D view (`Alt+3`). Project-local libraries are configured via `fp-lib-table` and `sym-lib-table` using `${KIPRJMOD}`.
4. **Run Checks & Generate Fabrication Files:**
   - Run **ERC** in the Schematic Editor and **DRC** in the PCB Editor.
   - Generate Gerbers and drill files via **File → Fabrication Outputs → Gerbers (.gbr)...** and **Generate Drill Files...**.
5. **Fabricate, Assemble & Program:**
   - Order the 2-layer, 1.6 mm PCB from your preferred manufacturer.
   - Solder components carefully, and check `+5V` with a multimeter before fitting the ESP32-H2-Supermini.
   - Flash your Zigbee firmware using ESP-IDF and test connected sensors.

## Security

See [`SECURITY.md`](SECURITY.md) for supported versions and private reporting of security or hardware safety issues. Do not open public issues for vulnerabilities.

## Contributing

Issues and pull requests are welcome. Keep changes focused, run KiCad ERC/DRC after any schematic or layout edits, and avoid committing generated fabrication outputs, KiCad backup/lock files, or local machine paths.

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.
