
Tips and Tricks for blink1-tool
===============================

Here are some examples of things you can do with blink(1)
and the `blink1-tool` command-line program.

You can get the `blink1-tool` program for your operating system from:
  https://github.com/todbot/blink1-tool/releases

Or you can compile it yourself by cloning the blink1-tool repo at:
  https://github.com/todbot/blink1-tool

For the full list of commands and options, run `blink1-tool --help` or see
the [blink1-tool README](https://github.com/todbot/blink1-tool#readme).

This document includes tips separated into three sections:

Using blink1-tool:
* [Getting blink1-tool working](#Astart)
* [First commands](#Afirst)
* [Setting custom colors with '--rgb'](#Acolors)
* [Blinking colors with '--blink'](#Ablink)
* [Changing blink speed with '--delay' and '--millis'](#Adelay)
* [Dimming with '--brightness'](#Abright)
* [Finding and listing blink(1) devices](#Alist)
* [Controlling multiple blink(1) devices](#Amulti)
* [Controlling individual LEDs with '--led'](#Aled)
* [Built-in effects](#Aeffects)

Writing scripts with blink1-tool:
* [Scripting tips](#Ascript)
* [Mac/Linux: Turn on one LED, then the other](#A10)
* [Windows: Turn on one LED, then the other](#A11)
* [Make all blink(1)s blink orange 5 times](#A12)
* [Turn all blink(1)s the same color](#A13)
* [Infinite rainbow using Bash shell](#A14)
* [Infinite rainbow using Windows batch file](#A15)

Color patterns:
* [About color patterns](#Apatt)
* [Play part of the color pattern](#Aplay)
* [Stop playing](#Astop)
* [Is blink(1) playing a color pattern?](#Aplaystate)
* [Start pattern playing, wait for it to stop](#Aplaywait)
* [Pattern strings: play, write, and read whole patterns](#Apattstr)
* [Dump current (in RAM) light pattern](#Adump)
* [Write a rainbow color pattern](#Arainbow)
* [Save color pattern to non-volatile flash](#Asave)
* [Change what blink(1) does on power up](#Astartup)
* [Use 'servertickle' to alert if your computer dies](#Atickle)
* [Store notes on a blink(1)](#Anotes)

Also check out the `scripts` directory of the blink1-tool repo for more
examples:
  https://github.com/todbot/blink1-tool/tree/main/scripts

Some features need newer blink(1) hardware. "mk2+" below means blink(1) mk2,
mk3, or mk4. `blink1-tool --list` shows which kind you have.


<a name="Astart"></a>
## Getting `blink1-tool` working

The first thing to do is to make sure you can run `blink1-tool`
and find blink(1) devices.  Once you download and unzip the blink1-tool zip
for your OS (or build it yourself), try running it with no options.
It will give you a help screen.

On Mac and Linux: Open up Terminal and 'cd' to the directory where
`blink1-tool` is. For instance, if you unzipped into your Downloads folder,
type:

    cd $HOME/Downloads
    ./blink1-tool

On Windows: Run a Command Prompt window and get into the directory
where `blink1-tool` lives.  For instance, if you unzipped into your
Downloads folder, type:

    cd %HOMEPATH%\Downloads
    blink1-tool.exe

(In PowerShell, use `cd $HOME\Downloads` and `.\blink1-tool.exe` instead.)

On Linux, a non-root user can't talk to blink(1) until udev rules are
installed. `blink1-tool` can install them for you (it will ask for your
`sudo` password):

    ./blink1-tool --add_udev_rules

Then unplug and replug the blink(1). Until the rules are installed you'll
see "no blink(1) devices found" unless you run with `sudo ./blink1-tool`.

In all the examples below, when `blink1-tool` is specified, it means either
`./blink1-tool` or `blink1-tool.exe`, depending on your OS.


<a name="Afirst"></a>
## First commands with blink1-tool

Now that you can run `blink1-tool`, try out some of the built in color
commands.

All commands start with `--`. For example:

    blink1-tool --on    # turn blink(1) on full-white
    blink1-tool --off   # turn blink(1) off
    blink1-tool --red
    blink1-tool --green
    blink1-tool --blue
    blink1-tool --cyan
    blink1-tool --magenta
    blink1-tool --yellow

Two more to check that things are working:

    blink1-tool --version     # version of blink1-tool
    blink1-tool --fwversion   # firmware version of each blink(1)


<a name="Acolors"></a>
## Setting custom colors with '--rgb'

The main way to set colors is with the `--rgb` command.
The `--rgb` option can take a red,green,blue triplet, a hex color code,
or a color name.

For instance, all these commands do the exact same thing to turn the
blink(1) orange:

    blink1-tool --rgb 255,165,0        # turn orange
    blink1-tool --rgb 0xff,0xa5,0x00   # turn orange also
    blink1-tool --rgb ffa500           # again, turn orange
    blink1-tool --rgb '#FFA500'        # hey I know, turn orange
    blink1-tool --rgb orange           # orange, by name

Hex color codes can also be the 3-digit kind, like `'#f80'`.
Color names are the standard HTML/CSS ones ("tomato", "hotpink",
"rebeccapurple", etc). Color names and 3-digit hex codes need
blink1-tool v2.7.0 or later.

**Note:** on Mac and Linux, put quotes around hex codes that start with `#`.
The shell treats an unquoted `#` as the start of a comment, so
`--rgb #FFA500` never reaches `blink1-tool`. Or just leave off the `#`,
which works everywhere and is what most examples below do.

You can also specify colors by hue, saturation, and brightness with `--hsb`.
Each value goes from 0-255:

    blink1-tool --hsb 170,255,255      # full-brightness blue

And you can ask what color the blink(1) was last sent:

    blink1-tool --lastcolor

blink(1) normally applies gamma-correction so colors look right to your
eye, so the values read back are the corrected ones, not what you sent.
Use `-g` (`--nogamma`) to send exact color values instead.


<a name="Ablink"></a>
## Blinking colors with '--blink'

One of the most used commands is `--blink`. It blinks a specific color
a number of times.
For instance, if you want to blink red 5 times for a red alert, do either:

    blink1-tool --rgb FF0000 --blink 5
    blink1-tool --red --blink 5

With no color given, it blinks white.  Use `--blink 0` to blink forever
(or until you press Ctrl-C). `--flash` is another name for `--blink`.


<a name="Adelay"></a>
## Changing blink speed using '--delay' and '--millis'

If you want to make it blink faster, use the `--delay` option.
Delay is used to specify the time between events in blink1-tool.
The default delay value is 500 (500 milliseconds).
To make the blinking faster, use a smaller value, like 100.

    blink1-tool --delay 100 --rgb FF0000 --blink 5

But if you do that you'll see the blink(1) doesn't go completely dark when
blinking. This is because there's another time parameter you can set:
the fade time.
The fade time is what blink(1) uses to smoothly fade from the current color
to the new color.  Set it with `--millis`. It defaults to 300.
Set `--millis` shorter for more abrupt changes.

So here's a better red-alert:

    blink1-tool --delay 100 --millis 50 --rgb FF0000 --blink 5

Usually you want `--millis` fade time to be 1/2 `--delay`.
These two options have short forms: `-t` for `--delay`
and `-m` for `--millis`.
The above could instead be written:

    blink1-tool -t 100 -m 50 --rgb FF0000 --blink 5

Put the `--blink` command last, after the timing and color options.


<a name="Abright"></a>
## Dimming with '--brightness'

A full-brightness blink(1) can be a lot in a dark room. The `--brightness`
option (short form: `-b`) scales down whatever color you specify.
It takes a value from 1 (dimmest) to 255 (full brightness).

    blink1-tool -b 30 --red                # a dim red
    blink1-tool -b 30 --rgb orange --blink 3

It works with the color commands, `--blink`, `--random`, `--chase`,
`--setpattline`, and `--playpattern`.


<a name="Alist"></a>
## Finding and listing blink(1) devices

You can have multiple blink(1) devices and address each one individually.
This is useful if you want to dedicate different blink(1) devices to mean
different things, like one-per-person in your continuous integration monitor
or one-per-server for network monitoring.

To find and list all the blink(1) devices currently connected, use `--list`.
Below shows what you will see with four blink(1)s connected.

    % blink1-tool --list
    blink(1) list:
    id:0 - serialnum:2143AB23 (mk2) fw version:204
    id:1 - serialnum:2143DC05 (mk2) fw version:204
    id:2 - serialnum:214369F0 (mk2) fw version:206
    id:3 - serialnum:3a0019c8 (mk3) fw version:303

The list is sorted by serial number, so an "id" can change as you plug and
unplug devices. The serial number of a blink(1) never changes.


<a name="Amulti"></a>
## Controlling multiple blink(1) devices

To control a specific blink(1), identify it with either its "id" number
(0,1,2,3 in the above example) or its 8-character serial number.
The `--id` option (short form: `-d`) is used to specify.
For example, to control the blink(1) with id=2 from the previous example,
do either:

    blink1-tool --id 2 --rgb 00FF00 --blink 3
    blink1-tool --id 214369F0 --rgb 00FF00 --blink 3

If you don't use `--id`, the first blink(1) (id=0) is used.

The `--id` option takes a comma-separated list of ids/serials, so if you
want to control just blink(1)s with id=1 and id=3 from above, do:

    blink1-tool --id 1,3 --rgb 00FF00 --blink 3

A special case is `--id all` which will control all currently connected
blink(1) devices (up to 32).
This is great when you want to quickly set all blink(1)s to a color:

    blink1-tool --id all --red

Controlling multiple devices at once works for the color commands,
`--blink`, and `--playpattern`. Most other commands, like the color pattern
ones, act on only the first device given.


<a name="Aled"></a>
## Controlling individual LEDs with '--led'

A blink(1) mk2 or later has two RGB LEDs: one on top and one on the bottom.
The `--led` option (short form: `-l`) picks which one to change:
0 = both (the default), 1 = top, 2 = bottom.

    blink1-tool --led 1 --red     # top LED red
    blink1-tool --led 2 --blue    # bottom LED blue
    blink1-tool --led 0 --off     # both off

The `--led` option works with most, but not all, commands in blink1-tool.
For the color commands you can give a list of LEDs, which is handy
if you've attached an LED strip to a blink(1) mk2 (up to 18 LEDs):

    blink1-tool --led 1,3,5,7 --rgb 00FF00


<a name="Aeffects"></a>
## Built-in effects

A few canned effects are built in to `blink1-tool`. These run inside
`blink1-tool`, so the command doesn't return until the effect is done.

Random colors. This makes 20 random colors, a new one every 2 seconds:

    blink1-tool -t 2000 --random=20

Glimmer the two LEDs back and forth in a color (mk2+):

    blink1-tool --rgb ff9900 --glimmer=10

Chase a color around a strip of LEDs. The arguments are
"count,first LED,last LED" and a count of 0 runs forever:

    blink1-tool --rgb 00ffff --chase=5,3,18   # 5 times, on LEDs 3-18

Note the `=` in these three. Their arguments are optional, so the argument
must be attached with `=` and not a space. And like `--blink`, put the
effect command last, after `--rgb`.


<br>
<br>
<hr>
<br>
<br>


<a name="Ascript"></a>
## Scripting tips

- Add `-q` (`--quiet`) to mute the chatty status messages. Results you
  asked for, like from `--list` or `--playstate`, are still printed.
- `blink1-tool` exits with a non-zero status if no blink(1) is found, so
  scripts can check for that.
- Effects like `--blink` and `--playpattern` block until done. To have the
  blink(1) keep doing something after `blink1-tool` exits, use the color
  pattern stored in the blink(1). See [color patterns](#Apatt) below.
- If you want the features of `blink1-tool` over HTTP, see
  `blink1-tiny-server` in the blink1-tool repo.


<a name="A10"></a>
## Mac/Linux: Turn on one LED, then the other

This example uses the "-l" option to specify which LED to light.

    while [ 1 ] ; do
        blink1-tool -l 1 --red  && blink1-tool -l 2 --blue
        sleep 1
        blink1-tool -l 1 --blue && blink1-tool -l 2 --red
        sleep 1
    done


<a name="A11"></a>
## Windows: Turn on one LED, then the other

This is the same as above, but as a Windows batch file:

    @echo off
    REM Select your path to blink1-tool.exe

    SET PATH=%PATH%;c:\portable

    set /a "x = 0"
    :while
    if %x% leq 7 (
        echo " %x%
        set /a "x = x + 1"
        blink1-tool.exe -l 1 --red
        blink1-tool.exe -l 2 --blue
        timeout /T 1 > NUL

        blink1-tool.exe -l 1 --blue
        blink1-tool.exe -l 2 --red
        timeout /T 1 > NUL

        goto :while
    )
    endlocal


<a name="A12"></a>
## Make all blink(1)s blink orange 5 times

This example uses the "-d" option to specify which blink(1) to address.
The '-d' option takes the "id" value given by the "--list" command,
or "all" to mean all blink(1)s.

    % blink1-tool -d all --rgb FF9900 --blink 5


<a name="A13"></a>
## Turn all blink(1)s to the same color

    % blink1-tool -d all --rgb 255,0,255
    set dev:0:0 to rgb:0xff,0x00,0xff over 300 msec
    set dev:1:0 to rgb:0xff,0x00,0xff over 300 msec
    set dev:2:0 to rgb:0xff,0x00,0xff over 300 msec
    set dev:3:0 to rgb:0xff,0x00,0xff over 300 msec


<a name="A14"></a>
## Infinite rainbow using Bash shell

Use the "--hsb" command to specify colors by HSB (hue, saturation,
brightness) instead of the standard "--rgb" command.  Note that the
HSB-to-RGB conversion is done within blink1-tool, not in the blink(1) device.

    while [ 1 ]
      do
        for h in {0..255..16}
        do
          blink1-tool --hsb $h,255,255
          sleep 0.3
        done
      done


<a name="A15"></a>
## Infinite rainbow using Windows batch file

Here's the same idea in a Windows batch file:

    @echo off
    REM Select your path to blink1-tool.exe
    REM Use millisleep.exe from
    REM  http://www.elifulkerson.com/projects/millisleep.php
    REM to slow down to 0.3 seconds
    SET PATH=%PATH%;c:\portable
    set /a "x = 0"
    :while
        set /a "x = (x + 16) %% 256"
        blink1-tool --hsb %x%,255,255
        millisleep 300 > NUL
    goto :while
    endlocal


<br>
<br>
<hr>
<br>
<br>


<a name="Apatt"></a>
## About color patterns

Every blink(1) stores a color pattern: a list of "pattern lines", each
a color and a fade time. The blink(1) plays this pattern by itself,
with no computer needed. It's what you see when you plug a blink(1) into
a USB power supply.

The pattern you work with lives in RAM on the blink(1) and is lost when
unplugged, unless you save it to flash with `--savepattern`.

| device     | pattern lines in RAM | lines saved to flash |
| ---------- | -------------------- | -------------------- |
| mk1        | 12                   | 12                   |
| mk2        | 32                   | 16                   |
| mk3, mk4   | 32                   | 32                   |

Pattern positions are numbered starting from 0.


<a name="Aplay"></a>
## Play part of the color pattern

The `--play` command takes "play,start,end,count". A count of 0 means
play forever. Playing a sub-loop like this needs a mk2+.

Play the green part of the startup sequence 3 times:

    % blink1-tool --play 1,3,5,3
    playing color pattern from pos 3-5 (3 times)

Play the blue part of the startup sequence forever:

    % blink1-tool --play 1,6,8,0
    playing color pattern from pos 6-8 (0 times)

Play the whole thing:

    % blink1-tool --play 1

The `--play` command returns right away. The blink(1) does the playing.


<a name="Astop"></a>
## Stop playing

You can use either "--stop" or "--play 0" to stop the playing light pattern.
The latter may be more useful if you're using blink1-tool in a programmatic
context. Sending any color command also stops playing.

    % blink1-tool --stop
    % blink1-tool --play 0  # equivalent


<a name="Aplaystate"></a>
## Is blink(1) playing a color pattern?

    % blink1-tool --playstate
    playstate: playing:1 start-end:0-16 count:0 pos:4


<a name="Aplaywait"></a>
## Start pattern playing, wait for it to stop

    # play red & green part of default pattern 3 times
    % blink1-tool --play 1,0,5,3
    # wait for "playing" to go to zero before continuing
    % while [ `blink1-tool --playstate | cut -c 20` != 0 ]
      do
        echo "still playing"
      done
    # this executes when blink1-tool finishes playing
    echo "done!"


<a name="Apattstr"></a>
## Pattern strings: play, write, and read whole patterns

A pattern string describes a whole pattern in one line of text. It's the
same format used by the Blink1Control2 app. The format is:

    repeats,color1,secs1,led1,color2,secs2,led2,...

where "repeats" is how many times to play (0 = forever), each color is
a `#RRGGBB` hex code, "secs" is the time in seconds, and "led" is which LED
(0=both, 1=top, 2=bottom).  Colors in pattern strings must be hex codes,
not "255,0,255"-style or names.

To play a pattern string, use `--playpattern`. This plays a purple-green
flash 10 times:

    blink1-tool --playpattern '10,#ff00ff,0.5,0,#00ff00,0.5,0'

A police-car style pattern using both LEDs:

    blink1-tool -m 100 --playpattern \
      '6,#ff0000,0.3,1,#0000ff,0.3,2,#000000,0.1,0,#ff0000,0.3,2,#0000ff,0.3,1,#000000,0.1,0'

With `--playpattern`, the pattern is played by `blink1-tool`, not the
blink(1), so the command blocks until done and the pattern stops if you
stop `blink1-tool`. Each color is faded to using the `-m` fade time and held
for its "secs", so use a small `-m` for quick patterns. It also works with
`-d all` to play on several blink(1)s at once.

To instead store a pattern string in the blink(1) so it can play it by
itself, use `--writepattern`. The repeats value is ignored here, and "secs"
becomes each line's fade time. Lines not in your pattern string are left
alone, so clear the old pattern first:

    blink1-tool --clearpattern
    blink1-tool --writepattern '0,#ff00ff,0.5,0,#00ff00,0.5,0'
    blink1-tool --play 1,0,1,0   # play lines 0-1 forever

And to get the blink(1)'s current pattern back out as a pattern string,
say to keep as a backup or to paste into Blink1Control2:

    % blink1-tool --readpattern
    read pattern:
    {0,#ff00ff,0.50,0,#00ff00,0.50,0,#000000,0.00,0, ...


<a name="Adump"></a>
## Dump current (in RAM) light pattern

To look at the light pattern stored in a blink(1) one line at a time,
use the "--getpattline <n>" command.

    % for p in {0..15}
      do
        blink1-tool --getpattline $p
      done
    reading rgb at pos  0: r,g,b = 0xff,0x00,0x00 (0) ms:500
    reading rgb at pos  1: r,g,b = 0xff,0x00,0x00 (0) ms:500
    reading rgb at pos  2: r,g,b = 0x00,0x00,0x00 (0) ms:500
    reading rgb at pos  3: r,g,b = 0x00,0xff,0x00 (0) ms:500
    reading rgb at pos  4: r,g,b = 0x00,0xff,0x00 (0) ms:500
    reading rgb at pos  5: r,g,b = 0x00,0x00,0x00 (0) ms:500
    reading rgb at pos  6: r,g,b = 0x00,0x00,0xff (0) ms:500
    reading rgb at pos  7: r,g,b = 0x00,0x00,0xff (0) ms:500
    reading rgb at pos  8: r,g,b = 0x00,0x00,0x00 (0) ms:500
    reading rgb at pos  9: r,g,b = 0xff,0xff,0xff (0) ms:1000
    reading rgb at pos 10: r,g,b = 0x00,0x00,0x00 (0) ms:1000
    reading rgb at pos 11: r,g,b = 0xff,0xff,0xff (0) ms:500
    reading rgb at pos 12: r,g,b = 0x00,0x00,0x00 (0) ms:500
    reading rgb at pos 13: r,g,b = 0xff,0xff,0xff (0) ms:500
    reading rgb at pos 14: r,g,b = 0x00,0x00,0x00 (0) ms:1000
    reading rgb at pos 15: r,g,b = 0x00,0x00,0x00 (0) ms:1000

The number in parentheses is which LED the line is for (0 = both).


<a name="Arainbow"></a>
## Write a rainbow color pattern

The `--setpattline <n>` command writes a single pattern line, using the
color from `--rgb` or `--hsb`, the fade time from `-m`, and the LED from
`-l`.

This example only writes the color pattern to RAM, these changes are lost
if you unplug.  See below for how to save to flash.

    % for h in {0..255..16}
      do
        p=`expr $h / 16`
        blink1-tool --hsb $h,255,255 --setpattline $p
      done

    saving rgb: 0xff,0x00,0x00 @ 0, ms:300
    saving rgb: 0xff,0x60,0x00 @ 1, ms:300
    saving rgb: 0xff,0xc0,0x00 @ 2, ms:300
    saving rgb: 0xe1,0xff,0x00 @ 3, ms:300
    saving rgb: 0x81,0xff,0x00 @ 4, ms:300
    saving rgb: 0x21,0xff,0x00 @ 5, ms:300
    saving rgb: 0x00,0xff,0x3c @ 6, ms:300
    saving rgb: 0x00,0xff,0x9c @ 7, ms:300
    saving rgb: 0x00,0xff,0xfc @ 8, ms:300
    saving rgb: 0x00,0xa5,0xff @ 9, ms:300
    saving rgb: 0x00,0x45,0xff @ 10, ms:300
    saving rgb: 0x18,0x00,0xff @ 11, ms:300
    saving rgb: 0x78,0x00,0xff @ 12, ms:300
    saving rgb: 0xd8,0x00,0xff @ 13, ms:300
    saving rgb: 0xff,0x00,0xc9 @ 14, ms:300
    saving rgb: 0xff,0x00,0x69 @ 15, ms:300

    % blink1-tool --play 1


<a name="Asave"></a>
## Save color pattern to non-volatile flash

This copies the RAM pattern to flash, making it available on next power up.
Note that on a mk2 only the first 16 of 32 pattern lines are saved to flash.

    % blink1-tool --savepattern

To erase the pattern entirely, so the blink(1) stays dark when powered up:

    % blink1-tool --clearpattern ; blink1-tool --savepattern


<a name="Astartup"></a>
## Change what blink(1) does on power up

Normally a blink(1) plays its whole color pattern when it gets power but no
computer is talking to it. On mk3 and later (and mk2 with firmware v206+)
you can change that with `--setstartup`, which takes
"mode,start,end,count".

    blink1-tool --setstartup 1,5,7,10  # enable, play 5-7 loop 10 times
    blink1-tool --savepattern          # must do this to save to flash

    blink1-tool --getstartup           # see the current settings


<a name="Atickle"></a>
## Use 'servertickle' to alert if your computer dies

Servertickle is a watchdog timer in the blink(1). Once enabled, if the
blink(1) isn't "tickled" again within the time given by `-t`, it starts
playing its color pattern.

This will run infinitely, displaying green showing that things are okay,
and always keeping the blink(1) from playing its color pattern.
But if the computer hangs, then after 2 seconds (2000 msecs)
the color pattern will play.

    while [ 1 ]
      do
        blink1-tool --green   # all good
        blink1-tool -t 2000 --servertickle 1
        sleep 1
      done

On mk2+ you can pick which part of the color pattern is played.
The arguments are "on,stay,start,end".  This plays just pattern lines 2-3
when the timer goes off:

    blink1-tool -t 2000 --servertickle 1,1,2,3

To turn servertickle off:

    blink1-tool --servertickle 0


<a name="Anotes"></a>
## Store notes on a blink(1)

A blink(1) mk3 or later can store 10 short text notes (numbered 0-9, up to
50 characters each) in its flash memory. Use them to label what a
particular blink(1) is for, or to stash a bit of config that travels with
the device.

    % blink1-tool --writenote 1 --notestr 'hello there'
    % blink1-tool --readnote 1
    readnote: note 1: hello there
    % blink1-tool --readnotes    # reads all notes out
