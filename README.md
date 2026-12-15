# OpenRTX Fork by DB2OE: releases for the MD-UV3x0 / RT3S

Ready-to-flash firmware for the **TYT MD-UV380 / MD-UV390 / Retevis RT3S** (with or without
GPS), built automatically from the fork
[UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX). The matching programming
software is **qRTX**, a fork of qdmr: [UnImAtrIXzEr0/qdmr](https://github.com/UnImAtrIXzEr0/qdmr).
qRTX downloads the firmware from this repository by itself, and qRTX itself is published
here as well.

> **This is an unofficial fork build.** It is not made, tested or supported by the
> [OpenRTX project](https://github.com/OpenRTX/OpenRTX) or by the author of
> [qdmr](https://github.com/hmatuschek/qdmr). Please do **not** report problems with these
> builds there: open an issue in this repository instead.
>
> **Amateur radio use only.** This is community firmware, not a product, and comes without any
> warranty. Keep the vendor firmware file of your radio before you start.

## What this edition is about

The fork focuses on **M17 and FM** on the MD-UV3x0: M17 reflector link/unlink and station
destinations from the radio, M17 messages (SMS), callsign and position/distance display,
microphone gain and filter settings, low TX power levels for hotspot use, a reworked menu,
channels saved on the radio ("Device Memory") and USB backup/restore with qRTX.

## Downloads

Open [Releases](../../releases):

| Release | What it is |
| --- | --- |
| `vX.Y.Z` | Tested on a radio. Use these when there is one. |
| `test-<date>-<commit>` (pre-release) | Firmware, built automatically after every successful build of the integration branch. **Not tested on a radio.** Only the newest 15 are kept. |
| `qrtx-test-<date>-<commit>` (pre-release) | qRTX for Linux (AppImage) and Windows (zip), built automatically. Only the newest 10 are kept. See [Installing qRTX](docs/install-qrtx.md). |

Each firmware release contains:

| File | Use |
| --- | --- |
| `openrtx_mduv3x0.bin` | Firmware for the MD-UV380 / MD-UV390 / RT3S (TYT update format). **This is the one for your radio.** |
| `openrtx_<radio>.bin` / `.sgl` / `.dfu` | The same source built for other OpenRTX radios. Not tested in this edition. |
| `SHA256SUMS` | Checksums. qRTX checks them automatically and refuses a file that does not match. |
| `build-info.json` | Source repository, commit, date and build log of this release. |

## Quick start

1. **Install qRTX**: [Installing qRTX](docs/install-qrtx.md).
2. **First time on OpenRTX?** Read [First installation](docs/first-installation.md). It tells
   you what to keep from the vendor firmware first.
3. **Update with qRTX** (recommended): *Radio > Firmware Library... > Download...*, then
   *Write to Radio...*. See [Updating with qRTX](docs/update-with-qrtx.md).
4. **Update without qRTX**: [Flashing with radio_tool](docs/flash-with-radio_tool.md).
5. Back up codeplug, saved channels and calibration: [Backup and restore](docs/backup-and-restore.md).
6. Something went wrong? [Troubleshooting](docs/troubleshooting.md).

## Bootloader mode in one line

With this firmware on the radio, qRTX switches it to bootloader mode over USB (you confirm with
**ENT** on the radio). By hand: radio off, hold **PTT** and the **button above PTT**, switch on;
the LED blinks red/green and the display stays dark. Details: [Bootloader mode](docs/bootloader-mode.md).

## Source and license

* Firmware: [OpenRTX](https://github.com/OpenRTX/OpenRTX), GPL-3.0. Fork with the changes of
  this edition: [UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX).
* qRTX: based on [qdmr](https://github.com/hmatuschek/qdmr) by Hannes Matuschek (DM3MAT),
  GPL-3.0. Fork: [UnImAtrIXzEr0/qdmr](https://github.com/UnImAtrIXzEr0/qdmr).
* Firmware file format and flash sequence follow [radio_tool](https://github.com/v0l/radio_tool)
  (GPL-3.0).

Every release names its exact source commit in `build-info.json`, so you can get the
corresponding source code. The files in this repository are licensed under GPL-3.0, see
[LICENSE](LICENSE).
