# SensorFusionDock

A compact 2-layer KiCad 10 PCB dock designed to power and connect an **MPU6050** IMU module and an **ADS1115** ADC module on a shared 4-pin bus with onboard 3.3 V regulation and SMD pull-up resistors.

![SensorFusionDock 3D Board Preview](SensorFusionDock.png)

---

## Circuit Overview

The schematic (`SensorFusionDock.kicad_sch`) consists of a single root sheet containing 8 physical components organized into four functional sections:

1. **Power Input (`J3` — `PWR_IN`)**: A 2-pin 2.54 mm vertical header supplying unregulated input power (`Net-(J3-Pin_1)`) and `GND` to the regulator stage.
2. **3.3 V Voltage Regulation (`U1` — `AMS1117-3.3`)**: An `AMS1117-3.3` linear LDO regulator (`SOT-223-3_TabPin2`) converting the `J3` input (`VI`, Pin 3) to a regulated 3.3 V rail (`VO`, Pin 2 / Tab, net `Net-(J1-Pin_1)`).
3. **Output Decoupling (`C1`, `C2`)**: Two `0805` SMD capacitors connected in parallel across the regulated 3.3 V rail (`Net-(J1-Pin_1)`) and `GND`.
4. **Parallel Sensor Bus & Pull-ups (`J1` — `MPU6050`, `J2` — `ADS1115`, `R1`, `R2`)**: Two 4-pin 2.54 mm vertical headers wired pin-for-pin in parallel, sharing 3.3 V power, `GND`, and two signal lines (`Net-(J1-Pin_3)` and `Net-(J1-Pin_4)`) each pulled up to the 3.3 V rail via `0805` resistors `R1` and `R2`.

---

## Pinout & Net Connectivity

| Component | Pin | Net Name | Function / Connection |
| :--- | :---: | :--- | :--- |
| **J3 (`PWR_IN`)** | 1 | `Net-(J3-Pin_1)` | Unregulated power input to `U1` Pin 3 (`VI`) |
| **J3 (`PWR_IN`)** | 2 | `GND` | Ground reference |
| **U1 (`AMS1117-3.3`)** | 1 | `GND` | Regulator ground |
| **U1 (`AMS1117-3.3`)** | 2 / Tab | `Net-(J1-Pin_1)` | Regulated 3.3 V output rail |
| **U1 (`AMS1117-3.3`)** | 3 | `Net-(J3-Pin_1)` | Unregulated input from `J3` Pin 1 |
| **J1 (`MPU6050`)** | 1 | `Net-(J1-Pin_1)` | 3.3 V power from `U1` |
| **J1 (`MPU6050`)** | 2 | `GND` | Ground |
| **J1 (`MPU6050`)** | 3 | `Net-(J1-Pin_3)` | Shared bus line 1 (pulled up to 3.3 V via `R1`; connected to `J2` Pin 3) |
| **J1 (`MPU6050`)** | 4 | `Net-(J1-Pin_4)` | Shared bus line 2 (pulled up to 3.3 V via `R2`; connected to `J2` Pin 4) |
| **J2 (`ADS1115`)** | 1 | `Net-(J1-Pin_1)` | 3.3 V power from `U1` |
| **J2 (`ADS1115`)** | 2 | `GND` | Ground |
| **J2 (`ADS1115`)** | 3 | `Net-(J1-Pin_3)` | Shared bus line 1 (connected to `J1` Pin 3 and `R1`) |
| **J2 (`ADS1115`)** | 4 | `Net-(J1-Pin_4)` | Shared bus line 2 (connected to `J1` Pin 4 and `R2`) |
| **C1** | 1 / 2 | `Net-(J1-Pin_1)` / `GND` | 3.3 V output decoupling |
| **C2** | 1 / 2 | `Net-(J1-Pin_1)` / `GND` | 3.3 V output decoupling |
| **R1** | 1 / 2 | `Net-(J1-Pin_1)` / `Net-(J1-Pin_3)` | Pull-up resistor on shared bus line 1 |
| **R2** | 1 / 2 | `Net-(J1-Pin_1)` / `Net-(J1-Pin_4)` | Pull-up resistor on shared bus line 2 |

---

## Bill of Materials (BOM)

| Reference | Schematic Value | Footprint | Qty | Notes |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | `AMS1117-3.3` | `Package_TO_SOT_SMD:SOT-223-3_TabPin2` | 1 | 3.3 V LDO voltage regulator |
| `J1` | `MPU6050` | `Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical` | 1 | 4-pin 2.54 mm vertical header |
| `J2` | `ADS1115` | `Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical` | 1 | 4-pin 2.54 mm vertical header |
| `J3` | `PWR_IN` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | 1 | 2-pin 2.54 mm vertical power header |
| `C1`, `C2` | `C` *(placeholder)* | `Capacitor_SMD:C_0805_2012Metric` | 2 | 0805 SMD decoupling capacitors on 3.3 V rail |
| `R1`, `R2` | `R` *(placeholder)* | `Resistor_SMD:R_0805_2012Metric` | 2 | 0805 SMD pull-up resistors on bus pins 3 & 4 |

