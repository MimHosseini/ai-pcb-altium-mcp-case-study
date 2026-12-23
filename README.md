# Altium Designer + AI MCP: 24V / 5A Low-Side MOSFET Driver (Honest Case Study)

<p align="center">
  <img src="assets/thumbnail_dream_to_reality.jpg" alt="Altium Designer + Antigravity MCP AI PCB Design Case Study" width="820" />
</p>

> **Fabrication Warning:** Do **not** order PCBs from the unmodified `PCB1.PcbDoc` in this repository. Although the AI agent achieved **0 ERC** and **0 DRC** violations, a manual 3D and DFM audit uncovered a **180-degree flipped terminal block error** (wire openings facing inward behind `C1`) alongside several DFM and silkscreen issues. This repository preserves the **raw AI output** intentionally as a transparent engineering case study.

This project documents an end-to-end, 4-gate **Human-in-the-Loop** test in which an AI agent (**Google Antigravity** connected to **Altium Designer 26** via the **eda-agent MCP** bridge) built a complete power-electronics board starting from a vector PDF reference schematic and 5 Component Search Engine / SamacSys component archives:

- Self-contained project-local Altium libraries (`MOSFET_Driver.SchLib` / `MOSFET_Driver.PcbLib`)
- Full schematic capture (`Sheet1.SchDoc`)
- 2-layer `1.6 mm` PCB layout, stackup, rules, copper pours, and routing (`PCB1.PcbDoc`)
- Honest post-routing 3D, thermal, and DFM audit

Companion video content is published on the **@esfdrive** YouTube channel.

---

## Quick Result Summary

| Stage | Target | Result | Notes |
| :--- | :--- | :--- | :--- |
| **Library Build** | `10` symbols & footprints | **0 errors / 0 warnings** | `5` real STEP 3D models imported via KiCad archives + `3` IPC `1206` generic STEP parts + `TP_1.5MM` + `0`-pin `MH_M3` |
| **Gate 1 — Pre-Flight Audit** | Cross-check PDF vs. library | **Mismatch caught** | AI flagged `D2` (`LED_1206`) PDF pinout (`1=A, 2=K`) vs. IPC library pinout (`1=K, 2=A`) using pad geometry |
| **Gate 2 — Schematic (`Sheet1.SchDoc`)** | `18` instances, `6` nets, `26` pins | **0 ERC / 0 warnings** | `0` unconnected pins; `0` layout audit issues on `Sheet1.SchDoc` |
| **Gate 3 — ECO & Placement** | `60 × 45 mm` board, tight hot loop | **0 courtyard overlaps** | Left-to-right control → hot loop → power layout; **failed on `J1`/`J2` 180° orientation** |
| **Gate 4 — Routing & DRC (`PCB1.PcbDoc`)** | `1.6 mm`, `1 oz` Cu, 2-layer FR-4 | **100% routed / 0 DRC** | `47` tracks, `17` vias, `3` copper polygons (`pass_unapproved_rules`); **manual DFM & 3D fixes still required** |

*Session telemetry captured during the test run:* **~3h 24m total runtime** and **887 MCP requests**.

---

## Visual Walkthrough

### Reference Schematic vs. AI-Generated `Sheet1.SchDoc`

| Vector Reference Input (`LowSideMOSFETDriverSchematic.pdf`) | AI Output in Altium (`Sheet1.SchDoc` — 0 ERC) |
| :---: | :---: |
| ![Reference Schematic](assets/reference_schematic_preview.png) | ![AI Generated Schematic](assets/sheet1_schematic_ai.png) |

### PCB Layout & Copper Layers (`PCB1.PcbDoc`)

| Gate 3 Placement (with Live EDA Agent MCP Panel) | 2D Top Layer (`POLY_DRAIN_OUT_TOP` & Routing) | 2D Bottom Layer (Unbroken `GND` Plane) |
| :---: | :---: | :---: |
| ![Gate 3 Placement](assets/pcb_placement_altium_ide.jpg) | ![2D Top Layer](assets/pcb_2d_top.png) | ![2D Bottom Layer](assets/pcb_2d_bottom.png) |

### 3D Inspection: Why `0 DRC Errors` Wasn't Enough

| 3D Top View (Looks Clean Head-On) | 3D Bottom View (Untented Vias Visible) | Angled 3D View: 180° Flipped Terminals! |
| :---: | :---: | :---: |
| ![3D Top View](assets/pcb_3d_top.png) | ![3D Bottom View](assets/pcb_3d_bottom.png) | ![3D Flipped Terminal Flaw](assets/pcb_3d_terminal_flaw_angle.png) |

