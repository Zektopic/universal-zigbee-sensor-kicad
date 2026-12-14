# Universal Zigbee Sensor Board (ESP32-H2-Supermini)

![KiCad 9.0](https://img.shields.io/badge/KiCad-9.0-314CB0?logo=kicad&logoColor=white)
![PCB Layers](https://img.shields.io/badge/PCB-2--Layer%20(33.5%20x%2051.0%20mm)-2E7D32)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

![Board Render](./zigbee-universal-sensor-kicad.jpg)

## Overview

This repository contains the **KiCad 9.0** hardware design files for a universal Zigbee sensor carrier board built around the **ESP32-H2-Supermini** module. It exposes the module's GPIOs across standard 2.54 mm headers and provides flexible power input options (5 V regulated input, higher-voltage DC input via an onboard LM7805 regulator, or battery pads) in a compact 2-layer PCB.

## Table of Contents

- [Features](#features)
- [Board Specifications](#board-specifications)
- [Power Architecture & Jumper Configuration](#power-architecture--jumper-configuration)
- [Header Pinout Reference](#header-pinout-reference)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Repository Structure](#repository-structure)
- [Hardware & Assembly Safety Notes](#hardware--assembly-safety-notes)
- [Getting Started](#getting-started)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Features

- **ESP32-H2-Supermini Core (`U1`):** Uses the Espressif ESP32-H2-Supermini module for Zigbee / IEEE 802.15.4 connectivity.
- **Universal Sensor Breakout:** Breaks out 20 GPIO pins plus `+5V` and `GND` across standard 2.54 mm vertical pin socket headers (`J1`–`J4`, `J6`, `J7`).
- **Flexible Power Input:** Horizontal barrel jack (`J8`) with a 3-pad solder jumper (`JP1`) to select either direct 5 V operation or regulated step-down via an `LM7805` (`U2`), plus dedicated `B+` / `B-` battery test pads (`TP1`, `TP2`).
- **Compact Form Factor:** 33.50 mm × 51.00 mm 2-layer board with four 2.0 mm corner mounting holes (`H1`–`H4`).
- **Self-Contained KiCad 9.0 Project:** Includes project-local symbol/footprint tables (`sym-lib-table`, `fp-lib-table`), custom ESP32-H2-Supermini libraries (`libs/`), and STEP 3D models (`3d-models/`).

## Board Specifications

| Parameter | Specification |
| --- | --- |
| EDA Tool | KiCad 9.0 (`eeschema` / `pcbnew`) |
| Board Dimensions | 33.50 mm × 51.00 mm |
| Copper Layers | 2 layers (`F.Cu`, `B.Cu`) |
| Board Thickness | 1.6 mm |
| Mounting Holes | 4× 2.0 mm (`H1`–`H4`) |
| Primary Module | ESP32-H2-Supermini (`U1`) |
| Voltage Regulator | LM7805 in TO-220-3 vertical package (`U2`) |
| Power Indicator | 4.0 mm THT LED (`D1`) with 0805 current-limiting resistor (`R1`) on `+5V` |

## Power Architecture & Jumper Configuration

External DC power enters through the horizontal barrel jack `J8` (`VCC` / `GND`) and is routed to the center pad (Pad 2) of the 3-pad solder jumper **`JP1`** (`SolderJumper_3_Bridged12`):

| `JP1` Configuration | Routing | Intended Input |
| --- | --- | --- |
| **Pads 1–2 bridged (default)** | `VCC` → `+5V` (bypasses `U2`) | Regulated **5 V DC** input on `J8` |
| **Pads 2–3 bridged** | `VCC` → `+12V` → `U2` (`LM7805`) → `+5V` | Unregulated **7 V–12 V DC** input on `J8` |

- **Battery Pads (`TP1`, `TP2`):** 4.0 mm test pads connected directly to the ESP32-H2-Supermini `B+` (pin 23) and `B-` (pin 24) pads, with decoupling capacitor `C3` across `B+` / `B-`.

## Header Pinout Reference

All breakout headers use 2.54 mm pitch vertical pin sockets. *(Note: `J5` is not used in the schematic/PCB.)*

| Connector | Type | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| --- | --- | --- | --- | --- | --- |
| `J1` | 1×4 Socket | `GPIO14` | `GPIO13` | `GPIO12` | `GPIO11` |
| `J2` | 1×4 Socket | `GPIO0` | `GPIO1` | `GPIO2` | `GPIO3` |
| `J3` | 1×4 Socket | `GPIO4` | `GPIO5` | `GPIO8` | `GPIO27` |
| `J4` | 1×4 Socket | `GPIO22` | `GPIO25` | `GPIO26` | *Unconnected* |
| `J6` | 1×4 Socket | `GND` | `GPIO23` | `GPIO24` | `+5V` |
| `J7` | 1×2 Socket | `GPIO10` | `GPIO9` | — | — |
| `J8` | Barrel Jack | `VCC` (center) | `GND` | `GND` (switch) | — |
| `TP1` / `TP2` | Test Pads (4.0 mm) | `TP1`: `B+` | `TP2`: `B-` | — | — |

## Bill of Materials (BOM)

Extracted directly from `wireless_module.kicad_sch` and `zigbee-universal-sensor-kicad.kicad_pcb`:

| Reference | Qty | Schematic Value | Footprint / Package | Net / Role |
| --- | --- | --- | --- | --- |
| `U1` | 1 | `ESP32-H2-SUPERMINI` | `libs:ESP32H2-Supermini` | Zigbee / BLE MCU module |
| `U2` | 1 | `LM7805_TO220` | `Package_TO_SOT_THT:TO-220-3_Vertical` | 5 V linear regulator (`+12V` → `+5V`) |
| `J1`–`J4`, `J6` | 5 | `Conn_01x04_Socket` | `PinSocket_1x04_P2.54mm_Vertical` | 4-pin GPIO / power breakout headers |
| `J7` | 1 | `Conn_01x02_Socket` | `PinSocket_1x02_P2.54mm_Vertical` | 2-pin GPIO breakout (`GPIO10`, `GPIO9`) |
| `J8` | 1 | `Barrel_Jack_Switch` | `Connector_BarrelJack:BarrelJack_Horizontal` | External DC power input |
| `JP1` | 1 | `SolderJumper_3_Bridged12` | `SolderJumper-3_P1.3mm_Bridged12_Pad1.0x1.5mm` | Power source selector (`+5V` vs `LM7805`) |
| `C1`, `C2` | 2 | `C` *(placeholder)* | `C_0805_2012Metric` (HandSolder) | `+5V` to `GND` decoupling |
| `C3` | 1 | `C` *(placeholder)* | `C_0805_2012Metric` (HandSolder) | `B+` to `B-` decoupling |
| `C4` | 1 | `C` *(placeholder)* | `C_0805_2012Metric` (HandSolder) | `VCC` to `GND` decoupling |
| `C5` | 1 | `C_Polarized` *(placeholder)* | `CP_Radial_D10.0mm_P3.80mm` | `VCC` to `GND` bulk electrolytic capacitor |
| `D1` | 1 | `LED` | `LED_THT:LED_D4.0mm` | `+5V` power indicator LED |
| `R1` | 1 | `R` *(placeholder)* | `R_0805_2012Metric` (HandSolder) | Current-limiting resistor for `D1` on `+5V` |
| `TP1`, `TP2` | 2 | `TestPoint` | `TestPoint_Pad_D4.0mm` | Battery solder pads (`B+`, `B-`) |
| `H1`–`H4` | 4 | `MountingHole` | `MountingHole_2mm` *(not in BOM)* | Mechanical mounting holes |

> **Note on Passive Values:** `C1`–`C5` and `R1` use generic KiCad placeholder values (`C`, `C_Polarized`, `R`) in the schematic. Select specific capacitance, voltage ratings, and resistance values (for example, LM7805 datasheet-recommended input/output capacitors rated above your maximum input voltage, and an appropriate resistor for `D1` at 5 V) before ordering components or assembling the board.

## Repository Structure

```text
universal-zigbee-sensor-kicad/
├── zigbee-universal-sensor-kicad.kicad_pro          # KiCad 9.0 project file
├── zigbee-universal-sensor-kicad.kicad_sch          # Top-level schematic (references wireless_module)
├── wireless_module.kicad_sch                        # Main circuit schematic sheet
├── zigbee-universal-sensor-kicad.kicad_pcb          # 2-layer PCB layout (33.50 x 51.00 mm)
├── zigbee-universal-sensor-kicad.round-tracks-config # Round-tracks plugin configuration
├── zigbee-universal-sensor-kicad.jpg                # 3D render preview of the board
├── fp-lib-table                                     # Project-local footprint library table
├── sym-lib-table                                    # Project-local symbol library table
├── libs/
│   ├── ESP32H2-Supermini.kicad_mod                  # Custom ESP32-H2-Supermini footprint
│   ├── ESP32H2-Supermini.kicad_sym                  # Custom ESP32-H2-Supermini symbol
│   └── esp32h2.kicad_sym                            # ESP32-H2 symbol library
├── 3d-models/
│   ├── ESP32 H2 Supermini.step                      # STEP model referenced by U1
│   └── ESP32-C3 SuperMini_TH--3DModel-STEP-56544.STEP # Reference SuperMini STEP model
├── SECURITY.md                                      # Vulnerability & safety reporting policy
└── LICENSE                                          # MIT License
```

## Hardware & Assembly Safety Notes

- **Check `JP1` Before Powering On:** By default, `JP1` bridges Pads 1–2 (`VCC` directly to `+5V`). **Never apply more than 5 V to `J8` while Pads 1–2 are bridged**, or you will permanently damage the ESP32-H2-Supermini and any attached 5 V peripherals. To use a 7 V–12 V supply through `U2` (`LM7805`), cut the trace between Pads 1–2 first and bridge Pads 2–3. Never bridge both sides at once.
- **Avoid Simultaneous Power Back-Feeding:** Do not power the board simultaneously via `J8` (external supply), the ESP32-H2-Supermini USB port, and the `B+`/`B-` battery pads without verifying your power isolation scheme.
- **Verify `C5` Polarity & Voltage Rating:** `C5` is a polarized electrolytic capacitor across `VCC` and `GND`. Verify polarity orientation and ensure its voltage rating exceeds your maximum input voltage (e.g., ≥16 V or ≥25 V for a 12 V supply).
- **LM7805 Thermal Dissipation:** `U2` is a linear regulator; at higher input voltages (e.g., 12 V) and higher sensor/RF current loads, monitor heat dissipation and add a TO-220 heatsink if needed.
- **3.3 V Logic Levels:** ESP32-H2 GPIOs operate at **3.3 V logic** and are not 5 V tolerant. Use level shifting if connecting 5 V sensors to `J1`–`J4`, `J6`, or `J7`.
- **Pre-Fabrication Verification:** Run KiCad **ERC** (Electrical Rules Check) and **DRC** (Design Rules Check) and inspect generated Gerbers in a Gerber viewer before sending files to a PCB fab.

## Getting Started

### Prerequisites

- **KiCad 9.0** or later (Windows, macOS, or Linux).
- ESP32-H2-Supermini pinout / datasheet and datasheets for your target sensors.
- **ESP-IDF** (or another ESP32-H2 compatible toolchain) for developing and flashing Zigbee firmware.

### Setup & Workflow

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Zektopic/universal-zigbee-sensor-kicad.git
   cd universal-zigbee-sensor-kicad
   ```
2. **Open the Project in KiCad:**
   - Launch KiCad 9.0.
   - Select **File → Open Project...** and open `zigbee-universal-sensor-kicad.kicad_pro`.
3. **Inspect & Customize:**
   - **Schematic Editor:** Open `zigbee-universal-sensor-kicad.kicad_sch` (and descend into the `wireless_module` hierarchical sheet) to review connections and assign final values for `C1`–`C5` and `R1`.
   - **PCB Editor:** Open `zigbee-universal-sensor-kicad.kicad_pcb` to inspect placement, routing, and the 3D view (`Alt+3`). Project-local libraries are configured via `fp-lib-table` and `sym-lib-table` using `${KIPRJMOD}`.
4. **Run Checks & Generate Fabrication Files:**
   - Run **ERC** in the Schematic Editor and **DRC** in the PCB Editor.
   - Generate Gerbers and drill files via **File → Fabrication Outputs → Gerbers (.gbr)...** and **Generate Drill Files...**.
5. **Fabricate, Assemble & Program:**
   - Order the 2-layer, 1.6 mm PCB from your preferred manufacturer.
   - Solder components carefully, confirm `JP1` matches your power supply, and verify rails with a multimeter before inserting/powering the ESP32-H2-Supermini.
   - Flash your Zigbee firmware using ESP-IDF and test connected sensors.

## Security

See [`SECURITY.md`](SECURITY.md) for supported versions and private reporting of security or hardware safety issues. Do not open public issues for vulnerabilities.

## Contributing

Issues and pull requests are welcome. Keep changes focused, run KiCad ERC/DRC after any schematic or layout edits, and avoid committing generated fabrication outputs, KiCad backup/lock files, or local machine paths.

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for details.
