# First installation (coming from TYT / Retevis firmware)

## Before you start

1. **Save your codeplug** with the vendor CPS (or qdmr/dmrconf), if you want to keep it.
2. **Keep the vendor firmware file** (download it from TYT or Retevis for your exact model). The
   firmware that is on the radio now can **not** be read out, so this file is the only way back
   to the vendor firmware.
3. Calibration stays in the radio: it lives in the external flash, which a firmware update does
   not touch. Once OpenRTX runs, qRTX can save it (see [Backup and restore](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/backup-and-restore.md)).
4. [Install qRTX](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/install.md) and run *USB Access* once (Linux: udev rules, Windows: WinUSB driver for the
   bootloader). See [Bootloader mode](bootloader-mode.md#usb-access).

## Install

Either with qRTX ([Updating with qRTX](https://github.com/UnImAtrIXzEr0/qRTX/blob/main/doc/guide/firmware-update.md)): *Download...*, then
*Write to Radio...*, or with radio_tool ([Flashing with radio_tool](flash-with-radio_tool.md)).

Coming from the vendor firmware, qRTX cannot switch the radio to bootloader mode itself and
cannot save the firmware that is on it. It says so and asks you to continue without a backup and
to start [bootloader mode](bootloader-mode.md) with the buttons. That is expected the first time.

Use `openrtx_mduv3x0.bin` for the MD-UV380, MD-UV390 and RT3S (with or without GPS), and
`openrtx_md3x0.bin` for the MD-380, MD-390 and RT3. Writing over the original firmware of an MD-380
with qRTX (from 1.0.0-beta.4 on) has not been tested yet.

## Right after the first start

1. Switch the radio on normally, connect it and run *Radio > Full Device Backup...* in qRTX.
   This saves the complete external flash and the calibration. Keep these files safe.
2. Read the codeplug with qRTX (*Radio > Read from Radio*), edit it (channels, M17 reflectors and
   stations, ...) and write it back.

## Going back to the vendor firmware

Put the radio in bootloader mode and write the vendor firmware file, either with qRTX
(*Firmware Library > Import File...*, then *Write to Radio...*) or with the vendor update tool.
qRTX warns that this is not an OpenRTX firmware; only write a file made for exactly your model.