<p align="center">
  <img src="assets/pcb_3d_terminal_flaw_side.png" alt="Side 3D view showing closed backs of terminal blocks facing outward" width="520" />
  <br />
  <sub><em>Side view confirming the closed terminal housings face outward while wire entries point inward behind bulk capacitor <code>C1</code>.</em></sub>
</p>

---

## Hardware & Environment Specification

- **EDA Tool:** Altium Designer `26.7.1.11`
- **AI Agent:** Google Antigravity (`v2.4.1`)
- **MCP Bridge:** `eda-agent` (`Altium_API.PrjScr` → `Dispatcher.pas` → `StartMCPServer`)
  - *Tip:* If `MCP Servers` does not appear inside Antigravity under `Plugins → Installed`, switch **Settings → General → Interface Layout** from `Knowledge Work` to `Software Engineering`.
- **Circuit Spec (`SCH-MOSFET-01`, Rev `1.0`):**
  - Topology: Single-channel Low-Side N-Channel MOSFET driver for inductive DC loads (motor / solenoid)
  - Supply: `12 V – 24 V DC`, `5 A` continuous
  - Control Input: `3.3 V / 5 V` MCU PWM
  - Board Outline: `60.00 mm × 45.00 mm` with `2.00 mm` rounded corners, origin at `(0, 0)`
  - Stackup: 2-layer FR-4, nominal `1.6 mm` (`Top Layer` `1 oz` / `1.4 mil`, `Dielectric 1` `1.530 mm` FR-4 `Dk = 4.8`, `Bottom Layer` `1 oz` / `1.4 mil`; `1.601 mm` copper-to-copper)

---

## Repository Contents

```text
.
├── PCB_Project_MCP_TEST.PrjPcb          # Altium Designer project file
├── Sheet1.SchDoc                        # AI-generated schematic (0 ERC violations)
├── PCB1.PcbDoc                          # AI-generated PCB (0 DRC violations — unmodified raw output)
├── MOSFET_Driver.SchLib                 # Project-local schematic library (10 symbols)
├── MOSFET_Driver.PcbLib                 # Project-local PCB footprint library (10 footprints + 3D bodies)
├── LowSideMOSFETDriverSchematic.pdf     # Vector A4 reference schematic (source input for Gate 1)
├── altium_mcp_setup_guide.pdf           # 1-page quick setup guide (Altium Designer + Antigravity MCP)
├── assets/                              # 2D/3D renders, schematic views & thumbnails
├── .gitignore                           # Altium Designer & local scratch exclusions
└── README.md                            # Project documentation, metrics, and teardown
```

*(Note: Third-party SamacSys/CSE component archives under `cse_zips/` are excluded via `.gitignore` to respect provider redistribution terms. Download the 5 part archives listed below from Component Search Engine / Mouser if you wish to recreate the library import step.)*

---

## Component Library (`MOSFET_Driver.SchLib` & `MOSFET_Driver.PcbLib`)

The 5 downloaded SamacSys archives contained `.epw` loader files under `Altium/` rather than native `.SchLib`/`.PcbLib` files, so the agent extracted the bundled KiCad symbols/footprints and `.stp` 3D models and imported them cleanly via `lib_kicad_import`. Passives (`1206`) and mechanical helpers were generated directly inside the project library.

| Component | Linked Footprint | Pinout (`Number: Name`) | 3D Model | Used For |
| :--- | :--- | :--- | :--- | :--- |
| `1729128` | `1729128` | `1: 1`, `2: 2` | STEP (`1729128.stp`) | `J1` (Power In), `J2` (Load Out) |
| `61300211121` | `HDRV2W110P0X254_1X2_508X254X854P` | `1: 1`, `2: 2` | STEP (`61300211121.stp`) | `J3` (PWM Control Header) |
| `B560C-13-F` | `DIOM7959X250N` | `1: K`, `2: A` | STEP (`B560C-13-F.stp`) | `D1` (60 V, 5 A Schottky Flyback) |
| `EEU-FR1H221` | `CAPPRD500W65D1000H1750` | `1: +`, `2: -` | STEP (`EEU-FR1H221.stp`) | `C1` (220 µF / 50 V Bulk Cap) |
| `STD16NF06LT4` | `STD16NF06LT4` | `1: G`, `2: D`, `3: S` | STEP (`STD16NF06LT4.stp`) | `Q1` (60 V N-Ch MOSFET, DPAK) |
| `RES_1206` | `RES_1206` | `1: 1`, `2: 2` | Generic STEP (`0.65 mm`) | `R1` (`22R`), `R2` (`10k`), `R3` (`4.7k, 0.25W`) |
| `CAP_1206` | `CAP_1206` | `1: 1`, `2: 2` | Generic STEP (`1.80 mm`) | `C2` (`100 nF / 50 V` X7R) |
| `LED_1206` | `LED_1206` | `1: K`, `2: A` | Generic STEP (`1.10 mm`) | `D2` (`Green LED`) |
| `TP_1.5MM` | `TP_1.5MM` | `1: 1` | None (1.5 mm SMD pad) | `TP1`, `TP2`, `TP3` |
| `MH_M3` | `MH_M3` | `0` pins (`Standard (No BOM)`) | None (3.2 mm NPTH) | `H1`–`H4` (Corner M3 Holes) |

