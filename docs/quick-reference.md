# Quick reference: keys and settings

All keys and settings of the firmware at a glance, for the **MD-UV380 / MD-UV390 / RT3S** and the
**MD-380 / MD-390 / RT3**. Derived from the source code of
1.0.0-beta.6: older versions differ in some places, most of all in the microphone settings.

🔧 = built in, not reported as tested on a radio yet.

## Controls

| Name used here | Control |
| --- | --- |
| **green / red** | menu, OK / back, cancel |
| **▲ ▼** | arrow keys |
| **knob** | channel knob on top |
| **MACRO** | macro key: lower side button (below PTT, marked "M"; "MONI" in the OpenRTX source) |
| **F1** | upper side button (above PTT) |

"Long" means holding the key for at least 0.7 seconds.

## Keys on the main screen

| Key | Function |
| --- | --- |
| green | open the menu |
| red | switch between VFO and channels |
| ▲ ▼ or knob | change frequency (VFO) or channel |
| digits (VFO only) | enter a frequency, RX first, then TX. Green confirms, ▲ ▼ switches between RX and TX |
| `*` short | start the scan; any key or PTT ends it |
| `*` long | open Save Channel (save the channel on the radio) |
| any key in standby | only wakes the display (except MACRO) |

**FM only**

| Key | Function |
| --- | --- |
| hold F1 | open the squelch (monitor) 🔧 |
| PTT, then hold F1 | 1750 Hz tone burst 🔧 |
| hold `#`, then PTT | 1750 Hz tone burst 🔧 |
| PTT + digits, `*`, `#` | DTMF; green = A, ▲ = B, ▼ = C, red = D |
| PTT + MACRO + 1 to 4 | send a stored DTMF sequence |

**M17 only**

| Key | Function |
| --- | --- |
| `#` | enter the destination callsign. Green confirms, `#` again sets the destination to everyone |
| F1 + knob | step through the destinations: everyone, reflectors, UNLINK, INFO, ECHO 🔧 |
| red or F1 | put the display of the station heard aside |
| green on a new message | open the message; any other key closes the notice |

## Macro menu (hold MACRO)

Hold MACRO briefly and the menu stays open while you press it. Hold it long and the menu latches; it
closes with the next press of MACRO or with PTT (latching can be turned off with
*Sound & Keys > Macro Latch*).

| Key | FM | M17 |
| :---: | --- | --- |
| 1 | CTCSS: off, RX, TX, TX+RX | UNLINK: disconnect the reflector |
| 2 | next lower CTCSS tone | INFO: ask for the status |
| 3 | next higher CTCSS tone | ECHO: echo test |
| 4 | bandwidth 12.5 / 25 kHz | back to the previous destination |
| 5 | switch FM / M17 | switch FM / M17 |
| 6 | next higher TX power | same |
| 7 / 8 | display darker / brighter | same |
| 9 | key lock on / off | same |
| ▲ ▼ or knob | squelch tighter / looser | no effect on M17 |

UNLINK, INFO and ECHO apply to the next transmission only, then the old destination returns. A
reflector as destination also applies to one transmission, then the destination is everyone (ALL)
again, unless *M17 > Refl. Dest* is set to Keep. On the MD-380 the squelch follows the position of the
knob.

## Keys in the menus

| Key | Function |
| --- | --- |
| ▲ ▼ | select a line |
| knob | change the value in `< >` at once; in lists without values, select a line |
| green | open, or start text input |
| red | back, the line that was open stays selected |
| PTT | close the menu and transmit at once (not on the Test Page) |

**Text input:** press keys repeatedly as on an old mobile phone, ▲ or ▼ deletes the last character,
green saves, red discards. `0` = space, `*` = hyphen and slash.

**Sending a message:** type the text, green opens the actions, green again sends. Template and
recipient can be chosen there too.

