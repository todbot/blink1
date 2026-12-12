
Controlling blink(1) devices on Linux
=====================================

blink(1) works on most any Linux, including Raspberry Pi OS.
The software for it lives in other repos now:

- [blink1-tool](https://github.com/todbot/blink1-tool) -- command-line
  tool `blink1-tool` and the small HTTP server `blink1-tiny-server`
- [Blink1Control2](https://github.com/todbot/Blink1Control2) -- the
  graphical app

This directory has a few Linux-specific extras:

- `51-blink1.rules` -- udev rules file
- `blink1-tiny-server.service` -- example systemd unit for
  `blink1-tiny-server`
- `blink1-tiny-server-init.sh` -- example init script for
  `blink1-tiny-server`, for systems without systemd
- `url-to-blink1.pl`, `whocount-to-blink1.pl` -- small example scripts
- [`contrib`](contrib/) -- scripts contributed by others

The scripts here are old and may have the wrong path to `blink1-tool` in
them, so give them a read before using.


## Letting non-root users use blink(1)

On Linux, a normal user can't talk to a blink(1) until a udev rule is
installed. Until then you will see "no blink(1) devices found" unless you
use `sudo`.

The easy way is to have `blink1-tool` install the rule (it will ask for
your `sudo` password):

    blink1-tool --add_udev_rules

Or do it by hand with the rules file in this directory:

    sudo cp 51-blink1.rules /etc/udev/rules.d/51-blink1.rules
    sudo udevadm control --reload
    sudo udevadm trigger

Then unplug and replug the blink(1).


## Command-line tool "blink1-tool"

Download a pre-built `blink1-tool` from the
[blink1-tool releases page](https://github.com/todbot/blink1-tool/releases),
or build it yourself. On Debian-like systems (Ubuntu, Raspberry Pi OS):

    sudo apt install build-essential git pkg-config libudev-dev
    git clone https://github.com/todbot/blink1-tool
    cd blink1-tool
    make

For other distros and build options, see the
[blink1-tool README](https://github.com/todbot/blink1-tool#readme).

Then to make the blink(1) do things, do something like:

    ./blink1-tool --rgb 255,0,255

Type "./blink1-tool" by itself to get a help screen, or see
[Tips and Tricks for blink1-tool](../docs/blink1-tool-tips.md).


## Mini-HTTP server "blink1-tiny-server"

`blink1-tiny-server` is a small web server that lets you control a blink(1)
with HTTP requests. It is also in the blink1-tool repo and the release
downloads. To build and run it:

    cd blink1-tool
    make blink1-tiny-server
    ./blink1-tiny-server

By default it listens on port 8934, only for requests from the same
computer. Use `-p` to change the port and `--host 0.0.0.0` to allow
requests from other computers.

Example of using it: Turn the blink(1) blue over 5 seconds:

    curl 'http://127.0.0.1:8934/blink1/fadeToRGB?rgb=%230000ff&time=5.00'

Its API is described in [app-url-api.md](../docs/app-url-api.md) and in the
[blink1-tiny-server README](https://github.com/todbot/blink1-tool/blob/main/server/README.md).

To start `blink1-tiny-server` at boot, see the comments at the top of
`blink1-tiny-server.service` (systemd) or `blink1-tiny-server-init.sh`
(init.d) in this directory for how to install them.  Both expect
`blink1-tiny-server` to have been copied to somewhere like `/usr/sbin`.


## Linux kernel support

Modern Linux kernels have their own blink(1) support, enabled with
`CONFIG_HID_LED` (or `CONFIG_HID_THINGM` on older kernels):
https://github.com/torvalds/linux/blob/master/drivers/hid/hid-led.c

Some kernels, such as the one in Raspberry Pi OS, have this enabled by
default.  This is separate from `blink1-tool`, which does not need it.

When enabled, after plugging a blink(1) device in, you'll see messages like
the below in syslog:

```
[352225.207493] usb 1-1.4: USB disconnect, device number 4
[352228.578796] usb 1-1.4: new full-speed USB device number 5 using dwc_otg
[352228.716576] usb 1-1.4: New USB device found, idVendor=27b8, idProduct=01ed
[352228.716590] usb 1-1.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[352228.716600] usb 1-1.4: Product: blink(1) mk2
[352228.716611] usb 1-1.4: Manufacturer: ThingM
[352228.716621] usb 1-1.4: SerialNumber: 200043D5
[352228.729441] hid-led 0003:27B8:01ED.0002: hidraw0: USB HID v1.01 Device [ThingM blink(1) mk2] on usb-3f980000.usb-1.4/input0
[352228.730616] hid-led 0003:27B8:01ED.0002: ThingM blink(1) initialized
```

And you'll see new directories in `/sys/class/leds/`:
```
pi@raspberrypi2:~ $ ls -1 /sys/class/leds/thingm*
led0
led1
thingm0:blue:led0
thingm0:blue:led1
thingm0:green:led0
thingm0:green:led1
thingm0:red:led0
thingm0:red:led1
```

You can then set the red, green, and blue of each LED by writing a value
from 0-255 to its `brightness` file. For example, to make the first LED
purple:

    echo 255 | sudo tee /sys/class/leds/thingm0:red:led0/brightness
    echo 0   | sudo tee /sys/class/leds/thingm0:green:led0/brightness
    echo 255 | sudo tee /sys/class/leds/thingm0:blue:led0/brightness