---

## Verified Netlist & Key Design Checks

All `26` electrical pins across `14` electrical components (plus `4` zero-pin `MH_M3` mounting holes = `18` instances) map cleanly to `6` nets:

- **`+V_BUS` (6):** `C1.1 (+)`, `C2.1 (1)`, `D1.1 (K)`, `J1.1 (1)`, `J2.1 (1)`, `R3.1 (1)`
- **`GND` (6):** `C1.2 (-)`, `C2.2 (2)`, `J1.2 (2)`, `J3.2 (2)`, `Q1.3 (S)`, `R2.2 (2)`
- **`PWM_IN` (4):** `J3.1 (1)`, `R1.1 (1)`, `R2.1 (1)`, `TP1.1 (1)`
- **`GATE` (3):** `Q1.1 (G)`, `R1.2 (2)`, `TP2.1 (1)`
- **`DRAIN_OUT` (5):** `D1.2 (A)`, `D2.1 (K)`, `J2.2 (2)`, `Q1.2 (D)`, `TP3.1 (1)`
- **`LED_A` (2):** `D2.2 (A)`, `R3.2 (2)`

Key electrical sanity checks verified during Gate 1:
- **LED Pinout Trap Caught:** The reference PDF labeled `D2` as `1 (A)` / `2 (K)`, whereas IPC-7351B `LED_1206` uses `1 (K)` / `2 (A)`. The agent verified physical pad coordinates and silkscreen markers, then wired by electrical function (`D2.2` → `LED_A`, `D2.1` → `DRAIN_OUT`).
- **Pull-Down Placement:** `R2` (`10 kΩ`) sits on `PWM_IN` **before** `R1` (`22 Ω`), avoiding gate-drive voltage division.
- **LED Resistor Margin (`R3`):** At `24 V` (`V_F ≈ 2 V`), `I ≈ 4.68 mA` and `P ≈ 103 mW` — roughly `41.2%` of the `0.25 W` (`1206`) rating.

---

## PCB Layout Rules, Copper Pours & Routing Metrics

- **Net Classes & Rules:**
  - `POWER_NETS` (`+V_BUS`, `DRAIN_OUT`, `GND`): `1.50–3.00 mm` (`2.00 mm` preferred), `0.30 mm` clearance (`0.35 mm` for `DRAIN_OUT` to `GND`)
  - `SIGNAL_NETS` (`PWM_IN`, `GATE`, `LED_A`): `0.25–0.50 mm` (`0.35 mm` preferred), `0.203 mm` (`8 mil`) clearance
  - `HoleSize`: `1–160 mil` (`4.064 mm` max, accommodating `3.2 mm` M3 NPTH holes)
  - `SilkToSolderMaskClearance`: `5 mil` (`0.127 mm`)
  - `RoutingVias`: `0.30 mm` drill / `0.60 mm` diameter
- **Trace & Via Summary:** `47` free tracks (`6,765 mil` total), `17` vias (`6` `DRAIN_OUT` thermal vias + `11` `GND` stitching vias).
  - Net lengths (`mil`): `+V_BUS: 2320.7` | `DRAIN_OUT: 1756.4` | `GND: 1756.1` | `PWM_IN: 541.7` | `GATE: 340.7` | `LED_A: 150.4`
- **Copper Pours:**
  - `POLY_DRAIN_OUT_TOP` (`TopLayer`): `194.42 mm²`
  - `POLY_DRAIN_OUT_BOT` (`BottomLayer`): `35.00 mm²` (`7.0 × 5.0 mm` thermal island)
  - `POLY_GND_BOT` (`BottomLayer`): `2365.02 mm²` (unbroken plane across the board)

---

## Honest Post-Routing Audit: What Worked vs. What Broke

