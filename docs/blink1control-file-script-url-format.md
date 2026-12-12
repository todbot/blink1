Blink1Control2 File / Script / URL output format
================================================

[Blink1Control2](https://github.com/todbot/Blink1Control2) can get colors
and color patterns to play from several kinds of event sources that you
provide:

  - text files  (e.g. "somefile.txt")
  - executed scripts / programs (e.g. "myscript.sh", "serverquery.py")
  - URLs (e.g. "https://example.com/color.txt")

For all three, Blink1Control2 periodically reads the file, runs the script,
or fetches the URL, and looks in the resulting text for a color or a
pattern to play. This document describes what that text can be.

In this document:

* [Parse output as...](#parse-output-as)
* [Parse output as color](#parse-output-as-color)
* [Parse output as pattern name](#parse-output-as-pattern-name)
* [Parse output as JSON](#parse-output-as-json)
* [Meta-patterns](#meta-patterns)
* [Things to know](#things-to-know)

For ready-to-use example files and scripts, see the
[Blink1Control2 examples](https://github.com/todbot/Blink1Control2/tree/main/docs/examples).


## Parse output as...

When you set up a File, Script, or URL event source in Blink1Control2,
you pick how the text should be read with "Parse output as".
There are three choices, and each looks for something different:

| Parse output as | Looks for                         | Example text            |
| --------------- | --------------------------------- | ----------------------- |
| color           | a color somewhere in the text     | `#ff9900`               |
| pattern name    | `pattern:` and a pattern name     | `pattern: policecar`    |
| JSON            | JSON with a "pattern" or "color"  | `{"color": "#ff9900"}`  |

If your text is in one format but the event source is set to parse another,
nothing will happen and the event log will show an error like "no color
found" or "no pattern".


## Parse output as color

Finds the first hex color code in the text and turns the blink(1) that
color.  A hex color code is a '#' followed by 6 hexadecimal digits,
like `#ff9900`, or by 3 hexadecimal digits, like `#f90`. Any other text is
ignored.

Example 1:
```
#008899
```

Example 2:
```
This is a text file with some text.
And here's another line.
Here is a color code #ff3399 inside a block of text.
And here is another "#123999" in quotes.
```

In example 2, the color used is `#ff3399` because it is the first one.

You can also use a color name by writing `color:` followed by the name.
The name must be followed by a space or a newline, so if it is the last
thing in a file, make sure the file ends with a newline.

Example 3:
```
color: orange
```

Color names are the standard
[CSS color names](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color).


## Parse output as pattern name

Looks for the text `pattern:` followed by the name of a color pattern, and
plays that pattern. The name can be any of the patterns in Blink1Control2,
either the built-in ones or ones you've made.

The pattern name is everything after `pattern:` to the end of that line,
so don't put anything else on that line. Double-quotes around the name are
optional. Any other lines are ignored.

Example 1:
```
pattern: groovy
```

Example 2:
```
Some other text can go here.
pattern: "red flash"
And here too.
```

Pattern names must match exactly, including upper & lowercase.

Instead of a pattern name, you can also use a
[meta-pattern](#meta-patterns), like this one that blinks red 5 times:

Example 3:
```
pattern: ~blink:red-5
```


## Parse output as JSON

The text must be a single valid JSON object with either a "pattern" key or
a "color" key. Any other keys are ignored. If both are present,
"pattern" is used.

If you're having trouble, check your JSON with something like
https://jsonlint.com/

A color, which can be a hex color code or a CSS color name:

Example 1:
```
{
  "color": "#FF00FF"
}
```

Example 2:
```
{ "color": "orange" }
```

A pattern, which can be a pattern name or a [meta-pattern](#meta-patterns):

Example 3:
```
{ "pattern": "red flash" }
```

Example 4:
```
{
  "pattern": "policecar",
  "comment": "should trigger policecar pattern"
}
```

Example 5:
```
{ "pattern": "~blink:yellow-3" }
```


## Meta-patterns

Anywhere a pattern name can be used, you can instead use a "meta-pattern":
a special name starting with `~` that makes a pattern on the spot, with no
need to create it in Blink1Control2 first.

| Meta-pattern | Example | What it does |
| --- | --- | --- |
| `#{hexcolor}` | `#ff0033` | change to a color |
| `~off` | `~off` | stop all patterns, turn blink(1) off |
| `~blink:{color}-{count}` | `~blink:red-3` | blink a color some number of times |
| `~blink:{color}-{count}-{secs}` | `~blink:#ff00ff-5-0.2` | same, and set the on & off time |
| `~pattern:{name}:{patternstring}` | `~pattern:bob:3,#ff00ff,0.5,0` | make a new pattern and play it |
| `~pattern-play:{name}` | `~pattern-play:policecar` | play a pattern, same as using its name |
| `~pattern-stop:{name}` | `~pattern-stop:policecar` | stop a pattern |

The pattern string used by `~pattern` is a number of repeats (0 = forever)
followed by a "color,seconds,LED" triplet for each step of the pattern,
where LED is 0 for both LEDs, 1 for the top one, or 2 for the bottom one.

So this file would play a green-yellow-red stoplight pattern twice:

```
pattern: ~pattern:stoplight:2,#00ff00,1,0,#ffff00,1,0,#ff0000,1,0
```

For all the details on meta-patterns and pattern strings, see
[Color patterns and meta-patterns](https://github.com/todbot/Blink1Control2/blob/main/docs/patterns.md)
in the Blink1Control2 docs.


## Things to know

- Only the first 200 characters of the text are looked at, so put the color
  or pattern near the top.
- By default the color or pattern is triggered every time the event source
  is checked. For patterns, that means the pattern starts over at every
  check. To trigger only when the text has changed, check "Trigger on new
  values only".
- Scripts must print to standard output. Use the "Test" button in the
  event source dialog to see what Blink1Control2 gets from your file,
  script, or URL.
- When a pattern ends, the blink(1) stays at the pattern's last color.
  To turn the blink(1) off, send `#000000` or `~off`.
- The MQTT event source understands these same three formats.
