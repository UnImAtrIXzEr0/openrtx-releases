# M17 hotspot: modem firmware and MMDVMHost patch (MMDVM_HS_Dual_Hat, WPSD)

Two changes for an M17 hotspot, found while testing this firmware on a Retevis RT3S. They help
any M17 radio, not only this edition. Files: [`hotspot/`](../hotspot/).

| Part | What it changes | Measured effect | Kind |
| --- | --- | --- | --- |
| Modem firmware (MMDVM_HS, ADF7021) | M17 slicer threshold 59 → 71, 4FSK AFC on, linear AGC | M17 receive BER 3.6-4.9 % → 0.1-0.5 % | lasting fix |
| MMDVMHost (WPSD) | Reflector traffic on RF keeps the original sender as Extended Callsign Data | Radio shows the real sender, hotspot as relay | **interim**, see [below](#status-of-the-mmdvmhost-patch) |

> [!WARNING]
> Tested on **one** hotspot: MMDVM_HS_Dual_Hat (14.7456 MHz TCXO, non-N ADF7021) on a Raspberry
> Pi with WPSD. The firmware image is **only** for that board. Other boards need their own build
> (see [Build it yourself](#build-it-yourself)). Use at your own risk; amateur radio use only.

## 1. Modem firmware: M17 slicer threshold and AFC

**Problem.** M17 voice through the hotspot had a constant 3-5 % bit error rate (BER) in the
MMDVMHost log, even at -50 to -60 dBm, and the codec 2 audio in the echo was full of chirps.
The transmitter was clean (decoded error-free with an SDR, deviation and symbol rate within the
spec). DMR through the same hotspot: 0.5-1 %.

**Cause.** In `ADF7021.h` the 4FSK slicer threshold for M17 is fixed at
`ADF7021_SLICER_TH_M17 = 59`, marked `// Test` in the source. Scaled from the values of the other
4FSK modes, about 70-76 would be expected (estimate); 71 measured best. The 4FSK AFC of the
ADF7021 exists but is off by default (`ADF7021_ENABLE_4FSK_AFC`, "experimental").

**Measured** (M17 echo from an RT3S, BER from the MMDVMHost log at the end of each over):

| Build | M17 BER | Level |
| --- | --- | --- |
| Original threshold 59 | 3.6-4.9 % | about -60 dBm |
| Threshold 65 / 77 | 2.0-2.3 % / 2.4-2.7 % | about -60 dBm |
| Threshold 71 | 1.5-1.8 % | -51 to -62 dBm |
| Threshold 71 + AFC | 0.1-0.5 % | -66 to -69 dBm |
| Threshold 71 + AFC + linear AGC | 0.2 % | -66 to -68 dBm |
| Same, packet build below | 0.8-1.5 % | -70 to -77 dBm (weaker) |

DMR with threshold 71: 1.0 % at -73 dBm. Not tested yet: very weak signals (around -90 dBm) and
DMR with AFC on.

**The image** [`mmdvm_hs_dual_hat_m17pkt71afclin.bin`](../hotspot/mmdvm_hs_dual_hat_m17pkt71afclin.bin)
is built from [juribeparada/MMDVM_HS](https://github.com/juribeparada/MMDVM_HS) commit `183a03f`
(23 Nov 2026, it has the M17 packet sync needed for M17 SMS), `configs/MMDVM_HS_Dual_Hat.h`,
plus [`m17pkt71afclin-ADF7021.patch`](../hotspot/m17pkt71afclin-ADF7021.patch) (threshold 71,
AFC on; linear AGC is already the default in that config). It reports itself as
`MMDVM_HS_Dual_Hat-v1.6.0 20210919 ... GitID #183a03f`.

### Flash it (WPSD)

1. Copy the `.bin` and [`flash_dualhat.sh`](../hotspot/flash_dualhat.sh) to the Pi, e.g. to
   `~/hotspot-fw/`, and check them against [`SHA256SUMS`](../hotspot/SHA256SUMS):
   `sha256sum -c SHA256SUMS --ignore-missing`
2. `sudo apt-get install -y stm32flash` (if missing; run `rpi-rw` first on a read-only image).
3. `sudo ./flash_dualhat.sh mmdvm_hs_dual_hat_m17pkt71afclin.bin`
   The script stops the WPSD watchdogs and MMDVMHost, flashes over `/dev/ttyAMA0` (reset/boot0 on
   GPIO 20/21, like the MMDVM_HS Makefile target `mmdvm_hs_dual_hat`), starts everything again
   and prints the new version line.
4. Check the BER after an echo over:
   `grep "M17, received RF end" /var/log/pi-star/MMDVM-$(date -u +%F).log | tail`

**Rollback:** run the modem firmware update of WPSD. Note that a WPSD modem update also
**overwrites** this image; flash it again afterwards.

### Build it yourself

For another MMDVM_HS board, change the same two lines in `ADF7021.h` (the patch) and build with
the config of your board (`make` with arm-none-eabi-gcc, see the MMDVM_HS `BUILD.md`). There are
two sets of slicer values (N_VER and non-N_VER); only the non-N_VER value was measured.

## 2. MMDVMHost patch: show the real sender of reflector traffic

**Problem.** When MMDVMHost sends M17 reflector traffic on RF, it puts the hotspot callsign into
the source field and adds no Extended Callsign Data, so radios only ever show the hotspot.

**Change.** [`mmdvmhost-m17-source-callsign.patch`](../hotspot/mmdvmhost-m17-source-callsign.patch)
against [M17-Project/MMDVMHost](https://github.com/M17-Project/MMDVMHost) branch `v1.0` (the
source of the WPSD binaries) adds Extended Callsign Data to network traffic: field 1 = original
sender, field 2 = reflector, as the current M17 specification (2.2.0, table "Extended Callsign
Data Encoding", row "Reflector Traffic") describes. If the sender's stream carries META text or
GPS, both are sent in turn, one LSF cycle (6 frames) each. Encrypted streams are not touched.
Radios that read Extended Callsign Data (OpenRTX, for example) then show "FROM sender via
hotspot"; others see the hotspot as before.

### Install it (WPSD)

[`m17-srccall.sh`](../hotspot/m17-srccall.sh) builds the patched MMDVMHost on the Pi (same
display support as the WPSD build), installs it and keeps it in place after WPSD updates (a
systemd path unit puts it back and saves the update's binary in `/opt/m17-srccall/backup`).

```
sudo bash m17-srccall.sh install     # build and install (a few minutes)
sudo bash m17-srccall.sh status      # what is running
sudo bash m17-srccall.sh uninstall   # back to the WPSD binary
```

### Status of the MMDVMHost patch

This is an **interim** solution. The patch was proposed upstream
([M17-Project/MMDVMHost#47](https://github.com/M17-Project/MMDVMHost/pull/47)) and not merged,
because the M17 project plans to change the roles: in the 3.0 draft of the specification the
source field always stays the originator, and the extended callsign fields name the relay. Once
MMDVMHost and the gateway follow that, uninstall this patch. As of 20 Dec 2026 the released
specification (2.2.0) and MMDVMHost `v1.0` are unchanged, so the patch still applies and matches
the released spec.

## Credits and licenses

- MMDVM_HS: Andy Uribe CA6JAU, Jonathan Naylor G4KLX and contributors; GPL-2.0-or-later. The
  image is built from the public source named above plus the patch in this folder.
- MMDVMHost: Jonathan Naylor G4KLX and contributors, M17 branch by the M17 Project; GPL-2.0.
  The patch is under the same license.
- WPSD by Chip Cuccio W0CHP and contributors.
- `flash_dualhat.sh` and `m17-srccall.sh`: DB2OE, GPL-2.0-or-later.