> [!NOTE]
> In the current schematic, `C1`, `C2`, `R1`, and `R2` use generic placeholder values (`C` and `R`) rather than specific component values (such as µF ratings for the AMS1117 output capacitors and kΩ values for I²C pull-ups), and there is no dedicated input bulk capacitor footprint on `Net-(J3-Pin_1)`. Populate specific values in the BOM prior to assembly.

---

## PCB Specifications & Layout Details

* **EDA Tool:** KiCad `10.0.5`
* **Dimensions:** `40.55 mm × 40.05 mm` (defined on `Edge.Cuts`; note the left edge line runs from `(118.5, 56.5)` to `(118.0, 96.5)` while the right edge is at `158.5`)
* **Layer Stackup:** 2-layer FR4 (`1.60 mm` total board thickness)
  * `F.Cu` / `B.Cu`: `0.035 mm` (1 oz) copper
  * Dielectric core: `1.51 mm` FR4 ($\varepsilon_r = 4.5$, $\tan\delta = 0.02$)
  * Top & bottom solder mask (`F.Mask` / `B.Mask`): `0.01 mm`
* **Routing & Ground Plane:**
  * `36` routed copper segments (`0.2 mm` trace width), all on `F.Cu`
  * `0` vias (all `GND` connections tie to the bottom plane via through-hole pins or top-side traces)
  * Filled `GND` copper zone on `B.Cu` (`124.5, 61.5` to `155.0, 89.5/90.0`) with `0.5 mm` clearance, `0.25 mm` minimum width, and `0.5 mm` thermal relief spokes
* **Design Rules (`SensorFusionDock.kicad_pro`):**
  * Minimum track width: `0.2 mm`
  * Minimum clearance: `0.2 mm`
  * Minimum copper-to-edge clearance: `0.5 mm`
  * Default via size: `0.6 mm` diameter / `0.3 mm` drill

---

## Repository Contents

### KiCad Source Files
* `SensorFusionDock.kicad_pro` — KiCad project configuration, net classes, ERC/DRC severities, and BOM export settings
* `SensorFusionDock.kicad_sch` — Schematic file (self-contained with embedded `lib_symbols`)
* `SensorFusionDock.kicad_pcb` — PCB layout (self-contained with embedded footprints and `${KICAD10_3DMODEL_DIR}` 3D model references)
* `SensorFusionDock.png` — 3D render preview of the PCB

### Fabrication Outputs (Gerbers & Drill Files)
* `SensorFusionDock-F_Cu.gbr` — Top copper layer (`F.Cu`)
* `SensorFusionDock-B_Cu.gbr` — Bottom copper layer (`B.Cu`)
* `SensorFusionDock-F_Mask.gbr` — Top solder mask (`F.Mask`, negative)
* `SensorFusionDock-B_Mask.gbr` — Bottom solder mask (`B.Mask`, negative)
* `SensorFusionDock-F_Silkscreen.gbr` — Top silkscreen (`F.Silkscreen`)
* `SensorFusionDock-B_Silkscreen.gbr` — Bottom silkscreen (`B.Silkscreen`)
* `SensorFusionDock-Edge_Cuts.gbr` — Board outline (`Edge.Cuts`)
* `SensorFusionDock-job.gbrjob` — Gerber job specification and stackup metadata
* `SensorFusionDock-PTH.drl` — Plated through-hole Excellon drill file (metric, decimal)
* `SensorFusionDock-NPTH.drl` — Non-plated through-hole Excellon drill file (metric, decimal)

---

## Design Verification

Checked with `kicad-cli` (KiCad 10.0.5) against the current schematic and PCB:

* **Schematic ERC (`kicad-cli sch erc`)**: **0 errors** *(only `lib_symbol_issues` / `footprint_link_issues` warnings when run without user global symbol/footprint tables mounted; all symbols and footprints are embedded directly in the project files)*
* **PCB DRC (`kicad-cli pcb drc`)**: **0 errors**, **0 footprint errors**, **0 unconnected pads**

---

## Usage

### Opening in KiCad
Open `SensorFusionDock.kicad_pro` in **KiCad 10.0** (or newer). Because symbol and footprint definitions are embedded in the schematic and board files, the project opens cleanly without custom project library tables.

### Ordering PCBs
Compress all `*.gbr`, `*.gbrjob`, and `*.drl` files into a single `.zip` archive and upload to your PCB manufacturer (2-layer, `1.6 mm` FR4, standard `0.2 mm` / `8 mil` trace/space rules).

### Re-exporting Fabrication Files via CLI
```powershell
kicad-cli pcb export gerbers --board-plot-params --output . SensorFusionDock.kicad_pcb
kicad-cli pcb export drill --excellon-separate-th --output ./ SensorFusionDock.kicad_pcb
```

---

## License

Copyright (c) 2026 sai-2206

This hardware design and accompanying fabrication files are licensed under the **CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)**. See [LICENSE](LICENSE) for the full license text.
