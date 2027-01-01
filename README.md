# OpenRTX Fork by DB2OE: firmware and qRTX for the RT3S and MD-380

Ready-to-use **firmware** for the TYT MD-UV380 / MD-UV390, Retevis RT3S, TYT MD-380 / MD-390 and
Retevis RT3, and **qRTX**, the matching programming software for Linux and Windows. Both are built automatically from the forks
[UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) and
[UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX), and published here together with
the user guides.

<p align="center">
  <img src="assets/openrtx-db2oe-demo.gif" alt="Demo of the firmware: start, menu, channels, M17 receive, destinations, transmit, SMS, echo, settings, info" width="328"><br>
  <sub>Recorded in the OpenRTX emulator (1.0.0-beta.3) with simulated M17 traffic (callsigns other than DB2OE are made up).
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
- [qRTX](#qrtx)
- [Supported radios](#supported-radios)
- [Downloads](#downloads)
- [Guides](#guides)
- [Source code](#source-code)
- [Credits](#credits)
- [License](#license)

## What this edition adds

The fork focuses on **M17 and FM** on the MD-UV380 / MD-UV390 / RT3S and, since
1.0.0-beta.3, the MD-380 / MD-390 / RT3, on top of upstream OpenRTX v0.5.0. This is the short
version for 1.0.0-beta.6. The complete lists, with the test status of
every item, are in the firmware README: [features](https://github.com/UnImAtrIXzEr0/OpenRTX#features-of-this-fork),
[fixes](https://github.com/UnImAtrIXzEr0/OpenRTX#what-was-fixed), [test status](https://github.com/UnImAtrIXzEr0/OpenRTX#test-status-in-detail).
🔧 = built in, but not tested on a radio yet.

**M17**

- M17 through the radio's own baseband chip, with a cleaner signal than the analog path. Measured
  on a test bench; longer voice tests over a hotspot or repeater are still missing.
- No hardware modification needed: tested on an unmodified MD-380, on the RT3S so far only with a
  modified radio.
  An MD-380 that already has the modification needs
  [one setting changed](docs/first-installation.md#md-380--md-390--rt3-with-the-m17-hardware-modification) (untested).
- Reflectors and stations as destinations, link and unlink from the radio.
- Messages (SMS) with templates and a stored inbox, deleted one by one or all at once.
- Callsign, meta text, distance and direction of the station heard, and a stored Last Heard log.
- Microphone gain with soft limiter, voice filter, bass and treble.

**FM**

- Repeater shift in the VFO, by hand or by band plan.
- DTMF with stored sequences, 1750 Hz tone burst 🔧.
- CTCSS tail elimination, and no more gaps on a short tone loss 🔧.
- Microphone gain for 12.5 and 25 kHz channels.

**Radio and operation**

- TX power from 0.1 to 5 W, for example 100 mW next to a hotspot.
- Scan, and up to 64 channels saved on the radio itself (*Device Memory*).
- Starts on the channel used last 🔧.
- Signal meter and squelch in dBm, display dimming, battery display from a measured curve.
- Menu sorted by use; PTT also works while a menu is open.
- The MD-380 / MD-390 / RT3 has the same functions except GPS.
- With [qRTX](#qrtx) over USB, since 1.0.0-beta.4 also on the MD-380 family: codeplug, settings, full
  backup (qRTX cannot write it back yet), firmware update without the key combination.

### What was fixed

The most noticeable problems of OpenRTX v0.5.0 on these radios that are fixed here
([full list](https://github.com/UnImAtrIXzEr0/OpenRTX#what-was-fixed)):

- **M17 transmit:** lost voice frames (clicks), whistling tones from hissing sounds, carrier about
  3 kHz off at the start (now about 1 kHz) and 330 to 380 Hz off afterwards (now within about 25 Hz).
- **M17 receive:** no audio after joining a running transmission when its meta data changes;
  callsign vanished at the end of the over.
- **FM:** wrong levels after using M17 until a restart; far too much deviation on 12.5 kHz channels;
  repeater offset lost when typing the next frequency.
- **Radio:** distorted upper half of the volume knob, lost or late steps of the channel knob, wrong
  signal meter, battery shown about half full when it was nearly empty, long key presses counted
  twice in menus, *Backup & Restore* without function.

| M17 receive | Destinations | SMS |
| :---: | :---: | :---: |
| <img src="assets/04-m17-receive.gif" alt="M17 receive" width="240"> | <img src="assets/05-destinations.gif" alt="M17 destinations" width="240"> | <img src="assets/07-sms.gif" alt="M17 SMS" width="240"> |
| Incoming call with callsign, meta text and distance | Reflectors and stations, link and unlink from the radio | Write, send and read M17 messages |
| **Transmit** | **Message test via ECHO** | **Settings** |
| <img src="assets/06-transmit.gif" alt="M17 transmit" width="240"> | <img src="assets/08-echo.gif" alt="M17 message test via ECHO" width="240"> | <img src="assets/09-settings.gif" alt="Settings menu" width="240"> |
| TX screen with destination, power and frequency; PTT in a menu transmits at once | Test message to ECHO through hotspot or repeater | Display, radio, audio and M17 settings on the radio |

## qRTX

[**qRTX**](https://github.com/UnImAtrIXzEr0/qRTX) is the matching programming software (Linux and Windows): codeplug, M17
reflectors and stations, device settings, backups and firmware updates over USB. It is a separate
project with its own repository, screenshots and guides: see the [qRTX README](https://github.com/UnImAtrIXzEr0/qRTX#readme).
Its ready-to-run packages are published here, next to the firmware (see [Downloads](#downloads)).

## Supported radios

Every firmware release contains builds for all radios that OpenRTX supports, made by the same
automatic build from the same source. The changes of this edition are developed and tested
on the **MD-UV3x0** and the **MD-380**; the other builds get them too, but nobody has tested them on a radio
in this edition.

| Firmware file | Radio | Status in this edition | qRTX |
| --- | --- | --- | --- |
| `openrtx_mduv3x0.bin` | TYT MD-UV380, MD-UV390, Retevis RT3S (with or without GPS) | **Tested** on one RT3S with GPS | yes |
| `openrtx_dm1701.bin` | Baofeng DM-1701, Retevis RT84 | **Experimental**: M17 and FM checked by ear by one tester on one radio, nothing measured; see the [known gaps](../../releases/tag/v1.0.0-beta.6) | yes (untested) |
| `openrtx_md3x0.bin` | TYT MD-380, MD-390, Retevis RT3 | **Tested** on one UHF MD-380 without hardware modification; VHF units, MD-390 and RT3 not tested | yes, new: settings read and a channel written on one MD-380, the rest untested |
| `openrtx_md9600.bin` | TYT MD-9600 | Untested | no |
| `openrtx_gd77.sgl` | Radioddity GD-77 | Untested | no |
| `openrtx_dm1801.sgl` | Baofeng DM-1801 | Untested | no |
| `openrtx_mod17.bin` | M17 Project Module17 | Untested | no |
| `openrtx_cs7000.bin`, `.dfu` | Connect Systems CS7000 | Untested | no |
| `openrtx_cs7000p.bin`, `.dfu` | Connect Systems CS7000 Plus | Untested | no |
| `openrtx_rt4d.bin` | Radtel RT-4D | Untested | no |

For the untested radios, prefer the [official OpenRTX releases](https://github.com/OpenRTX/OpenRTX/releases).
If you try one of them anyway, please tell us how it went in an [issue](../../issues). The
LilyGO T-TWR Plus build of OpenRTX is not published here.

## Downloads

**Current beta: [OpenRTX DB2OE edition 1.0.0-beta.6](../../releases/tag/v1.0.0-beta.6)**, firmware and qRTX in one release.
Read its notes first: they list what was tested and the known gaps.

Open [Releases](../../releases). This repository publishes the firmware **and** the qRTX
packages, so there are these kinds:

| Tag | What it is |
| --- | --- |
| `vX.Y.Z` | Stable release of the **DB2OE edition**, tested on a radio (none yet). Firmware and qRTX in one release, with the same version. |
| `vX.Y.Z-beta.N` (pre-release) | **Beta** of the next version, tested on a radio, firmware and qRTX in one release. Current: [**v1.0.0-beta.6**](../../releases/tag/v1.0.0-beta.6) (the first public beta was beta.2). |
| `test-<date>-<commit>` (pre-release) | **Firmware**, built automatically after every successful build of the integration branch. **Not released, not tested on a radio: do not install unless we ask you to test it.** Its title starts with *UNTESTED*. The newest 15 are kept. |
| `qrtx-test-<date>-<commit>` (pre-release) | **qRTX** for Linux (AppImage) and Windows (zip), built automatically. **Not released: do not install unless we ask you to test it.** Its title starts with *UNTESTED*. The newest 10 are kept. |

The version numbers belong to this fork and its own line (1.0.0, 1.0.0-beta.1, ...). They are
not versions of the official OpenRTX (which is at 0.5) or of qdmr.

**Beta testers wanted.** If you try a beta, please tell us in an [issue](../../issues) whether it
works, also if everything does: radio model and variant, the version from *Info > Build* and
*Help > About* in qRTX, your system, and a few lines on what worked and what did not.

A firmware release contains:

| File | Use |
| --- | --- |
| `openrtx_mduv3x0.bin` | Firmware for the MD-UV380 / MD-UV390 / RT3S (TYT update format). |
| `openrtx_md3x0.bin` | Firmware for the MD-380 / MD-390 / RT3 (TYT update format). |
| `openrtx_<radio>.*` | The other builds, see [Supported radios](#supported-radios). |
| `SHA256SUMS` | Checksums. qRTX checks them automatically and refuses a file that does not match. |
| `build-info.json` | Source repository, exact commit, date and build log. |

A qRTX release contains `qRTX-x86_64.AppImage`, `qRTX-linux-x86_64.tar.gz` (AppImage with udev
rules and guide), `qRTX-windows-x64.zip`, `SHA256SUMS` and `build-info.json`.

qRTX finds and downloads new firmware from this repository by itself
(*Radio > Firmware Library... > Download...*), no GitHub account needed.

## Guides

Firmware:

1. [First installation](docs/first-installation.md): coming from the TYT / Retevis firmware.
2. [Bootloader mode](docs/bootloader-mode.md): over USB from qRTX or with the buttons.
3. [Flashing with radio_tool](docs/flash-with-radio_tool.md): without qRTX, from the command line.
4. [Troubleshooting](docs/troubleshooting.md) and how to report a problem.
5. [Quick reference](docs/quick-reference.md): all keys, shortcuts and settings on the radio.
6. [How releases are made](docs/how-releases-are-made.md): for maintainers, test builds and
   stable releases.

qRTX (in the [qRTX repository](https://github.com/UnImAtrIXzEr0/qRTX)):

1. [Installing qRTX](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/install.md): Linux and Windows, USB access.
   Already installed? [Updating qRTX](https://github.com/UnImAtrIXzEr0/qRTX#updating-qrtx), step by step for Windows and Linux.
2. [Updating the firmware with qRTX](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/firmware-update.md): download, check and write firmware.
3. [Backup and restore](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/backup-and-restore.md): codeplug, saved channels, full device backup, calibration.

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

---

<!-- German version of the text above. Change both together. -->

# Deutsch: OpenRTX-Fork von DB2OE, Firmware und qRTX für RT3S und MD-380

Fertige **Firmware** für TYT MD-UV380 / MD-UV390, Retevis RT3S, TYT MD-380 / MD-390 und Retevis RT3,
und **qRTX**, die passende Programmiersoftware für Linux und Windows. Beide werden automatisch aus den Forks
[UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) und
[UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX) gebaut und hier zusammen mit den
Anleitungen veröffentlicht.

Die Demo oben wurde im Emulator von OpenRTX (1.0.0-beta.3) mit simuliertem M17-Verkehr aufgenommen
(Rufzeichen außer DB2OE sind erfunden). Das ganze Video:
[openrtx-db2oe-demo.mp4](assets/openrtx-db2oe-demo.mp4) (4 Minuten).

> [!IMPORTANT]
> **Inoffizielle Builds eines Forks.** Das sind private Builds von Dennis, DB2OE. Es sind **keine**
> Versionen des [OpenRTX-Projekts](https://github.com/OpenRTX/OpenRTX) oder von
> [qdmr](https://github.com/hmatuschek/qdmr), und diese Projekte unterstützen sie nicht. Bitte melde
> Probleme mit diesen Builds nicht dort, sondern als [Issue in diesem Repository](../../issues).

> [!WARNING]
> **Nur für den Amateurfunk.** Zum Senden brauchst du eine Amateurfunkzulassung. Die Software kommt
> **ohne jede Gewährleistung** (siehe [Lizenz](#lizenz)), du flashst auf eigene Gefahr. Hebe die
> Firmware-Datei des Herstellers auf, bevor du anfängst.

## Inhalt

- [Was diese Ausgabe mitbringt](#was-diese-ausgabe-mitbringt)
- [qRTX, die Programmiersoftware](#qrtx-die-programmiersoftware)
- [Unterstützte Funkgeräte](#unterstützte-funkgeräte)
- [Herunterladen](#herunterladen)
- [Anleitungen](#anleitungen)
- [Quellcode](#quellcode)
- [Danksagung](#danksagung)
- [Lizenz](#lizenz)

## Was diese Ausgabe mitbringt

Der Fork konzentriert sich auf **M17 und FM** auf MD-UV380 / MD-UV390 / RT3S und seit 1.0.0-beta.3 auch
auf MD-380 / MD-390 / RT3, aufbauend auf OpenRTX v0.5.0. Das hier ist die Kurzfassung für 1.0.0-beta.6.
Die vollständigen Listen mit dem Teststand jedes Punkts stehen in der README der Firmware:
[Funktionen](https://github.com/UnImAtrIXzEr0/OpenRTX#funktionen-dieses-forks),
[Behobenes](https://github.com/UnImAtrIXzEr0/OpenRTX#was-behoben-wurde),
[Teststand](https://github.com/UnImAtrIXzEr0/OpenRTX#teststand).
🔧 = eingebaut, aber noch nicht am Funkgerät getestet.

**M17**

- M17 über den eigenen Basisbandchip des Funkgeräts, mit saubererem Signal als über den analogen Weg.
  Am Messplatz gemessen, längere Sprachtests über Hotspot oder Relais fehlen noch.
- Kein Hardware-Umbau nötig: getestet an einem nicht umgebauten MD-380, am RT3S bisher nur mit einem
  umgebauten Gerät.
  Ein bereits umgebautes MD-380 braucht
  [eine geänderte Einstellung](docs/first-installation.md#md-380--md-390--rt3-with-the-m17-hardware-modification) (ungetestet, englisch).
- Reflektoren und Stationen als Ziele, Verbinden und Trennen am Funkgerät.
- Nachrichten (SMS) mit Vorlagen und gespeichertem Eingang, einzeln oder alle auf einmal löschbar.
- Rufzeichen, Meta-Text, Entfernung und Richtung der gehörten Station, dazu eine gespeicherte
  Last-Heard-Liste.
- Mikrofonverstärkung mit weichem Begrenzer, Sprachfilter, Bässe und Höhen.

**FM**

- Relaisablage im VFO, von Hand oder nach Bandplan.
- DTMF mit gespeicherten Folgen, 1750-Hz-Rufton 🔧.
- Unterdrückung des Rauschens am Ende (CTCSS), keine Lücken mehr bei kurzem Tonausfall 🔧.
- Mikrofonverstärkung für Kanäle mit 12,5 und 25 kHz.

**Funkgerät und Bedienung**

- Sendeleistung von 0,1 bis 5 W, zum Beispiel 100 mW neben einem Hotspot.
- Suchlauf und bis zu 64 am Funkgerät gespeicherte Kanäle (*Device Memory*).
- Startet auf dem zuletzt benutzten Kanal 🔧.
- Signalanzeige und Rauschsperre in dBm, Display-Dimmung, Batterieanzeige nach gemessener Kurve.
- Menü nach Häufigkeit sortiert, die PTT funktioniert auch bei offenem Menü.
- MD-380 / MD-390 / RT3 haben dieselben Funktionen außer GPS.
- Mit [qRTX](#qrtx-die-programmiersoftware) über USB, seit 1.0.0-beta.4 auch bei der MD-380-Familie:
  Codeplug, Einstellungen, Vollsicherung (Zurückspielen kann qRTX sie noch nicht), Firmware-Update ohne
  Tastenkombination.

### Behobene Fehler

Die auffälligsten Probleme von OpenRTX v0.5.0 auf diesen Funkgeräten, die hier behoben sind
([vollständige Liste](https://github.com/UnImAtrIXzEr0/OpenRTX#was-behoben-wurde)):

- **M17 senden:** fehlende Sprachrahmen (Knackser), Pfeiftöne durch Zischlaute, Träger am Anfang etwa
  3 kHz daneben (jetzt etwa 1 kHz) und danach 330 bis 380 Hz daneben (jetzt innerhalb von etwa 25 Hz).
- **M17 empfangen:** kein Ton beim Einstieg in eine laufende Aussendung, wenn sich deren Meta-Daten
  ändern; das Rufzeichen verschwand am Ende des Durchgangs.
- **FM:** falsche Pegel nach M17-Betrieb bis zum Neustart; viel zu großer Hub auf 12,5-kHz-Kanälen;
  Relaisablage ging beim Eintippen der nächsten Frequenz verloren.
- **Funkgerät:** verzerrte obere Hälfte des Lautstärkeknopfs, verlorene oder verspätete Rasten des
  Kanalknopfs, falsche Signalanzeige, Batterie als halb voll angezeigt, obwohl sie fast leer war,
  doppelt gezählte lange Tastendrücke im Menü, *Backup & Restore* ohne Funktion.

Die Animationen oben zeigen M17-Empfang, Ziele, SMS, Senden, den Nachrichtentest über ECHO und die
Einstellungen.

## qRTX, die Programmiersoftware

[**qRTX**](https://github.com/UnImAtrIXzEr0/qRTX) ist die passende Programmiersoftware (Linux und
Windows): Codeplug, M17-Reflektoren und Stationen, Geräteeinstellungen, Sicherungen und
Firmware-Updates über USB. Es ist ein eigenes Projekt mit eigenem Repository, Bildern und
Anleitungen: siehe die [README von qRTX](https://github.com/UnImAtrIXzEr0/qRTX#deutsch-qrtx). Die
fertigen Pakete werden hier neben der Firmware veröffentlicht (siehe [Herunterladen](#herunterladen)).

## Unterstützte Funkgeräte

Jedes Firmware-Release enthält Builds für alle Funkgeräte, die OpenRTX unterstützt, aus demselben
automatischen Build und demselben Quellcode. Entwickelt und getestet werden die Änderungen dieser
Ausgabe auf **MD-UV3x0** und **MD-380**. Die anderen Builds bekommen sie ebenfalls, aber niemand hat sie
in dieser Ausgabe an einem Funkgerät getestet.

| Firmware-Datei | Funkgerät | Stand in dieser Ausgabe | qRTX |
| --- | --- | --- | --- |
| `openrtx_mduv3x0.bin` | TYT MD-UV380, MD-UV390, Retevis RT3S (mit oder ohne GPS) | **Getestet** an einem RT3S mit GPS | ja |
| `openrtx_dm1701.bin` | Baofeng DM-1701, Retevis RT84 | **Experimentell**: M17 und FM von einem Tester an einem Gerät nach Gehör geprüft, nichts gemessen, siehe die [bekannten Lücken](../../releases/tag/v1.0.0-beta.6) | ja (ungetestet) |
| `openrtx_md3x0.bin` | TYT MD-380, MD-390, Retevis RT3 | **Getestet** an einem UHF-MD-380 ohne Hardware-Umbau; VHF-Geräte, MD-390 und RT3 nicht getestet | ja, neu: an einem MD-380 Einstellungen gelesen und einen Kanal geschrieben, der Rest ungetestet |
| `openrtx_md9600.bin` | TYT MD-9600 | Ungetestet | nein |
| `openrtx_gd77.sgl` | Radioddity GD-77 | Ungetestet | nein |
| `openrtx_dm1801.sgl` | Baofeng DM-1801 | Ungetestet | nein |
| `openrtx_mod17.bin` | M17 Project Module17 | Ungetestet | nein |
| `openrtx_cs7000.bin`, `.dfu` | Connect Systems CS7000 | Ungetestet | nein |
| `openrtx_cs7000p.bin`, `.dfu` | Connect Systems CS7000 Plus | Ungetestet | nein |
| `openrtx_rt4d.bin` | Radtel RT-4D | Ungetestet | nein |

Für die ungetesteten Geräte nimm besser die
[offiziellen OpenRTX-Versionen](https://github.com/OpenRTX/OpenRTX/releases). Wenn du trotzdem eines
ausprobierst, schreib uns bitte in einem [Issue](../../issues), wie es lief. Der Build für das
LilyGO T-TWR Plus wird hier nicht veröffentlicht.

## Herunterladen

**Aktuelle Beta: [OpenRTX DB2OE edition 1.0.0-beta.6](../../releases/tag/v1.0.0-beta.6)**, Firmware und
qRTX in einem Release. Lies zuerst die Hinweise dazu: Dort steht, was getestet wurde und was bekannt
fehlt.

Öffne [Releases](../../releases). Dieses Repository veröffentlicht die Firmware **und** die Pakete von
qRTX, deshalb gibt es diese Arten:

| Tag | Was es ist |
| --- | --- |
| `vX.Y.Z` | Stabile Version der **DB2OE Edition**, am Funkgerät getestet (noch keine). Firmware und qRTX in einem Release mit gleicher Version. |
| `vX.Y.Z-beta.N` (Vorabversion) | **Beta** der nächsten Version, am Funkgerät getestet, Firmware und qRTX in einem Release. Aktuell: [**v1.0.0-beta.6**](../../releases/tag/v1.0.0-beta.6) (die erste öffentliche Beta war beta.2). |
| `test-<Datum>-<Commit>` (Vorabversion) | **Firmware**, nach jedem erfolgreichen Build des Integrationszweigs automatisch gebaut. **Nicht freigegeben, nicht am Funkgerät getestet: bitte nur installieren, wenn wir dich zum Testen bitten.** Der Titel beginnt mit *UNTESTED*. Die neuesten 15 bleiben erhalten. |
| `qrtx-test-<Datum>-<Commit>` (Vorabversion) | **qRTX** für Linux (AppImage) und Windows (zip), automatisch gebaut. **Nicht freigegeben: bitte nur installieren, wenn wir dich zum Testen bitten.** Der Titel beginnt mit *UNTESTED*. Die neuesten 10 bleiben erhalten. |

Die Versionsnummern gehören zu diesem Fork und seiner eigenen Reihe (1.0.0, 1.0.0-beta.1, ...). Es sind
keine Versionen des offiziellen OpenRTX (dort 0.5) oder von qdmr.

**Beta-Tester gesucht.** Wenn du eine Beta ausprobierst, schreib uns bitte in einem
[Issue](../../issues), ob sie funktioniert, auch wenn alles klappt: Modell und Ausführung des
Funkgeräts, die Version aus *Info > Build* und *Help > About* in qRTX, dein System und ein paar Zeilen
dazu, was ging und was nicht.

Ein Firmware-Release enthält:

| Datei | Zweck |
| --- | --- |
| `openrtx_mduv3x0.bin` | Firmware für MD-UV380 / MD-UV390 / RT3S (Update-Format von TYT). |
| `openrtx_md3x0.bin` | Firmware für MD-380 / MD-390 / RT3 (Update-Format von TYT). |
| `openrtx_<Gerät>.*` | Die übrigen Builds, siehe [Unterstützte Funkgeräte](#unterstützte-funkgeräte). |
| `SHA256SUMS` | Prüfsummen. qRTX prüft sie automatisch und lehnt eine Datei ab, die nicht passt. |
| `build-info.json` | Quell-Repository, genauer Commit, Datum und Build-Protokoll. |

Ein qRTX-Release enthält `qRTX-x86_64.AppImage`, `qRTX-linux-x86_64.tar.gz` (AppImage mit udev-Regeln
und Anleitung), `qRTX-windows-x64.zip`, `SHA256SUMS` und `build-info.json`.

qRTX findet und lädt neue Firmware selbst aus diesem Repository
(*Radio > Firmware Library... > Download...*), ein GitHub-Konto ist nicht nötig.

## Anleitungen

Die Anleitungen sind auf Englisch. Firmware:

1. [Erstinstallation](docs/first-installation.md): Umstieg von der Firmware von TYT / Retevis.
2. [Bootloader-Modus](docs/bootloader-mode.md): über USB aus qRTX oder mit den Tasten.
3. [Flashen mit radio_tool](docs/flash-with-radio_tool.md): ohne qRTX, auf der Kommandozeile.
4. [Fehlersuche](docs/troubleshooting.md) und wie du ein Problem meldest.
5. [Kurzreferenz](docs/quick-reference.md): alle Tasten, Kurzbefehle und Einstellungen am Funkgerät.
6. [Wie Releases entstehen](docs/how-releases-are-made.md): für Betreuer, Test-Builds und stabile
   Versionen.

qRTX (im [Repository von qRTX](https://github.com/UnImAtrIXzEr0/qRTX)):

1. [qRTX installieren](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/install.md): Linux und
   Windows, USB-Zugriff. Schon installiert?
   [qRTX aktualisieren](https://github.com/UnImAtrIXzEr0/qRTX#qrtx-aktualisieren), Schritt für Schritt
   für Windows und Linux, auf Deutsch.
2. [Firmware mit qRTX aktualisieren](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/firmware-update.md):
   herunterladen, prüfen und schreiben.
3. [Sichern und Wiederherstellen](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/backup-and-restore.md):
   Codeplug, gespeicherte Kanäle, Vollsicherung, Kalibrierung.

**Der Bootloader-Modus in einem Satz:** Funkgerät aus, **PTT** und die **Taste über der PTT** halten,
einschalten. Die LED blinkt rot/grün, das Display bleibt dunkel. Läuft diese Firmware schon, kann qRTX
auch über USB umschalten (du bestätigst mit **ENT** am Funkgerät).

## Quellcode

Jedes Release nennt seinen genauen Quell-Commit in `build-info.json` und in den Hinweisen und verlinkt
das Build-Protokoll. Der vollständige zugehörige Quellcode steht in den öffentlichen Forks:

| Teil | Quelle dieser Builds | Ursprung |
| --- | --- | --- |
| Firmware | [UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) | [OpenRTX/OpenRTX](https://github.com/OpenRTX/OpenRTX) |
| qRTX | [UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX) | [hmatuschek/qdmr](https://github.com/hmatuschek/qdmr) |

## Danksagung

Diese Ausgabe gibt es nur dank der Arbeit anderer. Danke an:

- **Das OpenRTX-Team**: Niccolò Izzo IU2KIN, Silvano Seva IU2KWO, Federico Amedeo Izzo IU2NUO,
  Frederik Saraci IU2NRO, und alle
  [Mitwirkenden an OpenRTX](https://github.com/OpenRTX/OpenRTX/graphs/contributors) (zum Beispiel
  Joseph Stephen VK7JS für die Sprachansagen).
- **Hannes Matuschek, DM3MAT**, Autor von [qdmr](https://github.com/hmatuschek/qdmr), auf dem qRTX
  beruht, und alle Mitwirkenden an qdmr.
- **Wojciech Kaczmarski, SP5WWP**, und das [M17 Project](https://m17project.org) für das offene
  M17-Protokoll.
- **David Rowe, VK5DGR**, und Mitwirkende für [Codec 2](https://github.com/drowe67/codec2), den
  Sprachcodec von M17.
- **Travis Goodspeed** und die Mitwirkenden an
  [md380tools](https://github.com/travisgoodspeed/md380tools) für das Reverse Engineering dieser
  Funkgeräte.
- **Roger Clark** und OpenGD77, das OpenRTX inspiriert hat.
- **[radio_tool](https://github.com/v0l/radio_tool)** (v0l und Mitwirkende) für das Firmware-Format von
  TYT und den Ablauf beim Flashen, den qRTX nutzt.
- **Pete Batard** für [libwdi](https://github.com/pbatard/libwdi), das den WinUSB-Treiber installiert.

## Lizenz

Beide Programme sind freie Software unter der **GNU General Public License, Version 3 oder später**, und
kommen **ohne jede Gewährleistung**. Die README und die Anleitungen in diesem Repository stehen unter
GPL-3.0, siehe [LICENSE](LICENSE). Welche Teile unter anderen Lizenzen stehen, listet der englische Text
oben unter [License](#license) auf. Er ist maßgeblich.

„OpenRTX“, „M17“, „TYT“, „Retevis“ und andere Namen dienen nur dazu, die Kompatibilität zu
beschreiben. Dieses Projekt ist nicht mit den Inhabern verbunden und wird nicht von ihnen unterstützt.