**Deleting messages:** green on an open message offers *Delete*. *Delete all* is the last line of the list,
▲ on the first line gets there at once. It asks first and shows how many messages are unread. A message
that arrives meanwhile is kept. qRTX can delete them on the radio too.

**Keys in lists**

| List | Key | Function |
| --- | --- | --- |
| Last Heard | green short / long | details with date and time, there green again: set as destination (M17 only) / save under *Stations* |
| Last Heard | `#` | details on / off |
| Destinations | `#` short / long | switch Reflectors / Stations / delete a saved station |
| Save Channel | `#` long | clear the slot |

## Main menu

Entries without effect in the current mode are hidden here and in *Channel Setup*. *Settings* shows
everything in both modes, so you can change FM settings in M17 and the other way round.

| Entry | Function |
| --- | --- |
| Channel Setup | settings of the current channel or VFO |
| Destinations (M17) | choose the destination: reflectors and stations |
| Messages (M17) | read, write, answer and delete messages |
| Last Heard | M17 stations heard, also shown in FM, kept after switching off |
| Channels | channels of the selected bank. *All channels* also lists those saved on the radio, as `M05 name` for slot 5 |
| Memory Banks | select a channel bank, also *Device Memory* |
| Scan | scan the bank, or the amateur band in the VFO. *All channels* includes those saved on the radio |
| Save Channel | save the current setup in one of 64 slots on the radio |
| GPS | position and satellites (only with a GPS module) |
| Settings | radio settings, see below |
| Info | version, hardware data, Test Page, About |

### Channel Setup

| Entry | Values | Function |
| --- | --- | --- |
| Mode | FM, M17 | operating mode |
| Power | 0.1 / 0.2 / 0.5 / 1 / 2.5 / 5 W | transmit power |
| Squelch (FM) | OFF, -124 to -55 dBm | level at which the squelch opens |
| Offset | in kHz | repeater shift, `#` or `*` changes the sign. Grey in the VFO while *Auto Shift* is on |
| Reverse | On, Off | swap RX and TX frequency |
| CTCSS (FM) | OFF, TX, RX, TX+RX | send the tone, check it, or both |
| RX Tone / TX Tone (FM) | 67.0 to 254.1 Hz | separate CTCSS tones for receive and transmit |
| Bandwidth (FM) | 12.5 / 25 kHz | narrow or wide FM |
| CAN (M17) | 0 to 15 | channel access number, similar to the DMR colour code |

On channels saved on the radio (*Device Memory*, also in *All channels*), changes are saved when you leave the menu, except Reverse.

## Settings

"Default" is the value after *Default Settings*.

### Display

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| Brightness | 5 to 100 | 100 | brightness |
| Standby Level | Off, 5 to 100 | Off | brightness in standby |
| Standby Timer | OFF, 5 s to 1 h | 30 s | time until standby |
| Standby LED | On, Off | On | green flash when idle |
| Battery | Percent, Icon, Icon + No. | Percent | battery display |

### Radio

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| Step | 1 to 100 kHz | 12.5 kHz | step in the VFO and for the scan |
| Auto Shift | R1 EU, R2 US, R3 VK, OFF | R1 EU | repeater shift in the VFO from the band plan |
| TX Timeout | OFF, 30 s to 15 min | 3 min | ends transmissions that are too long |

### Audio > Microphone

(FM) or (M17) after a name is the mode in which the setting has an effect.
The gains are relative to the default of the radio: **0 dB is the default**. `(Std)` marks the default
of the compressor.

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| Gain NFM (FM) | -6 to +6 dB (MD-380: up to +1) | 0 dB | microphone level at 12.5 kHz |
| Gain FM (FM) | -6 to +6 dB (MD-380: up to +3) | 0 dB | microphone level at 25 kHz |
| Gain M17 (M17) | -6 to +6 dB | 0 dB | microphone level in M17 |
| Filter M17 (M17) | On, Off | Off | voice filter, 150 Hz to 3.2 kHz |
| Bass / Treble M17 (M17) | -6 to +6 dB | 0 dB | tone when transmitting |
| Pre-emph (FM) | On, Off | On | treble boost when transmitting, On is normal |
| Compressor (FM) | On, Off | Off | raises quiet speech |
| Comp Point (FM) | 0 to 15 | 11 | operating point of the compressor, for experiments. Shown while the compressor is on |
| Mic AGC (FM) | On, Off | Off | automatic microphone level, not on the MD-380 |
| AGC Level (FM) | 1 to 8 | 4 | target level of the Mic AGC, not on the MD-380. Shown while the Mic AGC is on |

