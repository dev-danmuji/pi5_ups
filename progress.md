# Web3 Pi UPS Enhanced — Engineering Progress Log

## Repository Baseline & Branching
- **Repository Root**: `/home/haru/projects/pi5-ups/web3-pi-ups-enhanced/`
- **Baseline Commit**: `upstream-baseline` (unmodified upstream `firmware/` & `host-service/` subtrees + licensing + audit)
- **Active Development Branch**: `feat/usb-pd-advanced-passthrough`
- **Upstream References**:
  - `Web3-Pi-UPS` @ `0e5098c06d4980a8dcd3d4f593402e1f3398256b` (`main`)
  - `Web3-Pi-UPS-Service` @ `52d6950d014b2f9008092fa6051ccbe5a6641504` (`main`)
  - `Web3-Pi-UPS-Workbench` @ `1eab33f39d3421e4020dd61de86047b327c95945` (`main`)

## Workstream Status

| Phase / Workstream | Owner | Status | Key Deliverables |
|---|---|---|---|
| **Source Audit & Workspace Init** | `@auditor` | **DONE** | `docs/upstream-audit.md`, `NOTICE.md`, `LICENSE`, `hardware/LICENSE-CERN-OHL-S-v2.txt`, `.gitignore`, baseline `firmware/` & `host-service/`, branch `feat/usb-pd-advanced-passthrough` |
| **PD Input Architecture & Frozen Interface Spec** | `@pd-input-eng` | In Progress | `docs/interface-spec-pd-power.md`, `docs/pd-input.md` |
| **Advanced Power Passthrough (Modes A–E)** | `@power-path` | In Progress | `docs/passthrough.md` |
| **KiCad 9 Libraries, Reconstruction & PCB Exports** | `@kicad-lib`, `@kicad-board` | In Progress | `hardware/kicad/**`, `hardware/exports/**`, `docs/ecad-verification.md` |
| **SPICE Verification** | `@spice-mux`, `@spice-trans` | Pending | SPICE decks, failover/RCB/brownout waveforms |
| **CH32X035 Firmware & WUPS v1.1** | `@fw-ch32` | Ready to Start (branch unblocked) | `firmware/common/**`, `firmware/firmware-ch32x/**`, `tests/ch32/**` |
| **RP2040 UI & Router Firmware** | `@fw-rp2040` | Ready to Start (branch unblocked) | `firmware/firmware-rp2040/**`, `tests/rp2040/**` |
| **Raspberry Pi Host Service (Rust)** | `@host-svc` | Ready to Start (branch unblocked) | `host-service/**`, `tests/host-service/**` |
| **Adversarial Verification (ECAD, SPICE, FW, Proto)** | `@verif-ecad`, `@verif-fw`, `@verif-spice`, `@verif-proto` | In Progress | `tests/hw-audit/**`, `tests/adversarial/**`, adversarial review reports |

## Key Findings Handed Off from Audit
1. **No editable CAD upstream**: `hardware/electronics/main-board/` is Altium Designer 23.10.1 export (`UPiS_V2` VER2 REV1, 46.80×90.30 mm, 4-layer); `ui-panel/` is KiCad export (`Web3Pi_UPS_1` v8, 46.80×15.05 mm, 2-layer). Clean-room KiCad 9 reconstruction + Rev 2.0 enhancement is required.
2. **Published HW vs FW revision split**: Published schematics are **VER2 REV1** (CC analog mux `U230`/`U231`, no `HUSB238`, `R433=DNP`), while `firmware-ch32x` (`ch32x:1.1.2`) targets unpublished **HW rev.3** (`HUSB238` at `0x08`, `R433=100 Ω`).
3. **Critical upstream hardware gaps confirmed**:
   - Single P-MOS output switch `Q500` has **no reverse current blocking** on `J750` VBUS OUT (body diode back-feeds `TPS55289`).
   - `MP2762A` max operating VIN = **21 V** (0 V margin on 20 V + 5% = 21.0 V) and lacks input VBUS TVS/OVP/fuse on `J200`.
   - `MP2762A` is unpowered on battery (no battery discharge current sensing); no INA226 / output load current sensing; no `MAX17261` fuel gauge despite p.7 block diagram; no real battery NTC (`CHG_NTC` fixed resistors).
   - `PDS_EN` pull-down `R522=5.1 kΩ` drops Pi 5 power on CH32X reset.
   - `HY2120-LB` `VC` pin 4 is unconnected on VER2 REV1 schematic.
4. **Build stacks verified**: CH32X (`Makefile` / WCH `riscv-none-embed-gcc`), RP2040 (PlatformIO `arduino-pico 5.6.1`), Host Service (Rust Cargo `w3p-ups` v2.2.1).
