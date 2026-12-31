# nokuf

I wrote nokuf after the third time hsv metrics in color values broke a release; it is one Python file.

nokuf - hsv metrics for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Running it

```sh
python -m nokuf sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
nokuf [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
nokuf [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
nokuf [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
nokuf [pass] color #4: named CSS colors differ slightly from X11 names with the sam
nokuf [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
nokuf [note] color #6: alpha may be written as 0-1 or as a percentage
nokuf [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
nokuf [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nokuf only handles hsv metrics for color values. Anything else is left to other tools.
