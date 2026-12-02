---
title: How to Increment all Line Numbers in a File
date: 2026-12-02
description: The benefits of still using Perl
---

## The Situation

I had some Python code working on a custom `Line(int)` object. All of the 
line numbers had to be moved up by 9, for example

```py
[Line(11),
 Line(13),
 Line(14)]
```

would become the following.

```py
[Line(2),
 Line(4),
 Line(5)]
```

This is a perfect job for Perl. What I would need is to be able to match on 
the regex `Line\([0-9][0-9]?)` and then refer to the first capture group as a 
number (i.e. the `([0-9][0-9]?)`) and then subtract it by 9.

This would have been annoying to do with a standard find-and-replace operation and might be 
doeable with a Shell script:

- even then it would have been annoying;
- the Shell cannot access the first capture group `\1` programatically;
- even if it could, it would have to be interpretted as a number and then
  manipulated with a cursed `$(( ... - 9))` operation.

There is also the rabit hole of having to do file manipulation; not difficult, 
but just tedious. For example say we were working with Python, we would need:

1. to open the code file;
2. work on an updated copy of each line;
3. do the mathematical operation, working `re.Match` objects and casting;
4. write to the original code file in-place.

## The Solution: Perl

Enter Perl. With a command-line Perl script, it is possible to do all this 
work in one line without needing to write a whole script file.

```sh
perl -i -p -e 's/Line\(([0-9][0-9]?)/"Line(" . ($1 - 6)/eg' [file]
```

The command line flags tackle the IO:

- `-i` lets us edit `[file]` in-place;
- `-p` will print out each line in `[file]` after we have run our Perl commands;
- `-e` allows us to write Perl on the command line.

The true power is in the options of the substitute Perl command `s/.../.../eg`:

- `e` lets us evaluate the replacement string as if it were a Perl expression, 
  giving us the power to do mathematical manipulations;
  - this addresses the earlier concern of not being able to work with the first 
    capture group `$1` programatically;
  - Perl handles the casting for us so running `$1 - 6` will treat `$1` as if 
    it were an integer;
- `g` lets us run this replacement for all matches of the search Regex.
