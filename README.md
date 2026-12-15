# OpenRTX Fork by DB2OE: firmware and qRTX for the MD-UV3x0 / RT3S

Ready-to-use **firmware** for the TYT MD-UV380 / MD-UV390 and Retevis RT3S, and **qRTX**, the
matching programming software for Linux and Windows. Both are built automatically from the forks
[UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) and
[UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX), and published here together with
the user guides.

<p align="center">
  <img src="assets/openrtx-db2oe-demo.gif" alt="Demo of the firmware: start, menu, channels, M17 receive, destinations, transmit, SMS, echo, settings, info" width="328"><br>
  <sub>Recorded in the OpenRTX emulator with simulated M17 traffic (callsigns other than DB2OE are made up).
  Full video: <a href="assets/openrtx-db2oe-demo.mp4">openrtx-db2oe-demo.mp4</a> (4 min).</sub>
</p>

> [!IMPORTANT]
> **Unofficial fork builds.** These are personal builds by Dennis, DB2OE. They are **not**
> releases of the [OpenRTX project](https://github.com/OpenRTX/OpenRTX) or of
> [qdmr](https://github.com/hmatuschek/qdmr), and those projects do not support them. Please do
> not report problems with these builds there: open an [issue in this repository](../../issues).

> [!WARNING]
> **Amateur radio use only.** You need an amateur radio licence to transmit. The software comes
> **without any warranty** (see [License](#license)); you flash it at your own risk. Keep the
> vendor firmware file of your radio before you start.

## Contents

- [What this edition adds](#what-this-edition-adds)
- [qRTX at a glance](#qrtx-at-a-glance)
- [Supported radios](#supported-radios)
- [Downloads](#downloads)
- [Guides](#guides)
- [Source code](#source-code)
- [Credits](#credits)
- [License](#license)

## What this edition adds

The fork focuses on **M17 and FM** on the MD-UV3x0, on top of upstream OpenRTX:

- M17: reflector link/unlink and station destinations from the radio, M17 messages (SMS),
  remote callsign and position/distance display, microphone gain and filter settings.
- FM: repeater shift in VFO, fixes for volume and channel knob.
- Low TX power levels for hotspot use, reworked menu, display dimming.
- Channels saved on the radio ("Device Memory").
- USB backup/restore, device settings and firmware update with qRTX, including switching to
  bootloader mode over USB.

| M17 receive | Destinations | SMS |
| :---: | :---: | :---: |
| <img src="assets/04-m17-receive.gif" alt="M17 receive" width="240"> | <img src="assets/05-destinations.gif" alt="M17 destinations" width="240"> | <img src="assets/07-sms.gif" alt="M17 SMS" width="240"> |
| Incoming call with callsign, meta text and distance | Reflectors and stations, link and unlink from the radio | Write, send and read M17 messages |
| **Transmit** | **Message test via ECHO** | **Settings** |
| <img src="assets/06-transmit.gif" alt="M17 transmit" width="240"> | <img src="assets/08-echo.gif" alt="M17 message test via ECHO" width="240"> | <img src="assets/09-settings.gif" alt="Settings menu" width="240"> |
| TX screen with destination, power and frequency; PTT in a menu transmits at once | Test message to ECHO through hotspot or repeater | Display, radio, M17 and GPS settings on the radio |

## qRTX at a glance

qRTX is the matching programming software: one window, the radio's menu logic in the sidebar,
and nothing of the DMR world you do not need on an M17/FM radio.

<p align="center">
  <img src="assets/qrtx/channels.png" alt="qRTX main window with the channel list" width="820"><br>
  <sub>Channels: FM and M17 side by side, repeater offset instead of a TX frequency, power in watts.</sub>
</p>

| Device settings | Destinations |
| :---: | :---: |
| <a href="assets/qrtx/device-settings.png"><img src="assets/qrtx/device-settings.png" alt="qRTX device settings" width="400"></a> | <a href="assets/qrtx/destinations.png"><img src="assets/qrtx/destinations.png" alt="qRTX M17 destinations" width="400"></a> |
| Callsign, display, M17 and radio settings, read and written directly. | M17 reflectors and stations as the radio shows them (up to 64). |
| **Reflector directory** | **Message templates** |
| <a href="assets/qrtx/reflector-directory.png"><img src="assets/qrtx/reflector-directory.png" alt="qRTX M17 reflector directory" width="400"></a> | <a href="assets/qrtx/message-templates.png"><img src="assets/qrtx/message-templates.png" alt="qRTX message templates" width="400"></a> |
| Pick reflectors from the official M17 host list, with search. | Ready-made texts for M17 messages on the radio. |
| **Maintenance** | **Firmware download** |
| <a href="assets/qrtx/maintenance.png"><img src="assets/qrtx/maintenance.png" alt="qRTX maintenance page" width="400"></a> | <a href="assets/qrtx/firmware-download.png"><img src="assets/qrtx/firmware-download.png" alt="qRTX firmware download from this repository" width="400"></a> |
| Firmware update, library, full backup, clean-up, test report, USB access. | New firmware straight from this repository, checked against `SHA256SUMS`. |

Screenshots: qRTX built from [`34899b3`](https://github.com/UnImAtrIXzEr0/qRTX/commit/34899b3) on
Linux, with a demo codeplug (callsigns other than DB2OE are made up).

## Supported radios

| Radio | Firmware file | Status in this edition |
| --- | --- | --- |
| TYT MD-UV380, MD-UV390, Retevis RT3S (with or without GPS) | `openrtx_mduv3x0.bin` | **Tested** on a radio, supported by qRTX |
| TYT MD-380/390, Retevis RT3 (`md3x0`), Baofeng DM-1701 / Retevis RT84 (`dm1701`), TYT MD-9600 (`md9600`), Radioddity GD-77 (`gd77`), Baofeng DM-1801 (`dm1801`), Module17 (`mod17`), Connect Systems CS7000 / CS7000 Plus (`cs7000`, `cs7000p`), Radtel RT-4D (`rt4d`) | `openrtx_<radio>.bin` / `.sgl` / `.dfu` | Built from the same source, **not tested** in this edition, not supported by qRTX. Prefer the [official OpenRTX releases](https://github.com/OpenRTX/OpenRTX/releases) for these. |

qRTX only talks to MD-UV380, MD-UV390 and RT3S radios running this firmware.

## Downloads

Open [Releases](../../releases). There are three kinds:

| Tag | What it is |
| --- | --- |
| `vX.Y.Z` | Stable release, tested on a radio (none yet). |
| `test-<date>-<commit>` (pre-release) | **Firmware**, built automatically after every successful build of the integration branch. Not tested on a radio. The newest 15 are kept. |
| `qrtx-test-<date>-<commit>` (pre-release) | **qRTX** for Linux (AppImage) and Windows (zip), built automatically. The newest 10 are kept. |

A firmware release contains:

| File | Use |
| --- | --- |
| `openrtx_mduv3x0.bin` | Firmware for the MD-UV380 / MD-UV390 / RT3S (TYT update format). **This is the one for your radio.** |
| `openrtx_<radio>.*` | The other builds, see [Supported radios](#supported-radios). |
| `SHA256SUMS` | Checksums. qRTX checks them automatically and refuses a file that does not match. |
| `build-info.json` | Source repository, exact commit, date and build log. |

A qRTX release contains `qRTX-x86_64.AppImage`, `qRTX-linux-x86_64.tar.gz` (AppImage with udev
rules and guide), `qRTX-windows-x64.zip`, `SHA256SUMS` and `build-info.json`.

qRTX finds and downloads new firmware from this repository by itself
(*Radio > Firmware Library... > Download...*), no GitHub account needed.

## Guides

1. [Installing qRTX](docs/install-qrtx.md): Linux and Windows, USB access.
2. [First installation](docs/first-installation.md): coming from the TYT / Retevis firmware.
3. [Updating with qRTX](docs/update-with-qrtx.md): download, check and write firmware.
4. [Bootloader mode](docs/bootloader-mode.md): over USB from qRTX or with the buttons.
5. [Backup and restore](docs/backup-and-restore.md): codeplug, saved channels, full device backup, calibration.
6. [Flashing with radio_tool](docs/flash-with-radio_tool.md): without qRTX, from the command line.
7. [Troubleshooting](docs/troubleshooting.md) and how to report a problem.

**Bootloader mode in one line:** radio off, hold **PTT** and the **button above PTT**, switch on;
the LED blinks red/green and the display stays dark. With this firmware on the radio, qRTX can
also switch it over USB (you confirm with **ENT** on the radio).

## Source code

Every release names its exact source commit in `build-info.json` and in the release notes, and
links the build log. The complete corresponding source code is in the public forks:

| Component | Source of these builds | Upstream |
| --- | --- | --- |
| Firmware | [UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) | [OpenRTX/OpenRTX](https://github.com/OpenRTX/OpenRTX) |
| qRTX | [UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX) | [hmatuschek/qdmr](https://github.com/hmatuschek/qdmr) |

## Credits

This edition only exists because of the work of others. Thank you to:

- **The OpenRTX team**: Niccolò Izzo IU2KIN, Silvano Seva IU2KWO, Federico Amedeo Izzo IU2NUO,
  Frederik Saraci IU2NRO, and all [OpenRTX contributors](https://github.com/OpenRTX/OpenRTX/graphs/contributors)
  (for example Joseph Stephen VK7JS for the voice prompts).
- **Hannes Matuschek, DM3MAT**, author of [qdmr](https://github.com/hmatuschek/qdmr), on which
  qRTX is based, and all qdmr contributors.
- **Wojciech Kaczmarski, SP5WWP**, and the [M17 Project](https://m17project.org) for the open
  M17 protocol.
- **David Rowe, VK5DGR**, and contributors for [Codec 2](https://github.com/drowe67/codec2), the
  voice codec of M17.
- **Travis Goodspeed** and the contributors of [md380tools](https://github.com/travisgoodspeed/md380tools)
  for reverse engineering these radios.
- **Roger Clark** and OpenGD77, which inspired OpenRTX.
- **[radio_tool](https://github.com/v0l/radio_tool)** (v0l and contributors) for the TYT
  firmware format and flash sequence used by qRTX.
- **Pete Batard** for [libwdi](https://github.com/pbatard/libwdi), which installs the WinUSB driver.

## License

Both programs are free software under the **GNU General Public License, version 3 or later**,
and come **without any warranty**; see the GPL for details.

- **Firmware**: OpenRTX, GPL-3.0-or-later, © OpenRTX contributors, plus the changes of this fork.
  It contains parts under other licenses, as listed in the
  [OpenRTX README](https://github.com/OpenRTX/OpenRTX#license) and its `REUSE.toml`/`LICENSES/`:
  Miosix kernel (GPL-2.0-or-later), Codec 2 (LGPL-2.1), minmea (WTFPL), QRCode and qdec (MIT),
  Adafruit fonts (Ubuntu Font Licence 1.0), Pictogrammers icons and CMSIS headers (Apache-2.0),
  STM32 USB driver (MCD-ST Liberty SW License V2), vendor headers (BSD-3-Clause, BSD-3-Clause-Clear).
- **qRTX**: based on qdmr, © 2019-2026 Hannes Matuschek (DM3MAT), GPL-3.0-or-later, plus the
  changes of this fork. The packages bundle Qt 6 (LGPL-3.0), libusb (LGPL-2.1), yaml-cpp (MIT)
  and their dependencies under their own licenses; the Windows package also contains
  `qrtx-usb-driver.exe` (wdi-simple from libwdi, LGPL-3.0, licence text included).
- The firmware file format handling follows [radio_tool](https://github.com/v0l/radio_tool)
  (GPL-3.0).
- **Guides and README in this repository**: GPL-3.0, see [LICENSE](LICENSE).

"OpenRTX", "M17", "TYT", "Retevis" and other names are used only to describe compatibility; this
project is not affiliated with or endorsed by their owners.
