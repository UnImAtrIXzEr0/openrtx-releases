# Troubleshooting

**The radio does not appear in bootloader mode.**
Check the cable (data, not charge only), use a USB 2 port or hub if possible, and look for
`0483:df11` with `lsusb` (Linux) or the Device Manager (Windows). Run *USB Access* in qRTX once,
see [Bootloader mode](bootloader-mode.md#usb-access).

**The update stopped in the middle.**
Nothing is lost: the bootloader is never written. Put the radio in bootloader mode with the
buttons and write the same firmware again (or the one marked *Known good* in the qRTX library).

**The radio only starts in bootloader mode.**
That is expected after *Start Bootloader Mode*: the radio waits for a firmware. Write one with
qRTX or radio_tool.

**qRTX cannot find the radio for a backup or codeplug read.**
The radio must be switched on normally (not in bootloader mode) and not transmitting. On Linux,
close other programs using `/dev/ttyACM0` and make sure no stale lock file
`/run/lock/LCK..ttyACM0` from an earlier `sudo` run is left.

**"Cannot load the releases" or "Download failed" in qRTX.**
GitHub allows 60 requests per hour without login. Wait a while and click *Refresh*. A checksum
error means the file was damaged on the way; it is not stored.

**Report a problem**
Open an issue in this repository with the release tag (or *Info > Build* on the radio), your
radio model, what you did and what the radio showed. qRTX can prepare the details:
*Maintenance > Create Test Report*. Please do not report these builds to the original OpenRTX or
qdmr projects.

<p align="center">
  <img src="../assets/qrtx/test-report.png" alt="qRTX test report dialog" width="480">
</p>