### What the AI Agent Nailed
- **Self-contained library creation:** Built 10 error-free symbols/footprints with aligned STEP models by falling back cleanly from `.epw` to KiCad + `.stp` files.
- **Autonomous pinout verification:** Caught the `D2` (`LED_1206`) PDF-vs-IPC mismatch before placing a single wire.
- **Clean schematic & power topology:** Generated a readable 3-zone `Sheet1.SchDoc` (`0 ERC`), kept the `Q1`–`D1`–`C2` hot loop tight, routed `GATE` short and away from `DRAIN_OUT`, and maintained an unbroken `BottomLayer` `GND` plane.
- **Accurate vertical seating:** Confirmed in 3D that `C1` sits vertically on the board and that `Q1`, `D1`, and `J3` leads align cleanly on their pads.
- **Transparent reporting:** Flagged advisory `pad_entry_audit` warnings (`8` `wider_than_pad`, `2` `unbalanced`, `1` `off_center`, `4` `off_axis`) and unapproved rule state (`pass_unapproved_rules`) instead of hiding them.

### Critical & DFM Issues Found During Human Review
1. **Critical — 180° Flipped Terminal Blocks (`J1`, `J2`):** Despite writing a Python script to inspect `1729128.stp` and reporting that wire openings faced `+X`, both screw terminals are rotated `180°` backward. Wire entries face inward; `C1` (`10 mm` radial cap) physically blocks wire insertion into `J1`, and `J2` forces load cables across `D2`/`R3`.
2. **DFM — Tombstoning & Thermal Imbalance (`R3`, `D2`, `R2`):** Low-current power-net pads received `1.50 mm` traces opposite `0.35 mm` traces due to strict `POWER_NETS` minimum width without per-pad neck-down exceptions, increasing reflow tombstoning and uneven hand-soldering risk.
3. **Routing — Redundant U-Shaped Loop (`J3` / `R2`):** Instead of dropping `R2.2` directly through a short `0.35 mm` trace and via to the bottom `GND` plane, a wide `1.50 mm` U-loop with 3 vias was routed on `TopLayer`.
4. **DFM — Untented Vias (`17` vias):** All `6` thermal vias and `11` `GND` stitching vias have exposed solder-mask annular rings (`0 mil` expansion) rather than tented coverage.
5. **Mechanical & Thermal Margin:** Corner M3 mounting holes (`H2`, `H4`) sit tight against the terminal housings (washer/spacer clearance check advised), and the `35 mm²` bottom `DRAIN_OUT` island is modest for `5 A` continuous dissipation (especially with `3.3 V` gate drive).
6. **Silkscreen & 3D Display:** `GND` silkscreen near `J1` overlaps a via; `Q1` designator hovers ambiguously above `TP2`; `J1`/`J2` designators are partly occluded by terminal housings; and `R1`, `R2`, `R3`, `C2` render as red wireframes after `lib_bodies_to_generic` conversion (cosmetic/MCAD only — unaffected in Gerbers).

### Required Fixes Before Fabrication
- Rotate `J1` and `J2` by `180°` so wire entries face the right board edge (`+X`), and re-route/verify pad clearance.
- Add `0.35–0.50 mm` neck-downs into `R2.2`, `R3.1`, and `D2.1` (and remove the unnecessary U-loop under `J3`/`R2`).
- Tent the stitching/thermal vias (negative `SolderMaskExpansion` on `IsVia`), expand the bottom `DRAIN_OUT` thermal copper if space permits, and reposition colliding silkscreen labels.
- Inspect and approve the updated design rules in Altium before running OutJob / Gerbers.

---

## Quick Setup Overview

See `altium_mcp_setup_guide.pdf` in this repository for the exact step-by-step installation guide:
1. Install `eda-agent` in an elevated PowerShell session.
2. Configure `mcp_config.json` for Google Antigravity (`Software Engineering` interface layout).
3. Open `Altium_API.PrjScr` inside Altium Designer 26 and run `Dispatcher.pas → StartMCPServer`.
4. Verify the live **EDA Agent MCP** panel status before executing gated prompts.

---

## License & Disclaimer

Provided for educational and benchmarking purposes — review and fix all listed mechanical/DFM items before manufacturing. Third-party manufacturer footprints and STEP models downloaded separately from Component Search Engine / SamacSys remain subject to their respective provider licenses.

---

## Contact & Links

- **GitHub:** https://github.com/MimHosseini
- **Website:** https://esfdrive.ir/
- **YouTube:** `@esfdrive`
- **Business & Technical Inquiries:** `esfdrive.ir@gmail.com`