**After an update from 1.0.0-beta.4 or older** the radio keeps its stored gains, so they are no longer
at 0 dB. On the RT3S / MD-UV3x0, FM then sounds quieter than before: set *Gain NFM* and *Gain FM* to
0 dB once. In qRTX, *Read from Radio*, *Set to Defaults* in the Microphone card (shown only after
reading) and *Write to Radio* do the same for all microphone settings.

### Audio > Speaker

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| Level M17 (M17) | 0 to +15 dB | 0 dB | louder M17 receive audio |
| Bass / Treble M17 (M17) | -6 to +6 dB | 0 dB | tone when receiving |
| De-emph (FM) | On, Off | On | normal treble cut when receiving, not on the MD-380 |

### M17

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| Callsign | text | N0CALL | **your own callsign, set this first** |
| Locator | e.g. JO31AA | empty | your own location |
| Send Locator | On, Off | Off | send the location without GPS |
| Meta Text | up to 52 characters | empty | text sent along with your voice |
| CAN RX Check | On, Off | Off | hear only stations with the same CAN |
| Refl. Dest | 1 Over, Keep | 1 Over | after one transmission to a reflector, go back to everyone (ALL) or keep the reflector |

### More

| Entry | Values | Default | Function |
| --- | --- | --- | --- |
| FM > Tail Elim. (FM) | Off, 120, 180, 240 | Off | with CTCSS, removes the noise at the end of an over (phase shift in degrees) |
| FM > DTMF Mem 1 to 4 (FM) | up to 16 characters | empty | DTMF sequences. ▲ = A to D, ▼ = delete. Also in qRTX, *Device Settings* |
| GPS > GPS Enabled | On, Off | Off | turn GPS on |
| GPS > GPS Set Time | On, Off | Off | set the clock from GPS |
| Time & Date | | UTC | knob = time zone in half hours, green = date and time |
| Sound & Keys > Voice | Off, Beep, 1 to 3 | Off | key beeps or spoken prompts, 3 = most detailed |
| Sound & Keys > Phonetic | On, Off | Off | spell with the phonetic alphabet |
| Sound & Keys > Macro Latch | On, Off | On | macro menu latches when MACRO is held long |
| Default Settings | | | resets settings and VFO, but keeps your callsign and locator. Press green twice |

With Voice 1 to 3, F1 short repeats the last prompt and F1 long reads out the channel on the main
screen. F1 then no longer works as monitor.

## Info > Test Page

Shows live values such as receive level, M17 error rate, battery and temperature. *Test Signal*
selects a test signal for the next transmission. PTT is blocked on the Test Page, so go back to the
main screen first. The test signal turns off after one transmission or five minutes.

## Keys held while switching on

The radio starts where it was switched off: in the VFO or in channel mode, with the bank and
channel used last.

| Keys | Function |
| --- | --- |
| PTT + upper side button | [bootloader mode](bootloader-mode.md) for flashing, the LED blinks red and green |
| `#` | spoken prompts at level 3, if they were off or set to Beep |

## Status LED

| LED | Meaning |
| --- | --- |
| green | receiving |
| short green flash | idle (*Standby LED*) |
| green and red together | FM: signal without the right CTCSS tone. M17 transmit: microphone strongly overdriven |
| red | transmitting |
