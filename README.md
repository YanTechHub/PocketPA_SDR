<h1 align="center">PocketPA SDR</h1>

<p align="center">
  <strong>1T1R SDR transceiver board · Zynq-7000 + AD9363 · Onboard JTAG/UART · +15.5 dB TX PA</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License: MIT"></a>
  <a href="examples/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN.pdf"><img src="https://img.shields.io/badge/Firmware-PlutoSDR%20v0.38-blue?style=flat-square" alt="Firmware: PlutoSDR v0.38"></a>
  <img src="https://img.shields.io/badge/RF-AD9363BBCZ%20%7C%201T1R-red?style=flat-square" alt="RF: AD9363BBCZ, 1T1R">
  <img src="https://img.shields.io/badge/SoC-Zynq--7000%20XC7Z010-orange?style=flat-square" alt="SoC: Zynq-7000 XC7Z010">
</p>

<p align="center">
  <img src="image/PocketPA_SDR_Product_Photo.jpg" alt="PocketPA SDR board, front view and right-side USB Type-C ports" width="760">
</p>

<p align="center">
  <a href="https://yantechlab.com/products/yx-os82-pocketpa-sdr-software-defined-radio-development-board-with-onboard-jtag-and-pa-amplifier"><strong>Buy PocketPA SDR</strong></a>
   · 
  <a href="docs/PocketPA_SDR_Product%20Specifications_EN.pdf"><strong>Product Specification</strong></a>
   · 
  <a href="examples/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN.pdf"><strong>Firmware Guide</strong></a>
   · 
  <a href="docs/PocketPA%20SDR%20Out-of-Box%20Quick%20Test%20Guide%20V1.1.docx"><strong>Quick Test Guide</strong></a>
   · 
  <a href="tools/readme.md"><strong>Tools & Drivers</strong></a>
</p>

## Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware](#hardware)
- [Specifications](#specifications)
- [What's in the Box](#whats-in-the-box)
- [Quick Start](#quick-start)
- [Safety](#safety)
- [Firmware and Recovery](#firmware-and-recovery)
- [Software Ecosystem](#software-ecosystem)
- [Documentation](#documentation)
- [Repository Layout](#repository-layout)
- [Support](#support)
- [License and Notes](#license-and-notes)

## Overview

PocketPA SDR is a 1T1R software-defined radio (SDR) transceiver board designed and manufactured by YanTechLab. It pairs the Xilinx Zynq-7000 XC7Z010-2CLG400I SoC with the Analog Devices AD9363BBCZ RF transceiver and integrates an FT2232HQ JTAG/UART debug probe, a 40 MHz / 0.5 ppm TCXO, and an ADL5544 TX power amplifier in a compact metal enclosure.

The board ships with PlutoSDR v0.38 firmware preinstalled, so it works out of the box with the PlutoSDR software ecosystem: IIO Oscilloscope, SDR++, SDR#, GNU Radio, and other libiio/IIO-compatible tools. The hardware design and low-level firmware are PocketPA-specific; PocketPA SDR is not an official Analog Devices product.

Two 50 Ω SMA ports expose one transmit channel (TX1) and one receive channel (RX1). Two USB Type-C connectors provide power and connectivity: either port can power the board, while the USB port carries normal data, the RNDIS network adapter, and USB DFU. The onboard FT2232HQ provides JTAG and UART through the JTAG port.

The target applications are teaching labs, algorithm validation, portable RF prototyping, and custom PS/PL development.

## Features

- **1T1R RF front end** — AD9363BBCZ transceiver with TX1 and RX1 50 Ω SMA ports. The AD9363 has a 2T2R core; one channel is routed on this board.
- **Firmware-extended tuning** — 70 MHz–6 GHz with the factory firmware extension; the AD9363 native nominal range is 325 MHz–3.8 GHz. Up to 56 MHz instantaneous bandwidth and up to 61.44 MSPS sampling.
- **Zynq-7000 processing** — Dual-core ARM Cortex-A9 and Artix-7 FPGA (XC7Z010-2CLG400I), 512 MB DDR3L, and 32 MB QSPI NOR Flash.
- **Onboard debug and recovery** — FT2232HQ JTAG + UART debug probe, JTAG boot mode, and USB DFU firmware update. No external JTAG adapter is required.
- **TX power amplifier** — ADL5544 PA with +15.5 dB typical gain in the TX chain. The RX chain has no external LNA.
- **Dual USB Type-C connectivity** — Either port can power the board. The USB port handles normal data, RNDIS networking, and DFU; the JTAG port connects the debug probe.
- **Precision clocking** — 40 MHz, 0.5 ppm TCXO for the RF reference, plus 50 MHz (PL) and 33.33 MHz (PS) active oscillators.
- **Ready-to-use firmware** — PlutoSDR v0.38 factory firmware, with a PocketPA-specific update and recovery package in this repository.
- **Bench-ready enclosure** — Metal enclosure, labeled front panel, TX/RX protective caps, and POWER / DONE / USER status LEDs.

## Hardware

<p align="center">
  <a href="image/PocketPA_SDR_System%20Block%20Diagram_EN.png">
    <img src="image/PocketPA_SDR_System%20Block%20Diagram_EN.png" alt="PocketPA SDR system block diagram (1T1R, TX with PA)" width="880">
  </a>
</p>
<p align="center"><em>PocketPA SDR system block diagram (1T1R, TX with PA)</em></p>

The Zynq-7000 PS runs Linux, the IIO service, and the USB device stack. The PL implements the AD9363 LVDS IQ interface, sample buffering, and the DDS. The AD9363 uses its 2T2R core with only one TX/RX channel routed to the front-panel SMA connectors.

- **TX chain:** AD9363 TX1 → TC1-1-13M+ balun → ADL5544 PA (typical gain 15.5 dB) → TX SMA
- **RX chain:** RX SMA → TC1-1-13M+ balun → AD9363 RX1 (no external LNA)

The RF reference is a 40 MHz, 0.5 ppm TCXO; the PL and PS use 50 MHz and 33.33 MHz active oscillators. The board boots from QSPI Flash by default and can enter JTAG boot when BOOT is held during power-up.

Hardware design files are available in [hardware/](hardware/); the [schematic PDF](hardware/sch/PocketPA_SDR_V1.0.pdf) and [Altium PCB layout](hardware/pcb/PocketPA_SDR_PCB.PcbDoc) are included in this repository.

## Specifications

| Item                       | Specification                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------- |
| Model                      | PocketPA SDR                                                                                      |
| Main SoC                   | Zynq-7000 XC7Z010-2CLG400I (dual-core ARM Cortex-A9 up to 667 MHz + Artix-7 FPGA)                 |
| RF transceiver             | AD9363BBCZ (2T2R core; 1T1R routed)                                                               |
| Tuning range               | 70 MHz–6 GHz with firmware extension; native AD9363 nominal range 325 MHz–3.8 GHz                 |
| Instantaneous bandwidth    | 200 kHz–56 MHz (adjustable)                                                                       |
| Sample rate and converters | Up to 61.44 MSPS; 12-bit ADC / DAC                                                                |
| Duplex mode                | TDD / FDD (set by the AD9363 internal T/R switch and firmware)                                    |
| TX path                    | TX1: TC1-1-13M+ balun → ADL5544 PA (15.5 dB typical) → TX SMA                                     |
| RX path                    | RX SMA → TC1-1-13M+ balun → AD9363 RX1; no external LNA                                           |
| Antenna ports              | SMA-K × 2 (TX1 / RX1), 50 Ω                                                                       |
| Memory                     | 512 MB DDR3L                                                                                      |
| Storage                    | 32 MB QSPI NOR Flash                                                                              |
| USB ports                  | 2 × USB Type-C: USB (PS USB0, USB 2.0 OTG) and JTAG (FT2232HQ JTAG + UART); either port can power |
| Debug interface            | FT2232HQ JTAG + UART combo, onboard                                                               |
| Boot modes                 | QSPI Flash boot (default); JTAG boot (hold BOOT while powering up)                                |
| Clocking                   | 40 MHz TCXO, 0.5 ppm; 50 MHz active oscillator (PL); 33.33 MHz active oscillator (PS)             |
| Power input                | 5 V DC via USB Type-C; either port can supply power                                               |
| Indicators and buttons     | POWER / DONE / USER LEDs; RST / DFU / BOOT buttons                                                |
| Factory firmware           | PlutoSDR v0.38; PocketPA-specific firmware package                                                |
| Host software              | IIO Oscilloscope, SDR++, SDR#, GNU Radio (gr-iio)                                                 |
| Custom development         | Vivado / Vitis for PS + PL; USB DFU update tool                                                   |

> [!NOTE]
> The 70 MHz–6 GHz range is a firmware extension of the AD9363's native 325 MHz–3.8 GHz operating range. It is not a guaranteed RF performance specification. Output power, EVM, phase noise, frequency accuracy, and receiver sensitivity depend on band, bandwidth, gain settings, and measurement conditions; use the [Product Specification](docs/PocketPA_SDR_Product%20Specifications_EN.pdf) for the full ratings.

## What's in the Box

| Item                             | Details                                                                                                        |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| PocketPA SDR unit                | Metal enclosure, labeled panel, and TX/RX protective caps                                                      |
| USB Type-C data cable            | Must support data transfer; charge-only cables are not supported                                               |
| SMA antenna(s)                   | Quantity per order and packing list                                                                            |
| Quick Test Guide                 | [V1.1 out-of-box verification and loopback procedure](docs/PocketPA%20SDR%20Out-of-Box%20Quick%20Test%20Guide%20V1.1.docx) |
| Electronic documentation package | Schematic, board guide, firmware package, flashing tools, drivers, host software, and PCB files                |

Accessory quantities and delivery format depend on the order configuration; check the packing list for the exact contents.

## Quick Start

The steps below get a new board enumerated and connected in IIO Oscilloscope. For the complete out-of-box acceptance procedure, failure handling, and test records, follow the supplied V1.1 Quick Test Guide.

### 1. Connect and power

Connect a data-capable USB Type-C cable to the **USB** port on the board and a host computer. Use the USB port for normal operation. The JTAG port is for the onboard FT2232HQ debug probe; it can also power the board, but it does not provide the normal PlutoSDR drive and data path.

Keep BOOT and DFU released for a normal boot. The POWER and DONE LEDs turn steady, and the USER LED begins blinking when Linux is running. The first boot, or the first boot after a firmware update, may take 10 seconds.

If the board does not enumerate, confirm that the cable is connected to the USB port, not the JTAG port, and that the cable supports data.

### 2. Install drivers and host software

Install the PlutoSDR USB driver (`PlutoSDR-M2k-USB-Drivers.exe`) and IIO Oscilloscope (`adi-osc-setup.exe`) from the supplied tools package. The driver provides the PlutoSDR USB device and the USB Ethernet/RNDIS network adapter. Tools, drivers, and software links are listed in [tools/readme.md](tools/readme.md).

The supplied quick-test procedure targets Windows 10/11. Linux is supported through libiio.

### 3. Verify enumeration

- A drive named **PlutoSDR** should appear in File Explorer. Its root contains `info.html`, `config.txt`, and `LICENSE.html`.
- Device Manager should list **PlutoSDR Serial Console (COMx)** and **PlutoSDR USB Ethernet/RNDIS Gadget**.
- Open `info.html` and confirm the Model, Serial, and Build fields. The Build should start with v0.38.
- With the RNDIS adapter active, the board is reachable at `http://192.168.2.1/`.
- Do not modify `config.txt`, `info.html`, or the root file system.

The serial console is optional and is not required for IIO or network operation.

### 4. Connect with IIO Oscilloscope

Start IIO Oscilloscope and scan for USB devices. Select the PlutoSDR context; the software may identify the board as `Analog Devices Inc. PlutoSDR (ADALM-PLUTO)` because of firmware compatibility. Verify `hw_serial` against the serial number in `info.html` and confirm `fw_version` reports v0.38.

The device name `ad9361-phy` is normal for the PlutoSDR firmware; the actual RF transceiver is the AD9363, and its `model` attribute should be `ad9363a`.

### 5. First RF loopback (optional)

The first RF check transmits a 1 MHz tone from TX1 and receives it on RX1. It verifies the TX/PA and RX chains and the basic sampling configuration.

> [!WARNING]
> **Never leave the TX port open.** The TX path includes an ADL5544 PA. Set DDS Mode to Disable before changing RF connections, never set TX Attenuation to 0 dB, and keep TX Attenuation at 40 dB for the direct-coax loopback below. Use only locally permitted frequency bands and power levels.

With TX Attenuation set to 40 dB and DDS Scale to -40 dBFS, no external attenuator is required for this loopback. Connect TX1 to RX1 with a 50 Ω SMA coaxial cable, or connect one SMA antenna to each port with at least 30 cm spacing. Coaxial connection is preferred for repeatable results.

| Parameter                    | Setting                                                                |
| ---------------------------- | ---------------------------------------------------------------------- |
| Loopback path                | TX1 ↔ RX1 via 50 Ω SMA coaxial cable, or one antenna per port (≥30 cm) |
| Test frequency               | 2400 MHz for both TX and RX LO                                         |
| Sampling rate / RF bandwidth | 30.72 MSPS / 18 MHz                                                    |
| TX Attenuation               | 40 dB (never 0 dB)                                                     |
| DDS mode                     | One CW Tone                                                            |
| Tone 1                       | 1 MHz, -40 dBFS, phase 90°                                             |
| RX gain control              | slow_attack                                                            |

The displayed Tone 1 frequency may read 0.999859 MHz; this is expected at 30.72 MSPS. A normal result shows two smooth sine waves with roughly 90° phase difference and a clear single spectral peak near 1 MHz, with no clipping.

If the waveform clips, increase TX Attenuation to 50 dB or lower DDS Scale to -50 dBFS. If clipping remains, switch to two antennas. The complete 8-point pass/fail checklist and the record form are in the V1.1 Quick Test Guide.

## Safety

- **Power** — Use only a verified 5 V USB Type-C source. Do not use unverified power supplies, modified cables, or charge-only USB cables.
- **RF termination** — The TX output includes a PA. Connect a 50 Ω load (a 50 Ω coaxial cable or an antenna) before transmitting. Never leave the TX port open.
- **Hot-plugging** — Set DDS Mode to Disable before connecting or disconnecting RF cables. Do not change RF connections while DDS is enabled. Tighten SMA threads by hand; do not use pliers.
- **TX level** — Never set TX Attenuation to 0 dB. For the documented direct-coax loopback, keep TX Attenuation at 40 dB and DDS Scale at -40 dBFS; the Quick Test Guide uses these settings to avoid receiver saturation.
- **Antennas and emissions** — Use only locally permitted frequency bands and power levels. Coaxial connection is preferred. When using antennas, control transmit power and spacing, and do not transmit over the air without authorization.
- **ESD and handling** — Discharge static electricity before handling the board. Do not open the enclosure or disconnect internal connectors while the unit is powered. Avoid condensation, overheating, dust, corrosive gases, and flammable gas environments.
- **Fault conditions** — If abnormal heat, odor, smoke, or drop damage is observed, disconnect power immediately and stop using the unit.

## Firmware and Recovery

PocketPA SDR ships with PlutoSDR v0.38 firmware. The prebuilt PocketPA-specific package is in [firmware/pocketpa_sdr_firmware/](firmware/pocketpa_sdr_firmware/).

| File            | Purpose                                                      |
| --------------- | ------------------------------------------------------------ |
| `boot.bin`      | FSBL + PL configuration + U-Boot boot image                  |
| `fsbl.elf`      | FSBL executable used with `boot.bin` during JTAG programming |
| `pluto.dfu`     | Linux kernel + root filesystem                               |
| `uboot-env.dfu` | U-Boot environment                                           |

The supported process has two stages:

1. **Boot image:** program `boot.bin` and `fsbl.elf` into QSPI Flash over JTAG with Vivado (Vivado 2019.1 or later).
2. **Firmware image:** enter USB DFU mode and program `pluto.dfu` and `uboot-env.dfu` with `dfu-util.exe` via `Load.BAT`.

The factory boot image is already programmed. A normal firmware upgrade only needs Stage 2; a full factory flash or brick recovery may require both stages. The complete procedure, command syntax, failure classification, and verification steps are in the [Firmware Flashing and Brick Recovery Guide](examples/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN.pdf).

> [!CAUTION]
> Do not flash `boot.bin`, `fsbl.elf`, `pluto.dfu`, or `uboot-env.dfu` from another board model, and do not write an official ADALM-PLUTO image. Do not cut power while programming. Run flashing tools from a path containing only ASCII characters and no spaces.

DFU mode is entered by holding the DFU button while powering on; JTAG boot mode is entered by holding BOOT while powering on. The firmware guide covers both paths and the recovery procedure when an update fails.

## Software Ecosystem

| Category               | Support                                                      |
| ---------------------- | ------------------------------------------------------------ |
| Host SDR software      | IIO Oscilloscope, SDR++, SDR#, GNU Radio (gr-iio)            |
| Drivers and libraries  | PlutoSDR USB driver, libiio, USB Ethernet/RNDIS              |
| Network                | RNDIS adapter; board reachable at `192.168.2.1`              |
| Serial console         | FT2232HQ UART; optional, not a pass/fail criterion           |
| Custom development     | Vivado / Vitis for PS and PL; USB DFU update tool            |
| Host operating systems | Windows 10/11 for the quick-test procedure; Linux via libiio |

The board uses a PocketPA-specific firmware package. It is compatible with the PlutoSDR software interface, but it is not a hardware clone of the ADALM-PLUTO. Verify the board using `hw_serial` and `fw_version` rather than relying only on the context name shown by host software.

## Documentation

| Document                                   | Details                                                                                                                                                                                  |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product Specification                      | [PDF](docs/PocketPA_SDR_Product%20Specifications_EN.pdf)                                                                                                                                 |
| Firmware Flashing and Brick Recovery Guide | [V1.0 PDF](examples/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN/PocketPA%20SDR%20Firmware%20Flashing%20%26%20Brick%20Recovery%20Guide%20V1.0_EN.pdf) |
| Quick Test Guide                           | [English V1.1](docs/PocketPA%20SDR%20Out-of-Box%20Quick%20Test%20Guide%20V1.1.docx) · [Russian V1.1](docs/PocketPA%20SDR%20Quick%20Test%20Guide%20V1.1_RU.docx)                                                                                               |
| System Block Diagram                       | [PNG](image/PocketPA_SDR_System%20Block%20Diagram_EN.png)                                                                                                                                |
| Schematic                                  | [PDF](hardware/sch/PocketPA_SDR_V1.0.pdf)                                                                                                                                                |
| PCB Layout                                 | [Altium PcbDoc](hardware/pcb/PocketPA_SDR_PCB.PcbDoc)                                                                                                                                    |
| Mechanical Drawings                        | [Top cover](mechanical/Top%20Cover.pdf), [bottom case](mechanical/Bottom%20Case.pdf)                                                                                                     |
| Firmware Package                           | [firmware/pocketpa_sdr_firmware/](firmware/pocketpa_sdr_firmware/)                                                                                                                       |
| Drivers, Host Software, and Tools          | [tools/readme.md](tools/readme.md)                                                                                                                                                       |

## Repository Layout

```text
PocketPA_SDR/
├── docs/              Product specification
├── examples/          Firmware flashing and brick recovery guide
├── firmware/          PocketPA firmware package, DFU tools, Load.BAT
├── hardware/          Schematic and Altium PCB layout
├── image/             Product photo and system block diagram
├── mechanical/        Top-cover and bottom-case drawings
├── tools/             Drivers and host software download index
├── LICENSE            MIT License
├── README.md
└── README.zh-CN.md    Chinese (Simplified) translation
```

## Support

- **Product page and orders:** [YanTechLab PocketPA SDR](https://yantechlab.com/products/yx-os82-pocketpa-sdr-software-defined-radio-development-board-with-onboard-jtag-and-pa-amplifier)
- **Technical questions:** [GitHub Issues](https://github.com/YanTechHub/PocketPA_SDR/issues)
- **Tools and driver downloads:** [tools/readme.md](tools/readme.md)
- **Manufacturer website:** [yantechlab.com](https://yantechlab.com)
- **Warranty and returns:** handled according to the sales contract and applicable law through YanTechLab.

When opening a support issue, include the board serial number, firmware Build, host operating system, and a short description of the test setup and observed behavior.

## License and Notes

The repository is released under the [MIT License](LICENSE). Third-party components, including Analog Devices PlutoSDR firmware sources and tools, remain subject to their own license terms.



The 70 MHz–6 GHz tuning range is a firmware extension of the AD9363's native nominal 325 MHz–3.8 GHz range and is not a guaranteed RF performance specification. Specifications are typical and subject to change; refer to the Product Specification for full ratings and the supplied Quick Test Guide for the complete out-of-box test procedure.

<p align="center">
  <a href="https://yantechlab.com/products/yx-os82-pocketpa-sdr-software-defined-radio-development-board-with-onboard-jtag-and-pa-amplifier"><img src="https://img.shields.io/badge/Add%20to%20Cart-YanTechLab-orange?style=for-the-badge" alt="Add to Cart"></a>
</p>

<p align="center"><sub>PocketPA SDR is designed and manufactured by <a href="https://yantechlab.com">YanTechLab</a>.</sub></p>
