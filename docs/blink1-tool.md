blink1-tool command-line API
============================

`blink1-tool` is the command-line program for controlling blink(1).
It lives in the [blink1-tool repo](https://github.com/todbot/blink1-tool),
with pre-built downloads on its
[releases page](https://github.com/todbot/blink1-tool/releases).

For example usage, see [blink1-tool-tips.md](blink1-tool-tips.md).

The below is the output of `blink1-tool --help`, from blink1-tool v2.7.0.
Run it yourself to see what your version supports.

```
Usage:
  blink1-tool <cmd> [options]
where <cmd> is one of:
  --list                      List connected blink(1) devices
  --rgb=<red>,<green>,<blue>  Fade to RGB value
  --rgb=[#]RRGGBB             Fade to RGB value, as hex color code
  --hsb=<hue>,<sat>,<bri>     Fade to HSB value
  --blink <numtimes>          Blink on/off (use --rgb to blink a color)
  --flash <numtimes>          Flash on/off (same as blink)
  --on | --white              Turn blink(1) full-on white
  --off                       Turn blink(1) off
  --red                       Turn blink(1) red
  --green                     Turn blink(1) green
  --blue                      Turn blink(1) blue
  --cyan                      Turn blink(1) cyan (green + blue)
  --magenta                   Turn blink(1) magenta (red + blue)
  --yellow                    Turn blink(1) yellow (red + green)
  --lastcolor, --rgbread      Read last RGB color sent (post gamma-correction)
  --setpattline <pos>         Write pattern RGB val at pos (--rgb/hsb to set)
  --getpattline <pos>         Read pattern RGB value at pos
  --savepattern               Save RAM color pattern to flash (mk2+)
  --clearpattern              Erase RAM color pattern
  --play <1/0,pos>            Start playing color pattern (at pos)
  --play <1/0,start,end,cnt>  Play color pattern sub-loop (mk2+)
  --playstate                 Return current status of pattern playing (mk2+)
  --playpattern <patternstr>  Play Blink1Control pattern string in blink1-tool
  --writepattern <patternstr> Write Blink1Control pattern string to blink(1)
  --readpattern               Download full blink(1) patt as Blink1Control str
  --servertickle <1/0>[,1/0,start,end] Turn on/off servertickle (w/on/off, uses -t msec)
  --chase, --chase=<num,start,stop> Multi-LED chase effect. <num>=0 runs forever
  --random, --random=<num>    Flash a number of random colors, num=1 if omitted
  --glimmer, --glimmer=<num>  Glimmer a color with --rgb (num times)
 Nerd functions:
  --fwversion                 Display blink(1) firmware version
  --version                   Display blink1-tool version info
  --setstartup                Set startup parameters (v206+,mk3)
  --getstartup                Get startup parameters (v206+,mk3)
  --gobootload                Enable bootloader (mk3 only)
  --lockbootload              Lock bootloader (mk3 only)
  --getid                     Get unique id (mk3 only)
and [options] are:
  -d dNums --id all|deviceIds Use these blink(1) ids (from --list)
  -g -nogamma                 Disable autogamma correction
  -b b --brightness b         Set brightness (0=use real vals, 1-255 scaled)
  -m ms,   --millis=millis    Set millisecs for color fading (default 300)
  -q, --quiet                 Mutes all stdout output (supercedes --verbose)
  -t ms,   --delay=millis     Set millisecs between events (default 500)
  -l <led>, --led=<led>       Which LED to use, 0=all/1=top/2=bottom (mk2+)
  --ledn 1,3,5,7              Specify a list of LEDs to light
  -v, --verbose               verbose debugging msgs

Examples:
  blink1-tool -m 100 --rgb=255,0,255    # Fade to #FF00FF in 0.1 seconds
  blink1-tool -t 2000 --random=100      # Every 2 seconds new random color
  blink1-tool --led 2 --random=100      # Random colors on both LEDs
  blink1-tool --rgb 0xff,0x00,0x00 --blink 3  # blink red 3 times
  blink1-tool --rgb '#FF9900'           # Make blink1 pumpkin orange
  blink1-tool --rgb FF9900 --led 2      # Make blink1 orange on lower LED
  blink1-tool --chase=5,3,18            # Chase pattern 5 times, on leds 3-18

Pattern Examples:
  # Play purple-green flash 10 times (pattern runs in blink1-tool so blocks)
  blink1-tool --playpattern '10,#ff00ff,0.1,0,#00ff00,0.1,0'
  # Change the 2nd color pattern line to #112233 with a 0.5 sec fade
  blink1-tool -m 500 --rgb 112233 --setpattline 1
  # Erase all lines of the color pattern and save to flash
  blink1-tool --clearpattern ; blink1-tool --savepattern

Servertickle Examples:
  # Enable servertickle to play pattern after 2 seconds
  # (Keep issuing this command within 2 seconds to prevent it firing)
  blink1-tool -t 2000 --servertickle 1
  # Enable servertickle after 2 seconds, play sub-pattern 2-3
  blink1-tool -t 2000 --servertickle 1,1,2,3

Setting Startup Params Examples (mk2 v206+ & mk3 only):
  blink1-tool --setstartup 1,5,7,10  # enable, play 5-7 loop 10 times
  blink1-tool --savepattern          # must do this to save to flash

User notes (mk3 only):
  blink1-tool --writenote 1 --notestr 'hello there'
  blink1-tool --readnote 1
  blink1-tool --readnotes    # reads all notes out


Notes:
 - To blink a color with specific timing, specify 'blink' command last:
   blink1-tool -t 200 -m 100 --rgb ff00ff --blink 5
 - If using several blink(1)s, use '-d all' or '-d 0,2' to select 1st,3rd:
   blink1-tool -d all -t 50 -m 50 -rgb 00ff00 --blink 10
```

Not shown in the help text:

- `--stop` stops a playing color pattern. Same as `--play 0`.
- `--rgb` also takes HTML color names (`--rgb orange`) and 3-digit hex
  codes (`--rgb '#f80'`). These need v2.7.0 or later.
- The last command on the line wins, so put `--blink`, `--glimmer`, etc.
  after `--rgb`.
- "mk3 only" really means "mk3 or later".
- On Linux there is one more command, `--add_udev_rules`, which installs
  the udev rules that let non-root users access blink(1).
- The `--eeread` and `--eewrite` commands of older versions are gone.
  They only ever worked on the original mk1 blink(1).
