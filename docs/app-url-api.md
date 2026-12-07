
URL API for blink(1) Applications
=================================
version 1.2 -- 20261207 -- Tod Kurt

The [Blink1Control2](https://github.com/todbot/Blink1Control2) app contains
an embedded webserver. The webserver has this API to let you control
blink(1) devices via HTTP REST API.

You can also get this API without the app:

* [`node-blink1-server`](https://www.npmjs.com/package/node-blink1-server)
-- The same webserver that's in Blink1Control2

* [`blink1-tiny-server`](https://github.com/todbot/blink1-tool/blob/main/server/README.md)
-- Tiny webserver written in C, with an API that tries to match. See its
README for what it supports

In this document:

* [Overview](#overview)
* [Common Query Args](#common-query-args)
* [URL Summary](#url-summary)
* [URL Command Reference](#url-command-reference)
* [Removed URLs](#removed-urls)

Also see the [step-by-step examples](app-url-api-examples.md).


## Overview

To start the webserver, do one of these:

* In Blink1Control2, open Preferences (the gear icon) and check
"Start API server"
* Without the app, run `npx node-blink1-server`

Then to try it out, go to <http://localhost:8934/blink1/red> in a web browser.

Some things to know:

* All commands are HTTP GET requests.
* Responses are JSON. The "status" key says how the command went. Errors are
also in "status", with a normal HTTP 200 response, e.g.
`"pattern play: no pattern with that name"`.
* A blink(1) isn't needed to try it out. Commands act the same without one.
* Normally only programs on the same computer can use it. To let others on
your network use it, set the API server's host to "any" in Preferences.
For `node-blink1-server`, use `--host 0.0.0.0`. There's no password, so
anyone on your network can then control your blink(1).


## Common Query Args

Many commands take these. All are optional, except `rgb` for `fadeToRGB`.

* `rgb` -- color as a hex code (e.g. "#ff00ff") or a name (e.g. "orange").
In URLs, write `#` as `%23` or leave it out

* `time` -- time in seconds (e.g. "0.8")

* `millis` -- time in milliseconds (e.g. "800"), instead of `time`

* `ledn` -- which LED to control: 0=all, 1=LED A (top), 2=LED B (bottom).
Default is 0

* `id` -- serial number of the blink(1) to control, if you have more than one.
Can also be written as `blink1_id`

The `id` is one of the "blink1_serialnums" that `/blink1/id` returns.
It's not the "blink1_id" it returns, which is for IFTTT.


## URL Summary

Base URL: `http://localhost:8934/blink1`


### Direct blink(1) control

* `/blink1/id`
-- List blink(1) serial numbers (if any) and blink1_id

* `/blink1/enumerate`
-- Look for blink(1) devices again and list them

* `/blink1/fadeToRGB`
-- Fade blink(1) to a color

* `/blink1/on`
-- Stop pattern playback and set blink(1) to white

* `/blink1/off`
-- Stop pattern playback and turn blink(1) off

* `/blink1/red`, `/blink1/green`, `/blink1/blue`,
`/blink1/cyan`, `/blink1/yellow`, `/blink1/magenta`
-- Stop pattern playback and set blink(1) to that color

* `/blink1/random`
-- Set blink(1) to a random color

* `/blink1/blink`
-- Blink a color some number of times

* `/blink1/lastColor`
-- Return the last color sent to blink(1)


### Color Patterns

A color pattern is a named list of RGB colors and times between colors,
and how many times to repeat them.

* `/blink1/patterns` or `/blink1/pattern`
-- List color patterns

* `/blink1/pattern/play`
-- Play a color pattern

* `/blink1/pattern/stop`
-- Stop a color pattern, or all of them

* `/blink1/pattern/queue`
-- List color patterns waiting to resume playing

* `/blink1/pattern/add`
-- Add a color pattern

* `/blink1/pattern/del`
-- Delete a color pattern


## URL Command Reference

`/blink1/id`
------------
__Description:__ List blink(1) devices.
Also show "blink1_id" used as identifier with IFTTT web service.
`/blink1` does the same thing.

__Query args:__ -none-

__Example:__

`http://localhost:8934/blink1/id`

__Response:__

With no blink(1):

    {
      "blink1_serialnums": [],
      "blink1_id": "3D52B69200000000",
      "status": "blink1 id"
    }

With blink(1) plugged in:

    {
      "blink1_serialnums": [
        "01AA1A23"
      ],
      "blink1_id": "3D52B69201AA1A23",
      "status": "blink1 id"
    }


`/blink1/enumerate`
-------------------
__Description:__ Look for blink(1) devices again and list them.
It takes about half a second to reconnect to them. Until then, the blink(1)
won't respond to commands, and "blink1_id" ends in zeros.

__Query args:__ -none-

__Example:__

`http://localhost:8934/blink1/enumerate`

__Response:__

    {
      "blink1_serialnums": [
        "01AA1A23"
      ],
      "blink1_id": "3D52B69200000000",
      "status": "blink1 enumerate"
    }


`/blink1/fadeToRGB`
-------------------
__Description:__ Fade blink(1) to a color.
If a pattern is playing, it keeps playing and will change the color again.

__Query args:__

* `rgb` -- color to fade to
* `time` or `millis` -- how long the fade takes. Default is 0.1 seconds
* `ledn` -- LED to control
* `id` -- serial number of blink(1) to control

__Example:__

`http://localhost:8934/blink1/fadeToRGB?rgb=%23FF00FF&time=2.7`

__Response:__

    {
      "blink1_serialnums": [
        "01AA1A23"
      ],
      "lastColor": "#ff00ff",
      "lastTime": 2.7,
      "lastMillis": 2700,
      "lastLedn": 0,
      "cmd": "fadeToRGB",
      "status": "success"
    }

If the color isn't valid, nothing changes and "status" is
`"bad hex color specified"` and the color.


`/blink1/on` and `/blink1/off`
------------------------------
__Description:__ Stop all patterns and set blink(1) to white, or turn it off.

__Query args:__

* `id` -- serial number of blink(1) to control

__Example:__

`http://localhost:8934/blink1/off`

__Response:__

    {
      "status": "blink1 off",
      "rgb": "#000000"
    }


`/blink1/red` and other colors
------------------------------
__Description:__ Stop all patterns and set blink(1) to a color: `red`,
`green`, `blue`, `cyan`, `yellow`, or `magenta`.
For other colors, use `/blink1/fadeToRGB`.

__Query args:__

* `time` or `millis` -- how long the fade takes. Default is 0.1 seconds
* `ledn` -- LED to control
* `id` -- serial number of blink(1) to control

__Example:__

`http://localhost:8934/blink1/red`

__Response:__

    {
      "status": "blink1 red",
      "rgb": "#ff0000"
    }


`/blink1/random`
----------------
__Description:__ Set blink(1) to a random color.
If a pattern is playing, it keeps playing and will change the color again.

__Query args:__

* `time` or `millis` -- how long the fade takes. Default is 0.1 seconds
* `ledn` -- LED to control
* `id` -- serial number of blink(1) to control

__Example:__

`http://localhost:8934/blink1/random`

__Response:__

    {
      "status": "blink1 random",
      "rgb": "#05F058"
    }


`/blink1/blink`
---------------
__Description:__ Blink a color some number of times.

__Query args:__

* `rgb` -- color to blink. Default is white
* `count` -- number of times to blink. Default is 3
* `time` or `millis` -- how long to be on, and then off, for each blink.
Default is 0.5 seconds
* `id` -- serial number of blink(1) to control

__Example:__

`http://localhost:8934/blink1/blink?rgb=%23FF0000&count=5&time=0.3`

__Response:__

    {
      "status": "blink1 blink",
      "rgb": "#ff0000",
      "count": 5,
      "millis": 300
    }


`/blink1/lastColor`
-------------------
__Description:__ Return last color sent to blink(1).

__Query args:__

* `ledn` -- which LED's color to return. If 0, returns LED A's color
* `id` -- serial number of blink(1)

__Example:__

`http://localhost:8934/blink1/lastColor`

__Response:__

    {
      "blink1_serialnums": [
        "01AA1A23"
      ],
      "lastColor": "#ff00ff",
      "lastLedn": 0,
      "cmd": "lastColor",
      "status": "success"
    }


`/blink1/patterns` or `/blink1/pattern`
---------------------------------------
__Description:__ List color patterns, both ones that have been added and
built-in ones. Built-in patterns have "locked" set to true.

__Query args:__ -none-

__Example:__

`http://localhost:8934/blink1/patterns`

__Response:__

    {
      "status": "pattern results",
      "patterns": [
        {
          "name": "blink3_red",
          "id": "blink3_red",
          "pattern": "3,#FF0033,1.3,0,#000000,1,0",
          "repeats": 3,
          "playing": false
        },
        {
          "name": "red flash",
          "id": "redflash",
          "pattern": "9,#ff0000,0.5,0,#000000,0.5,0",
          "repeats": 9,
          "playing": false,
          "locked": true
        },
        ...
      ]
    }


`/blink1/pattern/play`
----------------------
__Description:__ Play a color pattern.

__Query args:__

* `pname` -- name of color pattern to play. Can also be written as `name`
* `id` -- serial number of blink(1) to play it on

The name can also be a
[meta-pattern](https://github.com/todbot/Blink1Control2/blob/main/docs/patterns.md),
which makes a new pattern on the spot. For example, `~blink:red-3`
blinks red 3 times and `~pattern:bob:3,%23ff00ff,0.5,0,%23000000,0.5,0`
plays a pattern without needing to add it first.

__Example:__

`http://localhost:8934/blink1/pattern/play?pname=blink3_red`

`http://localhost:8934/blink1/pattern/play?pname=~blink:red-3`

__Response:__

    {
      "status": "pattern play: playing blink3_red",
      "pname": "blink3_red"
    }


`/blink1/pattern/stop`
----------------------
__Description:__ Stop a color pattern, or all of them.
This doesn't turn off the blink(1). For that, use `/blink1/off`.

__Query args:__

* `pname` -- name of color pattern to stop. If not given, stops all patterns.
Can also be written as `name`

__Example:__

`http://localhost:8934/blink1/pattern/stop?pname=blink3_red`

`http://localhost:8934/blink1/pattern/stop`

__Response:__

    {
      "status": "pattern stop: stopping blink3_red",
      "pname": "blink3_red"
    }


`/blink1/pattern/queue`
-----------------------
__Description:__ List color patterns that were interrupted by another pattern
and will resume when it's done. This only happens if "Pattern play serialize"
is checked in Blink1Control2's Preferences, which it normally is.

__Query args:__ -none-

__Example:__

`http://localhost:8934/blink1/pattern/queue`

__Response:__

    {
      "status": "pattern queue results",
      "queue": [
        {
          "source": "api",
          "blink1Id": "",
          "pname": "policecar"
        }
      ]
    }


`/blink1/pattern/add`
---------------------
__Description:__ Add a color pattern. If you've already added one with the
same name, it's replaced. Blink1Control2 saves added patterns, but
`node-blink1-server` forgets them when it exits.

__Query args:__

* `pname` -- name of color pattern to add. Can also be written as `name`
* `pattern` -- color pattern definition in string format

    pattern format: "repeats,color1,color1time,ledn1,color2,color2time,ledn2,..."

    where:

    - "repeats" is how many times to run the pattern, 0 = forever
    - "colorN" is a hex string version of a color, e.g. "#FF0033".
      The "#" is required, written as `%23`
    - "colorNtime" is the time in seconds until the next color, e.g. 1.3.
      Half of it is spent fading to this color
    - "lednN" is which LED on the blink(1) to target: 0=all, 1=top, 2=bottom

__Example:__

`http://localhost:8934/blink1/pattern/add?pname=blink3_red&pattern=3,%23FF0033,1.3,0,%23000000,1.0,0`

__Response:__

    {
      "pattern": {
        "name": "blink3_red",
        "id": "blink3_red",
        "pattern": "3,#FF0033,1.3,0,#000000,1,0",
        "repeats": 3,
        "playing": false
      },
      "status": "pattern add: pattern 'blink3_red' added"
    }


`/blink1/pattern/del`
---------------------
__Description:__ Delete a color pattern. If it's playing, stop it first.
Built-in patterns can't be deleted.

__Query args:__

* `pname` -- name of color pattern to delete. Can also be written as `name`

__Example:__

`http://localhost:8934/blink1/pattern/del?pname=blink3_red`

__Response:__

    {
      "status": "pattern 'blink3_red' deleted"
    }


## Removed URLs

These were in the original Blink1Control app but aren't in the current one,
mostly for security reasons.

* `/blink1/input/...` and `/blink1/inputs`
-- Use the "Event Sources" tab in Blink1Control2 instead

* `/blink1/pattern/stopall`
-- Use `/blink1/pattern/stop` with no `pname` instead

* `/blink1/pattern/delall`

* `/blink1/regenerateblink1id`
-- Edit "HostId" in Blink1Control2's Preferences instead

* `/blink1/logging`
