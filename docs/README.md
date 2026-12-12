Documentation for blink(1)
==========================

Docs in this directory:

| doc | description |
| --- | ----------- |
| [blink1-tool.md](blink1-tool.md) | `blink1-tool` command-line reference |
| [blink1-tool-tips.md](blink1-tool-tips.md) | Tips, tricks & script examples for `blink1-tool` |
| [blink1-hid-commands.md](blink1-hid-commands.md) | The raw USB HID protocol blink(1) speaks |
| [app-url-api.md](app-url-api.md) | URL / HTTP API of Blink1Control2 and the blink(1) servers |
| [app-url-api-examples.md](app-url-api-examples.md) | Step-by-step examples of the URL API |
| [blink1control-file-script-url-format.md](blink1control-file-script-url-format.md) | What Blink1Control2 expects from files, scripts & URLs |

Historical docs, kept for reference:

| doc | description |
| --- | ----------- |
| [blink1control-older.md](blink1control-older.md) | Older, unsupported versions of Blink1Control |
| [blink1control-app-reqs.md](blink1control-app-reqs.md) | 2013 requirements doc for the Qt-based Blink1Control |
| [blink1-mk2-tricks.md](blink1-mk2-tricks.md) | Now part of [blink1-tool-tips.md](blink1-tool-tips.md) |


Ways to talk to a blink(1)
--------------------------

There are multiple ways to communicate with a blink(1) device.
From lowest-level to highest-level:

- [Raw HID Feature Reports](#raw-hid-feature-reports)
- [C API](#c-api)
- [Libraries for other languages](#libraries-for-other-languages)
- [Command-line API](#command-line-api)
- [Local Web API](#local-web-api)
- [Blink1Control2 app](#blink1control2-app)


Raw HID Feature Reports
-----------------------
blink(1) is a standard USB HID device (Vendor ID `0x27B8`,
Product ID `0x01ED`), so it needs no drivers and can be used from any
language that has a USB HID library.

If you like doing down-to-the-metal USB, blink(1) is controlled with HID
Feature Reports: "Set Feature" to send a command and "Get Feature" to read
back a response. Each command is a small packet containing:

- a report id, always `0x01` (mk3 and later also use report id `0x02`
  for a few larger commands)
- a command byte, an ASCII letter like `'c'` for "fade to RGB color"
- up to 6 argument bytes, like the R,G,B values and a fade time

For example, sending this packet fades both LEDs to purple over 500
milliseconds:

    { 0x01, 'c', 0xff,0x00,0xff, 0x00,0x32, 0x00 }

The same simple scheme is used to play and edit the color pattern stored in
the blink(1), read back its state, and set its servertickle watchdog timer.

The full list of commands, which commands work on which blink(1) hardware,
and example code are in
[blink1-hid-commands.md](blink1-hid-commands.md).


C API
-----
The C library "blink1-lib" is the reference implementation of the blink(1)
protocol. It wraps up the HID commands in functions like
`blink1_fadeToRGB()` and handles finding and opening multiple blink(1)s.

It lives in the [blink1-tool repo](https://github.com/todbot/blink1-tool).
Check out
[blink1-lib.h](https://github.com/todbot/blink1-tool/blob/main/blink1-lib.h)
and
[blink1-lib.c](https://github.com/todbot/blink1-tool/blob/main/blink1-lib.c).


Libraries for other languages
-----------------------------
There are official libraries for Python, Node.js, Rust, Go, Java,
Android, and WebHID. See the list in the
[top-level README](../README.md).


Command-line API
----------------
The command-line program "blink1-tool" lets you have full control over
one or more blink(1) devices.  You can use this program inside of
shell scripts or batch files, or call it from just about any other
program.

It is documented in [blink1-tool.md](blink1-tool.md),
with many examples in [blink1-tool-tips.md](blink1-tool-tips.md).
Get it from the [blink1-tool repo](https://github.com/todbot/blink1-tool).


Local Web API
-------------
The local Web API is an HTTP API with JSON responses. It lets anything that
can fetch a URL control a blink(1). It comes built in to the
[Blink1Control2](https://github.com/todbot/Blink1Control2) app, and is
also available without the app from `node-blink1-server` and
`blink1-tiny-server`.

It is documented in [app-url-api.md](app-url-api.md)
and has a set of step-by-step examples in
[app-url-api-examples.md](app-url-api-examples.md).


Blink1Control2 app
------------------
No programming required.
[Blink1Control2](https://github.com/todbot/Blink1Control2) is the desktop
app that hooks up events like IFTTT, email, MQTT, URLs, scripts and files
to your blink(1).

For the file, script and URL event sources, the text or JSON that
Blink1Control2 looks for is described in
[blink1control-file-script-url-format.md](blink1control-file-script-url-format.md).
