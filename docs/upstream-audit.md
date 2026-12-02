# Upstream Source Audit — Web3 Pi UPS Ecosystem

> **Audit Scope**: Read-only audit of upstream Web3 Pi UPS repositories (`upstream/*`, unmodified) and official documentation (`https://docs.web3pi.io/ups/`).
> **Purpose**: Establish ground-truth hardware revisions, confirmed silicon, CAD source availability, firmware/host-service toolchains, WUPS wire protocol format, and an exact boundary between **Already Implemented Upstream** vs **Missing / Needs Enhancement**.

---

## 1. Upstream Repositories, Commits, Branches, Tags & Licenses

All three upstream repositories were cloned untouched into `upstream/` (gitignored):

| Repository | URL | Default Branch | Audited `HEAD` SHA | Tags | License(s) |
|---|---|---|---|---|---|
| **Web3-Pi-UPS** | https://github.com/Web3-Pi/Web3-Pi-UPS | `main` | `0e5098c06d4980a8dcd3d4f593402e1f3398256b` | *(none)* | Dual: `GPL-3.0` (`LICENSE-SOFTWARE`) + `CERN-OHL-S v2` (`LICENSE-HARDWARE`) |
| **Web3-Pi-UPS-Service** | https://github.com/Web3-Pi/Web3-Pi-UPS-Service | `main` | `52d6950d014b2f9008092fa6051ccbe5a6641504` | `v0.0.1`..`v0.0.15`, `v2.0.0`, `v2.0.1`, `v2.1.0`, `v2.2.0`, `v2.2.1` | `GPL-3.0-only` (`LICENSE`, `Cargo.toml`) |
| **Web3-Pi-UPS-Workbench** | https://github.com/Web3-Pi/Web3-Pi-UPS-Workbench | `main` | `1eab33f39d3421e4020dd61de86047b327c95945` | *(none)* | `GPL-3.0` (`LICENSE`); vendored `esptool-js` retains its own license |

