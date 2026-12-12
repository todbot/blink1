blink(1) USB RGB LED
====================
<img src="./docs/imgs/blink1mk2-twocolor-long.jpg" width="600"><img src="./docs/imgs/blink1-logos.jpg" width="175">

"[blink(1)](https://blink1.thingm.com/) is a super status light:
it packs three dimensions of information
(color, brightness and pattern) into a single tiny package that fits into
any USB port on nearly every device. It makes it incredibly easy to connect
any data source in the cloud or on your computer to a full-color RGB LED so
you can know what's happening without checking any windows, going to any
websites or typing any commands." - Get a blink(1) at https://buy.thingm.com/

More technically, blink(1) is a Smart LED controller with built-in USB firmware. blink(1) has a huge range of support from the Linux kernel to Node.js.

The officially supported repositories for blink(1) software are:

| repository | description |
| ---------- | ----------- |
| [Blink1Control2](https://github.com/todbot/Blink1Control2) | Graphical app for Mac / Windows / Linux  [(Download)](https://github.com/todbot/Blink1Control2/releases) |
| [blink1-tool](https://github.com/todbot/blink1-tool) | Command-line tool, simple API server, and C-library for all platforms |
| [blink1-python](https://pypi.org/project/blink1/) | Python library |
| [blink1rs](https://crates.io/crates/blink1rs) | Rust library |
| [node-blink1](https://www.npmjs.com/package/node-blink1) | Node.js library |
| [blink1-java](https://github.com/todbot/blink1-java) | Java and Processing library |
| [go-blink1](https://github.com/todbot/go-blink1) | Go library |
| [blink1-android](https://github.com/todbot/blink1-android) | Android library |
| [blink1-webhid](https://github.com/todbot/blink1-webhid) | WebHID demos for blink(1) |
| [blink1mk3](https://github.com/todbot/blink1mk3) | Hardware/firmware design for blink(1) mk3 |
| [blink1](https://github.com/todbot/blink1) | Hardware/firmware design, misc docs & notes (this repo) |


Other instructive examples: 

| repository | description |
| ---------- | ----------- |
| [electron-blink1-toy](https://github.com/todbot/electron-blink1-toy/) | Simplest possible Electron app for controlling blink(1) |
| [tauri-blink1-toy](https://github.com/todbot/tauri-blink1-toy/) | Simplest possible Tauri/Rust app for controlling blink(1) |


See each project for details, including APIs for languages not mentioned.

This repo used to house all blink(1)-related code, but is now a clearinghouse and links to official and supported blink(1) repositories.


## Useful docs

All the docs are in the [docs](./docs/README.md) directory. Some highlights:

- [blink1-tool usage](./docs/blink1-tool.md) --
  command-line reference
- [blink1-tool tips & tricks](./docs/blink1-tool-tips.md) --
  examples for scripts and batch files
- [app-url-api](./docs/app-url-api.md) --
  the HTTP API of Blink1Control2 and the blink(1) servers
- [app-url-api-examples](./docs/app-url-api-examples.md) --
  step-by-step examples of the HTTP API
- [blink1-hid-commands](./docs/blink1-hid-commands.md) --
  the raw USB HID protocol, for writing your own library
- [Blink1Control2 file / script / URL format](./docs/blink1control-file-script-url-format.md)



--- 

## Blink1Control2 
<img src="./docs/imgs/blink1control2-screenshot1.png" width="425">

[Blink1Control2](https://github.com/todbot/Blink1Control2) is an application for controlling and hooking events to blink(1). It is the primary user-level application for controlling blink(1).
It is an event-based system for triggering blink(1) color patterns.
Those events can be on your computer or on the Net.

Blink1Control2 can receive events from:
- [IFTTT](https://ifttt.com/)'s many services
- IMAP/GMAIL email services
- MQTT servers
- URLs containing text or JSON specifying colors
- Network health (ping, site up)
- Local files and executed scripts
- Time-based alarms

Blink1Control2's home is the [Blink1Control2 repo](https://github.com/todbot/Blink1Control2)

#### Download Blink1Control2 ####
- [MacOS](https://github.com/todbot/Blink1Control2/releases)
- [Windows](https://github.com/todbot/Blink1Control2/releases)
- [Linux](https://github.com/todbot/Blink1Control2/releases)
- [Raspberry Pi](https://github.com/todbot/Blink1Control2/releases)


--- 

## blink1-tool 

`blink1-tool` is a C-based command-line for script-writers, programmers and hackers. It lives in the [blink1-tool repo]( https://github.com/todbot/blink1-tool):

The repo contains several useful tools:

- **blink1-tool** -- command-line program for use in your own scripts
- **blink1-tiny-server** -- simple RESTish JSON API server for controlling blink(1)s
- **blink1control-tool** -- control blink(1) through Blink1Controll app as if with blink1-tool


--- 

## What is in this repo

Most code in this repo is **deprecated** but kept around for historical interest.

- __docs__             -- Documentation of APIs and tips & tricks
- __java__             -- Java library info
- __processing__       -- Processing library info (https://processing.org)
- __nodejs__           -- Node.js library info
- __python__           -- Python library info and old Python scripts
- __ruby__             -- Ruby APIs & Ruby Tools
- __go__               -- Go library info and old Go library
- __haskell__          -- contributed Haskell binding
- __qt__               -- old Blink1Control1 Qt app
- __mac__              -- Mac OS X details and old Blink1Control0 app
  - scripts      -- command-line scripts to do cool things
- __windows__          -- Windows and .NET details and old Blink1Control0 app
  - Blink1Lib     -- .NET library wrapping blink1-lib 
  - ManagedBlink1 -- 100% .NET library, supercedd by [Sleddog.Blink1](https://github.com/SleddogSoftwareDevelopment/blink1)
  - scripts  -- Windows command-line scripts to do cool things
- __linux__            -- Linux details and scripts
  - contrib      -- contributed Linux scripts
- __freebsd__          -- FreeBSD details
- __openwrt__          -- building blink1-tool for OpenWrt
- __chrome__           -- old Chrome Apps
- __hardware__         -- all hardware-related info (firmware & schematic & enclosure)




# Copyright and License

blink(1) is open source hardware OSHW US000051

<img src="./docs/imgs/blink1-oshw.jpg" width="425">

Copyright (c) ThingM, 2012-2026

'blink(1)' is a trademark of ThingM Corporation

License: CC BY-SA 3.0
https://creativecommons.org/licenses/by-sa/3.0/
