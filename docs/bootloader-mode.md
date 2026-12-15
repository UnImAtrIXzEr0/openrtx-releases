# Bootloader mode

Firmware is written in bootloader mode. The TYT bootloader lives in a part of the
microcontroller that is never overwritten, so you can always get back here, even after a failed
update.

## From qRTX (radio running this firmware)

In *Radio > Firmware Library...* click *Start Bootloader Mode* (or let *Write to Radio...* do it
with *Switch Automatically*). The radio shows *Start update mode?*: press **ENT** to confirm,
**ESC** to cancel.

The radio then erases the start of its firmware and stays in bootloader mode, also after
switching it off and on, until a firmware is written. Codeplug, settings, calibration and the
bootloader are not touched. Older builds of this firmware cannot do this yet; use the buttons.

## With the buttons (always works)

1. Switch the radio off.
2. Hold **PTT** and the **side button directly above PTT**.
3. Switch the radio on with the volume knob, keep both buttons held for about two seconds.
4. The LED blinks **red and green**, the display stays dark.
5. Connect the programming cable. The radio now appears as USB device `0483:df11`
   ("STM Device in DFU Mode").

To leave bootloader mode started with the buttons without flashing, switch the radio off and on
again.

## USB access

qRTX sets this up itself: *USB Access* on the start page (menu *Set Up USB Access...*).

* **Linux:** qRTX installs `/etc/udev/rules.d/70-qrtx.rules` (asks for your password once) so
  that normal users can use the radio and the bootloader. Without qRTX, create a rule file with

  ```
  SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", MODE="0666"
  ```

  then run `sudo udevadm control --reload` and plug the cable in again. Check with `lsusb`.
* **Windows:** the bootloader needs the WinUSB driver once. qRTX installs it (asks for
  administrator rights). Without qRTX: [Zadig](https://zadig.akeo.ie/), *Options > List All
  Devices*, select "STM32 BOOTLOADER" / "STM Device in DFU Mode" (`0483 DF11`), choose
  **WinUSB**, *Install Driver*.

This only concerns bootloader mode. The normal USB port of the radio (codeplug, backup) uses the
standard serial driver.