### Remote Branches Observed (Read-Only Reference)
- **Web3-Pi-UPS**: `main`, `PD_DataRole`, `chore/integrate-firmware-0.8.14`, `ci/firmware-builds`, `exp`, `feat/arkiv-aes-gcm`, `feat/secure-comms`, `fix/ch32x-light-load-whine`, `fix/uplink-outage-clock-20`, `release/esp32-0.8.16`, `release/esp32-0.8.17`, `research`, `security/ca-trust-20261026`, `snapshoot_18052026`, `snapshoot_21062026`.
  - Latest `main` commit: `0e5098c` (*Merge pull request #24 from Web3-Pi/fix/ch32x-light-load-whine*, updating `ch32x:1.1.2` to force TPS55289 FPWM and clear MP2762A `DIG_SKIP_EN`).
- **Web3-Pi-UPS-Service**: `main`, `exp`, `feat/ups-live`, `snapshoot_18052026`.
  - Latest `main` commit: `52d6950` (*docs: update host service setup and command behavior*, crate `w3p-ups` v2.2.1).
- **Web3-Pi-UPS-Workbench**: `main`.
  - Latest `main` commit: `1eab33f` (*build: serve site with nginx mainline 1.31.9*).

### Official Documentation (`https://docs.web3pi.io/ups/`)
Reachable via HTTPS; key pages fetched and cross-checked: `/ups/`, `/ups/hardware/`, `/ups/hardware/battery/`, `/ups/power/`, `/ups/host-integration/`, `/ups/reference/protocol/`, `/ups/reference/specifications/`, and `/ups/firmware-update/`.
Key published specs from `docs.web3pi.io/ups/reference/specifications/`:
- Output: USB-C OUT carrying power + USB 2.0 CDC data (`5V/5A`, `9V/3A`, `12V/2.25A`, `15V/1.8A`, 27 W peak, Pi 5 27 W VDM identity; *"Never feed power into the OUT port"*).
- Input: USB-C PD IN 9–20 V (15 V preferred, 26 W min, ≥45 W recommended) + DC barrel jack 12–20 V (5.5/2.5 mm) + Sony NP-F 2S Li-Ion (7.2 V nominal, gentle-full target ≈ 8.1 V).
- Note: `Web3-Pi-UPS/service/` is an empty historical placeholder (`.gitkeep`); the real host service is the separate Rust repository `Web3-Pi-UPS-Service`.

---

## 2. Hardware CAD Source Format & Mechanical Audit

### Definitive Verdict on Editable CAD Files
**NO editable ECAD project, schematic, or PCB layout source files exist anywhere in `Web3-Pi-UPS` (neither loose nor inside ZIP archives).** Zero `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.PrjPcb`, `.SchDoc`, `.PcbDoc`, `.epro`, `.brd`, or `.dsn` files exist.

Only manufacturing/review exports are published:

#### A. Main Board (`upstream/Web3-Pi-UPS/hardware/electronics/main-board/`)
- **Original EDA Tool**: **Altium Designer 23.10.1 (27)** (per Gerber header `TF.GenerationSoftware` and DRC header `E:\Robert Mordzon\UPiS\UPiS_mainboard_V2\UPiS_V2.PcbDoc`).
- **Hardware Version in Published Files**: **`UPiS Motherboard VER2 REV1`**, Project State: **`Released (2026-02-06)`**, Schematic PDF printed `2026-03-09` (Designer: M. Folejewski / Mirkotronics, Kraków, Poland).
- **Published Artifacts**:
  - `Web3-Pi-UPS-Schematic.pdf` — 12 pages (searchable text extracted via `pdftotext` + rendered via `pdftoppm`): Cover (p.1), PD Source (p.2), PD Sink (p.3), PCM (p.4), Charger (p.5), PD Buck Boost Out (p.6), SYS I2C & UART (p.7), RP2040 (p.8), UI (p.9), ULP (p.10), PCB Marking (p.11), NGFF (p.12).
  - `Web3-Pi-UPS-STEP-Main-PCB.step` — 3D STEP model.
  - `production/BOM/Web3-Pi_UPiS_V2_BOM.xlsx` — 67 component line items (LCSC part numbers).
  - `production/PnP/Pick Place for UPiS_V2(STD).csv` — 216 SMD component placements (units: mm, variant `STD`).
  - `production/CAM/` & `UPiS_V2_CAM_20260206.ZIP` — **4-layer PCB** Gerbers (`.GTL` L1 Top, `.G1` L2, `.G2` L3, `.GBL` L4 Bot, `.GTS`/`.GBS`, `.GTP`/`.GBP`, `.GTO`/`.GBO`, `.GM1` outline) + Excellon drill/slot files.
  - `production/DRC/Design Rule Check - UPiS_V2.{drc,html}` — 0 DRC violations (min clearance 0.15 mm, min width 0.1 mm, via hole 0.2–0.4 mm).
- **Board Outline & Key Mechanical Coordinates (from `UPiS_V2.GM1`, `Pick Place`, and `UPiS_V2-SlotHoles-Plated.TXT`)**:
  - Dimensions: **46.80 mm (X: 0.00–46.80) × 90.30 mm (Y: 0.00–90.30)** with 3.0 mm corner radii and a right-edge cutout near the M.2 slot.
  - Mounting holes: 4× `H430_C580_NPTH` (`MH100`–`MH103`).
  - Connectors: `J200` USB-C IN at `(17.00, 86.06 mm)`, `J202` DC Barrel Jack at `(31.00, 82.73 mm)`, `J750` USB-C OUT at `(23.40, 4.24 mm)`, `J100` M.2 B-Key H6.7 at `(11.55, 64.95 mm)`, `J400L`/`J400R` UI panel headers on BottomLayer at `(3.42, 11.75 mm)` and `(43.42, 11.75 mm)` (40.00 mm pitch).
  - Sony NP-F Battery Contacts: 2× plated 1.8 mm × 3.6 mm horizontal blade slots at `Y = 19.79 mm` (`X = 2.63..6.23 mm` and `X = 40.63..44.23 mm`).

#### B. UI Panel (`upstream/Web3-Pi-UPS/hardware/electronics/ui-panel/`)
- **Original EDA Tool**: **KiCad** (Author: Robert Mordzon, PDF printed `2026-03-10` via macOS Quartz PDFContext; vector-outlined strokes with 0 extractable `pdftotext` characters — audited visually via `pdftoppm`).
- **Published Artifacts**: `Web3-Pi-UPS-UI-Panel-Schematic.pdf` (1 page), `Web3Pi_UPS_1_v8.step`, 2-layer Gerbers + NPTH/PTH drill maps, `BOM-Web3Pi_UPS_1.csv` (14 line items), `CPL-Web3Pi_UPS_1.csv` (28 placements).
- **Board Outline (from `Web3Pi_UPS_1-EdgeCuts.gbr`)**: **46.80 mm × 15.05 mm** (2-layer PCB). Top side carries OLED `DS1` and buttons `SW1`/`SW2`; bottom side carries `U1` (`RT9193-3.3`), passives, and headers `J2L1`/`J3R1` (40.00 mm pitch matching `J400L`/`J400R`).

#### C. Enclosure (`upstream/Web3-Pi-UPS/hardware/enclosure/`)
- Full STEP assembly (`Web3_Pi_UPS_3DPrinted.step`) + 7 STL parts (`Buttons.stl`, `Enclosure Bottom.stl`, `Enclosure Main.stl`, `Lock.stl`, `OLED Dimmed Window.stl`, `Press Lock Button.stl`, `Side Cover.stl`).

**Implication for Enhanced Hardware**: Because no editable CAD files exist upstream, the enhanced Rev 2.0 KiCad 9 design must be a **clean-room KiCad 9 hierarchical schematic and 4-layer PCB reconstruction + enhancement** matching upstream mechanical envelope/connector coordinates where compatible.

---

## 3. Confirmed Silicon Verification & Critical Discrepancies

### CRITICAL DISCOVERY: Published Hardware (VER2 REV1) vs. Current Firmware (`ch32x:1.1.2` for Unpublished HW rev.3)

There is a major revision divergence inside `Web3-Pi-UPS` `main`:
1. **Published Schematics/BOM/Gerbers (`hardware/electronics/main-board/`)** are **HW VER2 REV1** (`2026-02-06`):
   - **NO `HUSB238` IC exists on VER2 REV1.** Instead, `CH32X035` (`U750`) shares its single USB-PD PHY (`PC14`/`PC15`) between `J750` (OUT) and `J200` (IN) via two `74LVC1G3157DW-7` SPDT analog muxes (`U230`, `U231`, controlled by `PB3 = PDC_CC_SEL`) and `Q230`/`Q231` (`DTC143ZE`, `PB11 = PDC_CC_DET`).
   - `R433` (coupling the `R430=100kΩ / R431=47kΩ` VBAT divider to `CH32X035 PA5`) is marked **DNP** in VER2 REV1.
2. **Latest Firmware (`firmware-ch32x` `ch32x:1.1.2`), `README.md`, and `docs/ch32x-battery-mode-telemetry-fix.md`** target an **unpublished HW rev.3** board:
   - Removes `U230`/`U231` CC muxes and dual-role switching (`PB3`/`PB11` become NC test points).
   - Adds a dedicated **Hynetek `HUSB238`** (`U150`, I2C `0x08` on `SYS_I2C`, powered from USB-C VBUS IN only) to own USB-C PD input negotiation; `CH32X035` becomes output PD Source-only + passive/active I2C controller of `HUSB238`.
   - Populates **`R433 = 100 Ω`** so `CH32X035 PA5` reads `PPVAR_VBAT+` directly even when `MP2762A` is unpowered on battery.

### Complete IC & Component Audit Table

| Expected / Audited Block | Status in Published VER2 REV1 Hardware | Status in Rev.3 Firmware (`ch32x:1.1.2` / `rp2040:1.2.4`) | Exact Part / Package / I2C Addr | Verified Discrepancies & Engineering Notes |
|---|---|---|---|---|
| **CH32X035** | **CONFIRMED** (`U750`) | **CONFIRMED** (Power + PD Source MCU) | `CH32X035F8U6` (QFN-20-EP, WCH, 62 KB Flash / 20 KB RAM) | `PA0`=`VBUS_OUT_ADC`, `PA1`=`DC_INP_ADC_SRC`, `PA2/PA3`=`USART2` (921600 to RP2040), `PA4`=`CHG_nINT` (unused in FW), `PA5`=`PD_SRC_VBAT` (`R433` DNP in V2, 100 Ω in rev.3), `PA6`=`DC_INP_EN_SRC`, `PA7`=`VBUS_OUT_EN`, `PB0`=`PDS_EN`, `PC14/15`=`CC1/CC2`, `PC18/19`=bit-bang I2C (`SCL`/`SDA`). |
| **HUSB238** | **ABSENT** (uses `U230`/`U231` CC mux) | **CONFIRMED** (`U150`, I2C `0x08`) | Hynetek `HUSB238` (fixed 7-bit I2C `0x08`, no INT pin) | Fixed PDO sink only (5/9/12/15/18/20 V, max 5 A). **Does NOT support USB-PD 3.1 EPR (28–48 V) or PPS.** Powered from USB-C VBUS only. |
| **MP2762A** | **CONFIRMED** (`U300`) | **CONFIRMED** (I2C `0x5C`) | `MP2762AGV-0000-Z` (QFN-30 4×5, MPS) | 2S Li-Ion 6 A buck-boost charger w/ NVDC power path (`L300`/`L301` = 2× 1.5 µH, `R301 = 0.01 Ω` input shunt, `D300 = SS33` 3 A Schottky across BATT-VSYS). **CRITICAL LIMITS**: (1) Max operating VIN = 21 V (abs max 22 V) — zero margin for 20 V + 5% (21.0 V) + hot-plug ringing! (2) Powered ONLY from `PPVAR_INP_SYS` — completely dead on battery (I2C reads `0x00`, cannot measure battery discharge current or VBAT on battery). (3) `CHG_NTC` is tied to fixed resistors (`R306=10kΩ`, `R307=15kΩ`, `R304=DNP`) — **no actual battery NTC thermistor!** |
| **TPS55289** | **CONFIRMED** (`U500`) | **CONFIRMED** (I2C `0x75`) | `TPS55289RYQR` (VQFN-21-HR, TI) | 30 V buck-boost (400 kHz via `R500=49.9kΩ`, `L700=4.7 µH` `XAL7070-472MEC`, `R505=0.01 Ω` shunt on `ISP/ISN`, `R503=150kΩ` CDC, `MODE` low → `0x75`). **Discrepancy**: Schematic p.6 fits external FB divider `R531=100kΩ/R532=5.1kΩ` with note *"set to use an external resistor divider"*, but firmware (`tps55289.c`) writes `VOUT_FS = 0x03` (**internal feedback**, 20 V scale). Also `R522=5.1kΩ` pull-down on `PDS_EN` causes output dropout if CH32X resets! |
| **RP2040** | **CONFIRMED** (`U400`, **on MAIN BOARD**) | **CONFIRMED** (UI + WUPS Router MCU) | `RP2040` (QFN-56) + `X400` 12 MHz + `U401` QSPI Flash | **README Discrepancy**: `README.md` line 193 states RP2040 is on the UI panel; in reality RP2040 is on the **Main Board**. **BOM/PnP Discrepancy**: `U401` BOM Comment says `W25Q64JV` (8 MB, C2843335), while Schematic & PnP MPN specify `W25Q16JVUXIQ` (2 MB, USON-8) and `platformio.ini` configures a 2 MB flash layout. |
| **Sony NP-F Interface** | **CONFIRMED** (2× plated PCB slots + PCM) | **CONFIRMED** (2S pack, 6.0–8.4 V) | PCB blade slots + `U270` `HY2120-LB` (SOT23-6) + 3× `AP30H50Q` (`Q270–Q272`) + `SW270` (`TS-3027-B`) | 2-terminal (`BAT+`, `BAT-`) interface only — **no midpoint cell balance pin and no battery thermistor contact** on NP-F 2-pin mount (`U270` pin 4 `VC` is tied to `BAT+` or cell sense — note on p.4 `VC` pin 4 has an X/unconnected marker on `HY2120-LB`! Verify carefully: `HY2120-LB` is a **1-cell** IC or 2-cell IC? Wait: `HY2120-LB` is a 2S protection IC whose pin 4 `VC` expects the midpoint tap — on p.4 `VC` is marked NC with a red X, which is a schematic defect in upstream V2!). |
| **DC Barrel Jack** | **CONFIRMED** (`J202`) | **CONFIRMED** (10–19 V / 12–20 V) | `DC-044K-D025` (5.5/2.5 mm, 24 V/7 A) + `FU200` (5 A/125 VDC) + `D200` (`SMAJ20CA`) | OR'd with USB-C IN via `U221`/`Q221` ideal diode. |
| **Temp Monitor** | **CONFIRMED** (`U402`) | **CONFIRMED** (I2C `0x48`) | `LM75BTP,147` (HWSON-8, NXP; alt `PCT2075TP`) | Board temperature only (`OS` pin unconnected). MP2762A also reports die junction temp when mains is present. |
| **Power Monitor / Fuel Gauge** | **ABSENT** | **ABSENT** | *(None — no INA226, no MAX17261)* | **Discrepancy**: Schematic p.1 index says *"04 PCM & Fuel Gauge"* and p.7 block diagram shows **`MAX17261` Fuel Gauge**, but NO `MAX17261` exists in p.4, BOM, or PnP! **No INA226 or output/battery current monitor exists** — SoC is purely an OCV voltage LUT (`3.20–4.00 V/cell`) with no IR/coulomb compensation. |
| **Ideal Diode OR-ing (Input)** | **CONFIRMED** (`U220`/`Q220`, `U221`/`Q221`) | Hardware-automatic | 2× `AP74700QW6-7` (SOT23-6) + 2× `AP30H50Q` (30 V 40 A N-MOS) | Automatic diode-OR between `PPVAR_VBUS_INP` (`J200`) and `PPVAR_DC_INP` (`J202`) → `PPVAR_INP_COM`. Higher voltage wins; blocks reverse current between inputs. |
| **Input Gate Switch** | **CONFIRMED** (`Q222`/`Q201`) | Driven by CH32X `PA6` (`DC_INP_EN_SRC`) | `WSD30L40DN33` (30 V 40 A P-MOS) + `DTC143ZE` | Gates `PPVAR_INP_COM` → `PPVAR_INP_SYS` (`MP2762A IN`). Controlled in `TIM1_UP_IRQHandler` with hysteresis: ON ≥ 10 V (`0x793`), OFF ≤ 9 V (`0x6D1`). |
| **Output VBUS Switch** | **CONFIRMED** (`Q500`/`Q501`) | Driven by CH32X `PA7` (`VBUS_OUT_EN`) | **SINGLE** `WSD30L40DN33` (30 V 40 A P-MOS) + `DTC143ZE` | **CRITICAL GAP**: Single P-MOSFET (`S=PPVAR_PDS_OUT`, `D=PPVAR_VBUS_OUT`) does **NOT** block reverse current! Its body diode conducts freely from `J750` VBUS back into `TPS55289`! |
| **3.3 V Logic Buck (`ULP`)** | **CONFIRMED** (`U550`, `D550`/`D551`) | Always-on (`PP3300_PD` = 3.35 V) | Schematic & PnP MPN: `AP63300WU-7` (3 A, 32 V); **BOM Comment Discrepancy**: `AP63200WU-7` (C2158012) | Fed by diode-OR of `PPVAR_VBAT+` (`D550` `DSK24`) and `PPVAR_INP_COM` (`D551` `DSK24`). EN UVLO ~4.82–5.16 V. |
| **ESD Protection** | **CONFIRMED** (`U201`, `U751`) | Hardware | 2× `RCLAMP0524PA` | Protects `CC1/CC2/D+/D-` on `J200` and `J750`. |
| **M.2 LTE-M Expansion** | **CONFIRMED** (`J100`) | Supported by RP2040 `UART1` + `firmware-ESP32-LTE-M` (`esp32:0.8.18`) | `HYCW33B-05NGFF-670B` (M.2 B-Key H6.7) | Hosts optional **W3P MODEM V1** (`ESP32-S3FH4R2` + `SIM7080G` LTE Cat-M1). |
| **UI Panel Components** | **CONFIRMED** (`ui-panel/`) | Driven by RP2040 `I2C0` (`0x3C`) + `GPIO13/14` | `DS1` = **`OLED-SSD1315`** 64×32 (C18723009; README says SSD1306), `U1` = `RT9193-3.3`, `SW1`/`SW2` | 3.3 V LDO on UI panel is fed by `PP3300_PD` (3.35 V) via `J400R.1` → `J2L1.1`. |
| **I2C Bus Bridge (`R516`/`R517`)** | **NOT POPULATED** (absent from BOM/PnP) | RP2040 `GPIO18/19` unused | 0 Ω links between `SYS_I2C` and `RP_I2C` | Only `CH32X035` masters `SYS_I2C` (software bit-bang on `PC18/PC19`, **no ACK checking**!). |

---

## 4. Trace of All 10 Required Behaviors: Upstream Baseline vs. Gaps

| # | Behavior | Already Implemented Upstream (Exact Hardware & Code) | Missing / Needs Enhancement |
|---|---|---|---|
| **1** | **PD Input Negotiation** | **HW rev.3 + `firmware-ch32x/User/husb238.{c,h}` + `main.c:1316-1373`**: `HUSB238` (I2C `0x08`) self-negotiates via VSET/ISET straps on attach, then CH32X polls every 2 s, reads `SRC_PDO_5V..20V`, applies a satisficing policy (floor 9 V, cap 20 V / 5 A, target ≥ 45 W in preference order `15 > 12 > 18 > 20 > 9 V`, 90% tie-band for weak sources, fallback 5 V), and issues `SRC_PDO` + `GO_COMMAND=REQUEST_PDO` once per attach; detach resets `Husb_Pd_Optimized`. | (1) **Published V2 REV1 schematics lack HUSB238** (must add `HUSB238` or upgraded sink controller to Rev 2.0 KiCad design). (2) **No PD 3.1 EPR/PPS** on HUSB238 (and `MP2762A` max operating VIN is 21 V — requesting 20 V leaves 0 V margin at 20 V +5% = 21.0 V!). (3) 2 s poll cadence is slow; no brownout-triggered dynamic step-down renegotiation; ACK-less bit-bang I2C; `Husb_Pd_Optimized` one-shot never retries if `PD_RESPONSE != SUCCESS`. (4) `PA6` gate cuts off at ≤ 9 V (`0x6D1`), which rejects 9 V PDOs! |
| **2** | **External Power Selection** | **HW p.3 (`U220`/`Q220` + `U221`/`Q221`)**: Hardware ideal-diode OR-ing (`2× AP74700QW6-7` + `AP30H50Q`) merges `J200` (USB-C IN) and `J202` (DC Barrel) into `PPVAR_INP_COM`. Higher voltage automatically wins. `PA1` ADC reads `PPVAR_INP_COM` only; `Husb_Data.attached` infers USB-C presence. | (1) **Cannot enforce deterministic source priority** (e.g., prefer USB-C PD over DC barrel or vice-versa regardless of voltage) — only higher-V wins. (2) **No per-port voltage or current sensing** (`PA1` sees post-OR `PPVAR_INP_COM` only; cannot distinguish barrel voltage when USB-C is higher, or vice-versa). (3) No active input-switch muxing or soft handoff control. |
| **3** | **Power Path Switching** | **HW p.5 (`U300` `MP2762A` NVDC) + `D300` (`SS33`) + `Q222`**: `MP2762A` regulates `PPVAR_CHG_VSYS` (6.0–8.4 V) from `PPVAR_INP_SYS` while charging the battery; when mains drops, internal BATTFET + parallel Schottky `D300` supply `VSYS` from `PPVAR_VBAT+` instantaneously in hardware (zero-glitch failover). `Q222` (`PA6`) opens below 9 V and closes above 10 V in 1 kHz `TIM1_UP_IRQHandler`. | (1) **No true 5-mode power passthrough FSM (Modes A–E)**, no dynamic power budget, no input stability dwell timer on power recovery (Mode E — `PA6` snaps ON on a single 1 ms ADC tick ≥ 10 V!). (2) **No input current/power headroom awareness**: `MP2762A` input current limits (`ILIM1`/`ILIM2`) are hardcoded to **5.0 A** regardless of negotiated PD input contract (e.g. a 15 V / 1.8 A or 12 V / 2 A charger can be overloaded and collapse!). (3) No limited-input-power Mode D throttling (charge current reduction + output derating + anti-brownout hysteresis). |
| **4** | **Battery Charge Control** | **`firmware-ch32x/User/mp2762a.{c,h}`**: Configures `MP2762A` over I2C (`0x5C`): `ILIM1=5 A`, `ILIM2=5 A`, `VLIM=4.5 V`, fixed **`ICHG = 500 mA`**, **`VBAT_REG = 8.10 V`** (4.05 V/cell gentle-full), termination enabled, I2C watchdog/safety timer disabled, `DIG_SKIP_EN` cleared (`ch32x:1.1.2`). Refreshes config every 2 s; debounced battery presence detection every 500 ms + hot-swap charge restart. | (1) **Charge current is hardcoded static 500 mA** — no dynamic charge current scaling based on spare input power budget (`P_in_max - P_load`) or thermal state. (2) **NO real battery NTC thermistor** (`R306=10k/R307=15k` fixed voltage divider on `CHG_NTC`!) → **no JEITA cold/warm/hot charge throttling or cutoff**. (3) Safety timer disabled (`CONFIG1=0x44`), relying solely on MCU. (4) No battery-full bypass cycling guard / configurable recharge threshold management beyond chip default. |
| **5** | **Output Voltage Generation** | **HW p.6 (`U500` `TPS55289`) + `firmware-ch32x/User/tps55289.{c,h}`**: Generates 5.0–15.0 V from `VSYS` (6.0–8.4 V) via I2C `0x75`, 400 kHz, internal FB (`INTFB=0x03`, 20 V scale), 3 ms OCP delay (`VOUT_SR=0x11`), `CDC=0.7 V` cable droop comp, `HICCUP=1`, `FPWM=1` (`ch32x:1.1.2`). Re-applies cached setpoint every 2 s. `PA0` ADC independently reads `PPVAR_VBUS_OUT`. | (1) **CH32X reset causes VBUS_OUT drop** because `PDS_EN` (`PB0`) has pull-down `R522=5.1kΩ` (explicitly noted as a known HWv3 issue in `main.c:1181` & `tps55289.c:54`). (2) **Output current is NEVER measured** (`TPS55289` has no IOUT ADC; no INA226 on output; `iout_limit_mA` reports the limit register only). (3) Schematic external FB divider `R531/R532` contradicts firmware internal FB mode. (4) No thermal derating of output power. |
| **6** | **PD Output Negotiation** | **`firmware-ch32x/User/PD_Process.{c,h}`**: Full USB-PD 3.0 Source FSM on `CH32X035` PHY (`PC14/15`), advertising 4 fixed PDOs (`5V/5A`, `9V/3A`, `12V/2.25A`, `15V/1.8A`, with USB Comm Capable bit), **Raspberry Pi 5 27 W VDM identity** (`VDM_RPI_TX_Tab` unlocking 5 A on Pi 5), **DR_Swap Accept** (switching to UFP + honest `VDM_UFP_ID_ACK_Tab` + `Enter_USB` USB2 Accept so Pi 5 / macOS / Linux act as USB host while powered), `Soft_Reset`, `Get_Source_Cap`, `VCONN_Swap` Reject, and `VBUS_disable()` on detach. | (1) **Advertised PDO table is completely static** (`SrcCap_5V5A_Tab`) — cannot dynamically derate/re-advertise lower power or disable high-voltage PDOs when running on a weak charger (Mode D) or low battery / thermal limit! (2) No VCONN / e-marker cable detection (docs note user must supply an e-marked 5 A cable). (3) GoodCRC revision byte is hardcoded to PD 2.0 (`0x61`/`0x41`) even under PD 3.0 contracts. (4) No active VBUS discharge control on downward voltage transitions or detach (`MODE_DISCHG_BIT` is left 0; relies only on 10.2 kΩ passive bleeders `R520+R521`/`R524+R525`). |
| **7** | **Reverse Current Blocking (RCB)** | **Input side ONLY**: `U220`/`Q220` and `U221`/`Q221` (`AP74700QW6-7` ideal diodes) block reverse current back out of `J200` (USB-C IN) and `J202` (DC Barrel), and prevent cross-conduction between the two inputs. | **CRITICAL OUTPUT GAP**: Output load switch `Q500` (`WSD30L40DN33`) is a **SINGLE P-MOSFET** whose body diode conducts directly from `J750` VBUS (`PPVAR_VBUS_OUT`) backward into `PPVAR_PDS_OUT` / `TPS55289`! (`PD_Process.c:830` even documents a field incident where a powerbank back-fed into `J750` and reset the unit!) **Needs back-to-back N-MOSFETs or ideal-diode RCB controller on `J750` VBUS output**, plus input back-to-back FET protection on `Q222` if full bidirectional isolation is required. |
| **8** | **Power-Loss Detection** | **CH32X (`main.c:816-861, 1635-1665`)**: `TIM1_UP_IRQHandler` samples `PA1` at ~1 kHz and switches `PA6` (`DC_INP_EN_SRC`) with 9 V / 10 V hysteresis. `wups_power_event_tick()` runs at 1 Hz with 4.5 V / 5.5 V hysteresis and broadcasts `WUPS_PWR_EVT_MAINS_LOST (1)` / `MAINS_RESTORED (2)`. **RP2040** detects `vbus_in_mV <= 5000`, plays buzzer alert, updates OLED. **Host Service (`shutdown_sm.rs`)** detects `vbus_in_mv < 8000 || > 26000`. | (1) **1 Hz polling latency for `MAINS_LOST` WUPS event** (can take up to 1 s after mains drop; no immediate interrupt-driven event emission). (2) **Inconsistent voltage thresholds across layers**: CH32X `PA6` cutoff = 9.0 V/10.0 V, CH32X `power.event` = 4.5 V/5.5 V, RP2040 = 5.0 V, Host Service = 8.0 V–26.0 V! (3) **No brownout / sag early-warning event** (e.g., Mode D limited input power vs full mains loss). (4) Host service ignores `power.event` `MAINS_LOST`/`MAINS_RESTORED` for state-machine acceleration (only logs/records it and polls `power.status` at 1 Hz). |
| **9** | **UV / OC Protection** | **Battery PCM (`U270` `HY2120-LB`)**: hardware 2S over-discharge/overcurrent FETs (`Q270–Q272`) — *caveat: `VC` pin 4 unconnected on V2 schematic!* **Input**: `FU200` 5 A fuse + `D200` `SMAJ20CA` TVS on barrel; `MP2762A` internal UVLO/ILIM/OVP/fault register. **Output**: `TPS55289` hardware current limit (`5.2/3.1/2.3/1.9 A` per PDO), 3 ms OCP delay, HICCUP SCP, OVP/OCP/SCP sticky status bits polled every 2 s and packed into `power.status v2` `faults[10:8]`. **System**: CH32X IWDG (4.0 s) + `ULP` `AP63300` EN UVLO (~4.82–5.16 V). | (1) **No input OVP/TVS on USB-C IN `J200` VBUS** (`U201` only clamps `CC/D+/D-`, no VBUS TVS or OVP cutoff above 21 V to protect `MP2762A`!). (2) **No fuse on USB-C IN `J200` VBUS**. (3) **No hardware or software battery UVLO cutoff of `TPS55289` (`PDS_EN`)** before `HY2120-LB` slams battery off (no clean UVLO threshold with hysteresis in CH32X). (4) **No latched fault lockout / controlled retry policy** on repeated OCP/SCP/RCB/OTP faults (`main.c:1394` unconditionally restarts MP2762A every 500 ms on any fault!). (5) `HY2120-LB` `VC` cell-midpoint pin is floating on V2 schematic (broken 2S cell balance protection!). |
| **10** | **Host Power-State Telemetry & WUPS Protocol** | **Full binary WUPS v1 framing** (`common/protocol.h`, `protocol_desc.md`) over `CH32X ↔ UART0 (921600) ↔ RP2040 ↔ USB-CDC ↔ RPi 5` (`w3p-ups` Rust daemon) + `UART1 ↔ ESP32-S3`. CH32X emits `wups_power_status_v2_t` (40 B) at 1 Hz + `power.event` on transitions. RP2040 caches/routes frames and renders 5 OLED screens. Rust `w3p-ups` decodes `power.status` v1 & v2, computes OCV SoC LUT, runs low-battery shutdown SM (with grace delay & cancel hysteresis), exposes Unix IPC socket (`status`/`watch`), and emits `host.status` / `host.event`. | (1) **Host service down-converts `PowerStatusV2` → `PowerStatusV1` (`to_v1()`)**, discarding `flags`, `pd_in_mV/mA`, `pd_out_mV/mA`, `vout_set_mV`, `vbus_out_mV` ADC, and separate LM75B/MP2762A temperatures! (2) **No passthrough mode (Modes A–E), real input power/current (INA226), real output load current, battery discharge current, SoC/runtime estimate, or derating/reason telemetry** in WUPS payload (needs backward-compatible WUPS v1.1 / `power.status v3` or extended TLV/opcode while keeping v1/v2 100% intact). (3) No structured event log file / Mode D limited-power alert / recovery resync handshake in `w3p-ups`. |

---

## 5. Exact WUPS v1 Wire Protocol Specification (Audited from `common/protocol.h`)

### Frame Structure (`14 + LEN` bytes, + 1 trailing `0x00` guard byte on UART/USB-CDC streams)
```text
Byte:   0     1     2     3      4     5      6     7      8      9     10..(10+LEN-1)  10+LEN  11+LEN  12+LEN  13+LEN  [stream]
      +-----+-----+-----+-----+-------+----+-------+-----+-------+-------+-------------+-------+-------+-------+-------+--------+
      |0xAA |0x55 | DST | SRC | CLASS | OP | FLAGS | SEQ | LEN_L | LEN_H |   PAYLOAD   | CK_A  | CK_B  | 0x55  | 0xAA  | (0x00) |
      +-----+-----+-----+-----+-------+----+-------+-----+-------+-------+-------------+-------+-------+-------+-------+--------+
```
- **Max Payload**: `WUPS_MAX_PAYLOAD = 240` bytes (`WUPS_MAX_FRAME = 254` bytes).
- **Checksum**: UBX-style Fletcher-8 (`a += byte; b += a;`) over bytes `2 .. (10 + LEN - 1)` (`DST` through last payload byte; excludes `SYNC`, `END`, and `GUARD`).
- **Endianness**: All multi-byte fields are **little-endian**, `__attribute__((packed))` (always `memcpy` on MCU).
- **Resync Safeguard**: Deframers MUST use `RESET_WITH(b): state = (b == 0xAA) ? SYNC2 : SYNC1` because `END2 == SYNC1 == 0xAA`, plus 50 ms mid-frame idle reset.
- **Node Addresses**: `0x00=NULL`, `0x01=RPI`, `0x02=RP2040`, `0x03=CH32X`, `0x04=ESP32`, `0x05=INTERNAL` (MCUs only), `0xFF=BROADCAST`.
- **Flags**: `bit0=REQ (0x01)`, `bit1=RESP (0x02)`, `bit2=EVENT (0x04)`, `bit7=NEED_ACK (0x80, reserved)`.
- **Classes**: `0x01=SYSTEM`, `0x02=POWER`, `0x03=NET`, `0x04=HOST`, `0x05=UI`.

### Current `wups_power_status_v2_t` Layout (CLASS=`0x02`, OP=`0x01`, 40 bytes)
| Offset | Size | Type | Field | Meaning |
|---|---|---|---|---|
| 0 | 1 | `u8` | `version` | `= 2` (v1 was 20 bytes with `version = 1`) |
| 1 | 1 | `u8` | `flags` | `b0=DC_IN_EN`, `b1=VBUS_OUT_EN`, `b2=BATT_PRESENT`, `b3=POWER_GOOD`, `b4=USB_C_ATTACH` |
| 2 | 1 | `u8` | `charge_state` | `0=not_charging`, `1=trickle`, `2=fast`, `3=done` |
| 3 | 1 | `u8` | `reserved` | `0` |
| 4 | 2 | `u16` | `vbus_in_mV` | CH32X `PA1` ADC (post-OR input bus) |
| 6 | 2 | `u16` | `pd_in_mV` | HUSB238 negotiated input voltage (0 = N/A) |
| 8 | 2 | `u16` | `pd_in_mA` | HUSB238 negotiated input current (0 = N/A) |
| 10 | 2 | `u16` | `vbus_out_mV` | CH32X `PA0` ADC (output rail) |
| 12 | 2 | `u16` | `vout_set_mV` | TPS55289 commanded voltage |
| 14 | 2 | `u16` | `vout_read_mV` | TPS55289 voltage register readback |
| 16 | 2 | `u16` | `iout_limit_mA` | TPS55289 current **limit** (NOT measured load current) |
| 18 | 2 | `u16` | `pd_out_mV` | Active output PD contract voltage (0 = rail off) |
| 20 | 2 | `u16` | `pd_out_mA` | Active output PD contract current (0 = rail off) |
| 22 | 2 | `u16` | `vbat_mV` | CH32X `PA5` ADC (2S pack voltage) |
| 24 | 2 | `i16` | `ichg_mA` | MP2762A charge current (`0` on discharge) |
| 26 | 2 | `u16` | `vsys_mV` | MP2762A `VSYS` ADC (`0` when unpowered) |
| 28 | 2 | `u16` | `iin_mA` | MP2762A `IIN` ADC (`0` when unpowered) |
| 30 | 2 | `i16` | `temp_lm_dC` | LM75B board temp (0.1 °C) |
| 32 | 2 | `i16` | `temp_mp_dC` | MP2762A die temp (0.1 °C; `-32768` = unpowered) |
| 34 | 2 | `u16` | `faults` | `bits[7:0]` = MP2762A `REG14H`, `b8=TPS_SCP`, `b9=TPS_OCP`, `b10=TPS_OVP` |
| 36 | 4 | `u32` | `uptime_s` | CH32X uptime in seconds |

**Compatibility Note**: Every receiver dispatches `power.status` by `payload[0]` (`version`). Any WUPS v1.1 extension (e.g., `power.status` v3 or a new `POWER` op) can coexist cleanly while remaining 100% backward-compatible with v1/v2 receivers.

---

## 6. Programming Languages, SDKs & Build Systems

| Subproject | Upstream Path / Repo | Language | SDK / Framework | Build System & Toolchain | Declared Version |
|---|---|---|---|---|---|
| **CH32X035 Power FW** | `Web3-Pi-UPS/firmware-ch32x/` | **C** (`gnu99`) + RISC-V Assembly | WCH CH32X035 Standard Peripheral Library (SPL) + WCH USB-PD sample base | **GNU Make** (`Makefile`) & **MounRiver Studio 2** (`V2.4.0`, `.wvproj`/`.cproject`); WCH `riscv-none-embed-gcc` 8.2 (`-march=rv32imacxw -mabi=ilp32 -Os`, MRS Toolchain V1.92); flashed via USB ISP (`wchisp`) | `ch32x:1.1.2` |
| **RP2040 UI & Router FW** | `Web3-Pi-UPS/firmware-rp2040/` | **C++** (Arduino) | `arduino-pico` **5.6.1** (Earle Philhower), `Adafruit GFX ^1.12.3`, `Adafruit SSD1306 ^2.5.15`, `QRCode ^0.0.1`, LittleFS OTA | **PlatformIO** (`platformio.ini`, pinned `maxgerhardt/platform-raspberrypi#aa70b80`, GCC 14.2.0); env `pico` (`picotool`/UF2) & `pico_swd` (`cmsis-dap`) | `rp2040:1.2.4` |
| **ESP32-S3 LTE-M FW** | `Web3-Pi-UPS/firmware-ESP32-LTE-M/` | **C** | **ESP-IDF v6.0.2** (`esp_modem`, `espressif__mqtt`, `esp_https_ota`, `microecc`) | **CMake / `idf.py`** (`set-target esp32s3`) | `esp32:0.8.18` |
| **RPi Host Service** | `Web3-Pi-UPS-Service/` | **Rust** (Edition 2021) | `tokio` 1, `tokio-serial` 5.4, `serde`/`serde_json`, `toml` 0.8, `clap` 4, `tracing` + `tracing-journald`, `anyhow`, `thiserror`, `libc` | **Cargo** (`Cargo.toml` + `Cargo.lock`, `Cross.toml` for `aarch64-unknown-linux-gnu`); builds 2 binaries: `w3p-ups` (systemd daemon + CLI) & `ups-live` (desktop live TUI) | `w3p-ups` `2.2.1` |
| **Web Workbench** | `Web3-Pi-UPS-Workbench/` | **Vanilla JS (ES modules)** + HTML/CSS | Browser **Web Serial API** + **WebUSB** + vendored `esptool-js` | Static web app (served via `nginx:1.31.9` / `Dockerfile` or `python3 -m http.server`); unit tests via Node (`tools/test-*.mjs`) | *(unversioned)* |
| **Host Regressions** | `Web3-Pi-UPS/tools/` | **Python 3** + **C11** | Standard `cc` with `-fsanitize=address,undefined` | Executed via `.github/workflows/firmware-ci.yml` | — |
