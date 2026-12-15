# Flashing with radio_tool

[radio_tool](https://github.com/v0l/radio_tool) writes firmware to TYT radios from the command
line (Linux, macOS, Windows).

1. Download `openrtx_mduv3x0.bin` and `SHA256SUMS` from a [release](../../../releases) into one
   folder and check the file:

   ```
   sha256sum -c --ignore-missing SHA256SUMS
   ```

2. Put the radio in [bootloader mode](bootloader-mode.md) and connect it.
3. List the radios and flash:

   ```
   radio_tool -l
   radio_tool -d 0 -f -i openrtx_mduv3x0.bin
   ```

4. When radio_tool is done, switch the radio off and on again.

Linux, all steps for one release:

```
mkdir -p ~/rt3s-firmware && cd ~/rt3s-firmware
TAG=test-YYYYMMDD-HHMM-xxxxxxxx    # from the releases page
URL=https://github.com/UnImAtrIXzEr0/openrtx-releases/releases/download/$TAG
wget -N $URL/openrtx_mduv3x0.bin $URL/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS && radio_tool -d 0 -f -i openrtx_mduv3x0.bin
```

The newest release, without looking up the tag:

```
curl -s "https://api.github.com/repos/UnImAtrIXzEr0/openrtx-releases/releases?per_page=1" \
  | grep -o 'https://[^"]*/download/[^"]*/\(openrtx_mduv3x0.bin\|SHA256SUMS\)' | xargs -n1 wget -N
```
