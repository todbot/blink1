blink(1) HID commands
=====================

Communication with blink(1) is done via USB HID Feature Reports.
This document describes the feature report data packets sent to and
received from a blink(1), for those who want to talk to one without
using an existing library.

In this document:

* [Overview](#overview)
* [Packet format](#packet-format)
* [Sending commands and reading responses](#sending-commands-and-reading-responses)
* [Command summary](#command-summary)
* [Command reference](#command-reference)
* [hidapitester examples](#hidapitester-examples)
* [Python examples](#python-examples)
* [Byte-level examples](#byte-level-examples)
* [Reference implementations](#reference-implementations)


## Overview

- blink(1) is a standard USB HID device, so no driver is needed on any OS.
- USB Vendor ID is `0x27B8`, Product ID is `0x01ED`, for all blink(1)s.
- All communication is by HID Feature Reports: "Set Feature" to send a
  command, "Get Feature" to read a response.
- All blink(1)s respond to feature report id `0x01`, which carries 8 bytes.
- blink(1) mk3 and later also respond to feature report id `0x02`, which
  carries 60 bytes, for a few advanced features.

There are several generations of blink(1) and not all commands work on all
of them. You can tell them apart by serial number or firmware version:

| device | serial number starts with | firmware version | notes            |
| ------ | ------------------------- | ---------------- | ---------------- |
| mk1    | `1`                       | 1xx              | one LED          |
| mk2    | `2`                       | 2xx              | two LEDs         |
| mk3    | `3`                       | 3xx              | two LEDs, notes  |
| mk4    | `4`                       |                  | two LEDs, notes  |

The serial number is the standard USB serial number string, 8 hex digits
long (e.g. "2143AB23").


## Packet format

A report id `0x01` packet is the report id followed by 8 data bytes,
so use a 9-byte buffer:

    - byte 0 = report_id (0x01)
    - byte 1 = command action ('c' = fade to rgb, 'v' get version, etc.)
    - byte 2 = cmd arg 0 (e.g. red)
    - byte 3 = cmd arg 1 (e.g. green)
    - byte 4 = cmd arg 2 (e.g. blue)
    - byte 5 = cmd arg 3 (e.g. th)
    - byte 6 = cmd arg 4 (e.g. tl)
    - byte 7 = cmd arg 5 (e.g. ledn)
    - byte 8 = unused, set to 0

A report id `0x02` packet (mk3+) is the report id followed by 60 data bytes,
so use a 61-byte buffer.

Notes:

- The command action is the ASCII value of the letter given
  (e.g. 'c' = 0x63)
- Any unused cmd args should be set to zero.
- Times are sent as a 16-bit count of 10 millisecond ticks, high byte first.
  For a time in milliseconds "millis":

        th = (millis/10) >> 8
        tl = (millis/10) & 0xff

- The r,g,b values you send are what the LEDs are set to. `blink1-lib` and
  most other libraries gamma-correct colors on the host before sending them,
  so that colors look right to the eye. If you're talking raw HID, you
  will probably want to do the same.
- The number of color pattern lines, "patt_max", is 12 on mk1 and
  32 on mk2 and later.


## Sending commands and reading responses

To send a command, do a HID "Set Feature Report" with the packet.
In the commonly-used `hidapi` library, this is `hid_send_feature_report()`.

To read something back from the blink(1), it's a two-step process:

1. Send the command as above with "Set Feature Report"
2. Do a "Get Feature Report" for the same report id
   (`hid_get_feature_report()` in `hidapi`)

The response is the same size as the command and is a copy of the command
you sent, with some of the bytes replaced by the values you asked for.

On Linux, a non-root user needs a udev rule to be able to open the device.
See the [blink1-tool README](https://github.com/todbot/blink1-tool#readme).


## Command summary

Report id 1 commands:

    - Fade to RGB color       format: { 1, 'c', r,g,b,     th,tl, n }
    - Set RGB color now       format: { 1, 'n', r,g,b,       0,0, n } (*)
    - Read current RGB color  format: { 1, 'r', 0,0,0,       0,0, n } (2)
    - Servertickle on/off     format: { 1, 'D', on,th,tl,  st,sp,ep } (*)
    - Play/stop pattern       format: { 1, 'p', on,sp,ep,   c,  0, 0 } (*)
    - Playstate readback      format: { 1, 'S', 0,0,0,       0,0, 0 } (2)
    - Set color pattern line  format: { 1, 'P', r,g,b,     th,tl, p }
    - Read color pattern line format: { 1, 'R', 0,0,0,       0,0, p }
    - Save color pattern      format: { 1, 'W', 0xBE,0xEF,0xCA,0xFE,0,0 } (2)
    - Set ledn                format: { 1, 'l', n,0,0,       0,0, 0 } (2)
    - Set startup params      format: { 1, 'B', m,sp,ep,     c, 0, 0 } (2b)
    - Get startup params      format: { 1, 'b', 0,0,0,       0,0, 0 } (2b)
    - Get version             format: { 1, 'v', 0,0,0,       0,0, 0 }
    - Read EEPROM location    format: { 1, 'e', ad,0,0,      0,0, 0 } (1)
    - Write EEPROM location   format: { 1, 'E', ad,v,0,      0,0, 0 } (1)
    - Test command            format: { 1, '!', 0,0,0,       0,0, 0 }

Report id 2 commands:

    - Write note              format: { 2, 'F', noteid, data0 ... data49 } (3)
    - Read note               format: { 2, 'f', noteid }                   (3)
    - Go to bootloader        format: { 2, 'G', 'o','B','o','o','t' }      (3)
    - Lock bootloader         format: { 2, 'L', 'o','c','k','B','o','o','t',
                                               'l','o','a','d' }           (3)
    - Get chip unique id      format: { 2, 'U', 0 }                        (3)

where:

    r,g,b = 24-bit RGB color
        n = which LED to address: 0=all, 1=led#1 (top), 2=led#2 (bottom),
            etc. (mk2+, ignored on mk1)
    th,tl = time in 10 msec ticks, high byte and low byte
       on = 1 or 0, indicating on/off, play/stop, etc.
       st = 1 or 0, maintain state or turn off
        p = position in color pattern, 0 to patt_max-1
       sp = start loop position (0 to patt_max-1)
       ep = end loop position, inclusive (0 to patt_max-1)
        c = count of times to repeat looping, 0 = forever
        m = startup mode
       ad = EEPROM address
        v = arbitrary value
        1 = report id (must always be present)

      (*)  all devices, but some arguments are mk2 or later only
      (1)  mk1 devices only
      (2)  mk2 devices or later
      (2b) mk2 devices with firmware 206+, or mk3 or later
      (3)  mk3 devices or later


## Command reference

### Fade to RGB - `{ 1, 'c', r,g,b, th,tl, n }`

This is the most common command sent to a blink(1).
It lights up the blink(1) with the specified RGB color,
fading to that color over the specified time.
It also stops any color pattern that is playing.

    - byte 0 = 0x01  (report_id)
    - byte 1 = 'c'   (command "fade to rgb")
    - byte 2 = red value
    - byte 3 = green value
    - byte 4 = blue value
    - byte 5 = th    (fadeMillis/10 high byte)
    - byte 6 = tl    (fadeMillis/10 low byte)
    - byte 7 = ledn  (0=all, 1=top, 2=bottom. unused on mk1)

This command does not produce a return value.

### Set RGB now - `{ 1, 'n', r,g,b, 0,0, n }`

Sets the color immediately, with no fading. On mk1 there is no "n" argument.

This command does not produce a return value.

### Read current color - `{ 1, 'r', 0,0,0, 0,0, n }`

mk2 or later. Reads the color an LED is currently showing. If sent during
a fade, this is the in-between color, not the color being faded to.
Here "n" is 0 or 1 for the first LED and 2 for the second LED.

Response:

    - byte 2 = red value
    - byte 3 = green value
    - byte 4 = blue value

### Play / stop color pattern - `{ 1, 'p', on,sp,ep, c, 0,0 }`

Plays the color pattern stored in the blink(1), or stops it.

    - byte 2 = {1,0} (1 = play, 0 = stop)
    - byte 3 = sp    (start position)
    - byte 4 = ep    (end position, inclusive. 0 = end of pattern)
    - byte 5 = count (number of times to play the loop, 0 = forever)

On mk1, only "on" and "sp" are used and the whole pattern is always played.

This command does not produce a return value.

### Playstate readback - `{ 1, 'S', 0,0,0, 0,0, 0 }`

mk2 or later. Reads whether a color pattern is playing and where it is.

Response:

    - byte 2 = playing   (1 = playing, 0 = not)
    - byte 3 = playstart
    - byte 4 = playend   (last line played. On mk2, one past that)
    - byte 5 = playcount (number of loops remaining, 0 = forever)
    - byte 6 = playpos   (current position)

### Set color pattern line - `{ 1, 'P', r,g,b, th,tl, p }`

Sets line "p" of the color pattern to the given color and fade time.

On mk2 and later this changes only the copy of the pattern in RAM.
Use the "Save color pattern" command to make it permanent.
Which LED the pattern line applies to is whatever was last set with the
"Set ledn" command.

On mk1 each line is written to EEPROM immediately, so there is no need
(or way) to save separately.

This command does not produce a return value.

### Read color pattern line - `{ 1, 'R', 0,0,0, 0,0, p }`

Response:

    - byte 2 = red value
    - byte 3 = green value
    - byte 4 = blue value
    - byte 5 = th
    - byte 6 = tl
    - byte 7 = ledn  (mk2 or later)

### Save color pattern - `{ 1, 'W', 0xBE,0xEF,0xCA,0xFE, 0,0 }`

mk2 or later. Saves the RAM color pattern to flash, so it is there at next
power up. The four "magic" bytes must be present or the command is ignored.
On mk2, only the first 16 of the 32 pattern lines are saved.

Writing flash takes a while, long enough that the USB request may time out
and report an error even though the save worked.

This command does not produce a return value.

### Set ledn - `{ 1, 'l', n,0,0, 0,0, 0 }`

mk2 with firmware 204+ or later. Sets which LED subsequent
"Set color pattern line" commands are for. 0=all, 1=top, 2=bottom.

This command does not produce a return value.

### Servertickle - `{ 1, 'D', on,th,tl, st,sp,ep }`

Servertickle is a watchdog timer. When enabled, if the blink(1) doesn't
get another servertickle command before the timeout, it starts playing
its color pattern. Usually you send this repeatedly from a host computer
so the blink(1) can signal that the computer has crashed.

    - byte 2 = {1,0} (1 = enable servertickle, 0 = disable servertickle)
    - byte 3 = th    (timeout/10 high byte)
    - byte 4 = tl    (timeout/10 low byte)
    - byte 5 = {1,0} (1 = maintain state, 0 = turn LEDs off now) (mk2+)
    - byte 6 = sp    (start position of pattern to play) (mk2 fw 205+)
    - byte 7 = ep    (end position, inclusive) (mk2 fw 205+)

Notes:

- Unlike the play command, "ep" of 0 does not mean "end of pattern", so
  always send a real end position. `blink1-tool` sends 15 by default.
- Keep the timeout under 60 seconds. Longer timeouts don't work correctly
  on mk2 firmware 204.

This command does not produce a return value.

### Set / get startup params - `{ 1, 'B', m,sp,ep, c, 0,0 }` / `{ 1, 'b', ... }`

mk2 with firmware 206+, or mk3 or later. Controls what the blink(1) does
when powered up with no computer talking to it.

    - byte 2 = startup mode (0 = normal, 1 = play, 2 = off)
    - byte 3 = sp    (start position)
    - byte 4 = ep    (end position)
    - byte 5 = count (number of times to play the loop, 0 = forever)

The 'b' response has the same four values in the same bytes. Send a
"Save color pattern" command after 'B' to save the settings to flash.

### Get version - `{ 1, 'v', 0,0,0, 0,0, 0 }`

Response:

    - byte 3 = major version, as an ASCII digit (e.g. '2')
    - byte 4 = minor version, as an ASCII digit (e.g. '6')

The firmware version is normally written as major*100 + minor,
so the above would be "206".

### Read / write EEPROM - `{ 1, 'e', ad,0,0, 0,0,0 }` / `{ 1, 'E', ad,v,0, 0,0,0 }`

mk1 only. Reads or writes a single byte of the mk1's EEPROM.
The 'e' response has the value in byte 3.  Address 0 cannot be written.

### Notes - `{ 2, 'F', noteid, data... }` / `{ 2, 'f', noteid }`

mk3 or later. Stores or fetches one of 10 user notes (noteid 0-9), each
up to 50 bytes, in flash. The 'f' response has the note data
starting at byte 3.

### Bootloader - `{ 2, 'G', 'o','B','o','o','t' }` / `{ 2, 'L', 'o','c','k', ... }`

mk3 or later. 'G' restarts the blink(1) into its DFU bootloader for firmware
updates. The response contains the text "GOBOOT" starting at byte 1
if it worked.

'L' locks the bootloader so the 'G' command no longer works.
The response contains "LOCKED" starting at byte 1 if it worked.
**This cannot be undone** without taking the blink(1) apart.

### Get chip unique id - `{ 2, 'U', 0 }`

mk3 or later. The response has the unique id of the blink(1)'s
microcontroller starting at byte 2.


## hidapitester examples

[hidapitester](https://github.com/todbot/hidapitester) is a command-line
tool for poking at any HID device. It's a quick way to try out the commands
in this document without writing any code.

In these examples, `--vidpid 27b8:01ed` picks the blink(1), `-l 9` sets the
9-byte buffer length, and the data bytes are given as a comma-separated
list. Bytes you leave off the end are sent as zeros. Commands are executed
in the order given. Remember that 'c' is 99 (0x63), and so on.

List the blink(1)s plugged in, with their serial numbers:

    hidapitester --vidpid 27b8:01ed --list

Fade to purple (#FF00FF) over 500 msec (50 ticks):

    hidapitester --vidpid 27b8:01ed -l 9 --open \
      --send-feature 1,99,255,0,255,0,50,0

The same, but with bytes in hex and only the bottom LED:

    hidapitester --vidpid 27b8:01ed -l 9 --open \
      --send-feature 0x01,0x63,0xff,0x00,0xff,0x00,0x32,0x02

Turn off right now ('n' = 110):

    hidapitester --vidpid 27b8:01ed -l 9 --open --send-feature 1,110,0,0,0

To read something back, follow the `--send-feature` with a
`--read-feature` of report id 1. This gets the firmware version
('v' = 118). In the bytes printed, look for the two ASCII digits in
bytes 3 and 4. Here they are 0x33,0x33, so firmware version "303":

    % hidapitester --vidpid 27b8:01ed -l 9 --open \
        --send-feature 1,118 --read-feature 1
    Opening device, vid/pid: 0x27B8/0x01ED
    Writing 9-byte feature report...wrote 9 bytes:
     01 76 00 00 00 00 00 00 00
    Reading 9-byte feature report, report_id 1...read 8 bytes:
     01 76 00 33 33 00 00 00 00
    Closing device

Read color pattern line 5 ('R' = 82):

    hidapitester --vidpid 27b8:01ed -l 9 --open \
      --send-feature 1,82,0,0,0,0,0,5 --read-feature 1

Play color pattern lines 3 through 5, forever ('p' = 112),
then read the playstate ('S' = 83):

    hidapitester --vidpid 27b8:01ed -l 9 --open \
      --send-feature 1,112,1,3,5,0 \
      --send-feature 1,83 --read-feature 1

With more than one blink(1) plugged in, pick one by serial number:

    hidapitester --vidpid 27b8:01ed --serial 2143AB23 -l 9 --open \
      --send-feature 1,99,0,255,0,0,50,0

For the report id 2 commands of mk3 and later, use `-l 61`. This reads
note 1 ('f' = 102):

    hidapitester --vidpid 27b8:01ed -l 61 --open \
      --send-feature 2,102,1 --read-feature 2


## Python examples

These examples use the Python wrapper for `hidapi`, installed with
`pip install hidapi`. For real work, the
[blink1 Python library](https://pypi.org/project/blink1/) does all this
for you.

Open a blink(1) and fade it to a color:

```python
import hid

BLINK1_VID = 0x27B8
BLINK1_PID = 0x01ED
REPORT_ID = 1

def fade_to_rgb(dev, millis, r, g, b, ledn=0):
    dms = millis // 10
    buf = [REPORT_ID, ord('c'), r, g, b, dms >> 8, dms & 0xff, ledn, 0]
    dev.send_feature_report(buf)

dev = hid.device()
dev.open(BLINK1_VID, BLINK1_PID)   # opens first blink(1) found

fade_to_rgb(dev, 500, 255, 0, 255)          # both LEDs purple in 0.5 sec
fade_to_rgb(dev, 100, 0, 255, 0, ledn=2)    # bottom LED green in 0.1 sec
```

List all blink(1)s and open one by serial number:

```python
for info in hid.enumerate(BLINK1_VID, BLINK1_PID):
    print(info['serial_number'], info['path'])

dev = hid.device()
dev.open(BLINK1_VID, BLINK1_PID, '2143AB23')
```

Commands that return something are a send followed by a get:

```python
def query(dev, cmd, *args):
    buf = [REPORT_ID, ord(cmd)] + list(args)
    buf += [0] * (9 - len(buf))
    dev.send_feature_report(buf)
    return dev.get_feature_report(REPORT_ID, 9)

resp = query(dev, 'v')
version = (resp[3] - ord('0')) * 100 + (resp[4] - ord('0'))
print("firmware version:", version)

resp = query(dev, 'r', 0, 0, 0, 0, 0, 1)
print("LED 1 color is: %d,%d,%d" % (resp[2], resp[3], resp[4]))

resp = query(dev, 'S')
print("playing:%d start:%d end:%d count:%d pos:%d" % tuple(resp[2:7]))
```

Write a two-line red/blue color pattern, play it, then read it back:

```python
def write_pattern_line(dev, pos, millis, r, g, b):
    dms = millis // 10
    buf = [REPORT_ID, ord('P'), r, g, b, dms >> 8, dms & 0xff, pos, 0]
    dev.send_feature_report(buf)

def play(dev, on, start=0, end=0, count=0):
    buf = [REPORT_ID, ord('p'), on, start, end, count, 0, 0, 0]
    dev.send_feature_report(buf)

write_pattern_line(dev, 0, 500, 255, 0, 0)
write_pattern_line(dev, 1, 500, 0, 0, 255)
play(dev, 1, start=0, end=1, count=5)    # play lines 0-1, 5 times

for pos in range(2):
    resp = query(dev, 'R', 0, 0, 0, 0, 0, pos)
    millis = ((resp[5] << 8) | resp[6]) * 10
    print("line %d: rgb:%d,%d,%d millis:%d" %
          (pos, resp[2], resp[3], resp[4], millis))
```

Servertickle, so the blink(1) plays its pattern if this script dies:

```python
import time

def servertickle(dev, on, millis, stay=1, start=0, end=15):
    dms = millis // 10
    buf = [REPORT_ID, ord('D'), on, dms >> 8, dms & 0xff, stay, start, end, 0]
    dev.send_feature_report(buf)

while True:
    servertickle(dev, 1, 2000)   # must be sent again within 2 seconds
    time.sleep(1)
```


## Byte-level examples

* Fade to white (255,255,255) in 5 seconds (5000 msec = 500 ticks = 0x01F4)

  `{ 0x01, 'c', 0xff,0xff,0xff, 0x01,0xf4, 0 }`

* Set the bottom LED to red right now

  `{ 0x01, 'n', 0xff,0x00,0x00, 0,0, 2 }`

* Play color pattern lines 3 through 5, forever

  `{ 0x01, 'p', 1,3,5, 0, 0,0 }`

* Read color pattern line #5

  `{ 0x01, 'R', 0,0,0,  0,0, 5 }`

  example response (#FF00FF @ 500msec, for both LEDs)

  `{ 0x01, 'R', 0xff,0x00,0xff,  0x00,0x32, 0 }`

* Get firmware version

  `{ 0x01, 'v', 0,0,0,  0,0, 0 }`

  example response (version 206)

  `{ 0x01, 'v', 0, '2','6',  0,0, 0 }`


## Reference implementations

The preferred implementation of the protocol is `blink1-lib.c` and
`blink1-lib.h` in the
[blink1-tool repo](https://github.com/todbot/blink1-tool).
If this document and that code disagree, believe the code.

The firmware side of the protocol can be seen in:

- [hardware/firmware](../hardware/firmware) -- mk1 firmware
- [hardware/firmware_mk2](../hardware/firmware_mk2) -- mk2 firmware
- [blink1mk3 repo](https://github.com/todbot/blink1mk3) -- mk3 firmware

Other implementations to crib from:

- [blink1-python](https://pypi.org/project/blink1/) -- Python
- [node-blink1](https://www.npmjs.com/package/node-blink1) -- Node.js
- [blink1-webhid](https://github.com/todbot/blink1-webhid) -- WebHID in
  the browser
- [blink1rs](https://crates.io/crates/blink1rs) -- Rust
- [go-blink1](https://github.com/todbot/go-blink1) -- Go
