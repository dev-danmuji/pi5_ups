# Attribution & Upstream Provenance Notice

This repository (`web3-pi-ups-enhanced`) is a derivative hardware, firmware, and host-service engineering project built upon the open-source **Web3 Pi UPS** project created by **Web3 Pi** (Robert Mordzon and the Web3 Pi Team).

All modifications preserve upstream copyleft licensing:
- **Software & Firmware (`firmware/`, `host-service/`, `tests/`)**: Licensed under the **GNU General Public License v3.0** (`GPL-3.0-only`), see [LICENSE](LICENSE) and preserved upstream license files in `firmware/LICENSE-SOFTWARE` and `host-service/LICENSE`.
- **Hardware (`hardware/`)**: Licensed under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal** (`CERN-OHL-S-2.0`), see [hardware/LICENSE-CERN-OHL-S-v2.txt](hardware/LICENSE-CERN-OHL-S-v2.txt).

## Exact Upstream Baseline References

All upstream repositories were audited read-only in `upstream/` (unmodified) at the following exact commits:

| Upstream Repository | URL | Branch | Commit SHA | License |
|---|---|---|---|---|
| **Web3-Pi-UPS** | https://github.com/Web3-Pi/Web3-Pi-UPS | `main` | `0e5098c06d4980a8dcd3d4f593402e1f3398256b` | Dual: `GPL-3.0` (`LICENSE-SOFTWARE`) & `CERN-OHL-S v2` (`LICENSE-HARDWARE`) |
| **Web3-Pi-UPS-Service** | https://github.com/Web3-Pi/Web3-Pi-UPS-Service | `main` | `52d6950d014b2f9008092fa6051ccbe5a6641504` | `GPL-3.0-only` (`LICENSE`, `Cargo.toml`) |
| **Web3-Pi-UPS-Workbench** | https://github.com/Web3-Pi/Web3-Pi-UPS-Workbench | `main` | `1eab33f39d3421e4020dd61de86047b327c95945` | `GPL-3.0` (`LICENSE`) |

Official project documentation reference consulted: `https://docs.web3pi.io/ups/`.

## Baseline Subtrees Copied

- `firmware/common/` ← `Web3-Pi-UPS/common/` @ `0e5098c06d4980a8dcd3d4f593402e1f3398256b`
- `firmware/firmware-ch32x/` ← `Web3-Pi-UPS/firmware-ch32x/` @ `0e5098c06d4980a8dcd3d4f593402e1f3398256b`
- `firmware/firmware-rp2040/` ← `Web3-Pi-UPS/firmware-rp2040/` @ `0e5098c06d4980a8dcd3d4f593402e1f3398256b`
- `firmware/LICENSE-SOFTWARE` ← `Web3-Pi-UPS/LICENSE-SOFTWARE` @ `0e5098c06d4980a8dcd3d4f593402e1f3398256b`
- `host-service/` ← `Web3-Pi-UPS-Service/` @ `52d6950d014b2f9008092fa6051ccbe5a6641504`
- `LICENSE` ← `Web3-Pi-UPS/LICENSE-SOFTWARE` (GPL-3.0)
- `hardware/LICENSE-CERN-OHL-S-v2.txt` ← `Web3-Pi-UPS/LICENSE-HARDWARE` (CERN-OHL-S v2)

## Bundled Third-Party Components

Bundled third-party components retain their original copyright and license headers, including:
- **WCH (Nanjing Qinheng Microelectronics Co., Ltd.)** CH32X035 peripheral drivers, startup code, and USB-PD sample base in `firmware/firmware-ch32x/{Core,Debug,Peripheral,Startup,User/PD_Process.*}`.
- **Adafruit GFX Library**, **Adafruit SSD1306**, **QRCode**, and **arduino-pico** (Earle F. Philhower III) dependencies declared in `firmware/firmware-rp2040/platformio.ini`.
- **Rust crate dependencies** declared in `host-service/Cargo.toml` and `host-service/Cargo.lock`.

## Trademarks

*Raspberry Pi* is a trademark of Raspberry Pi Ltd. *Sony NP-F* is a trademark of Sony Corporation. *Web3 Pi* is the name of the upstream open-source project. All trademarks are referenced solely for compatibility and descriptive attribution.
