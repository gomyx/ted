# juwip

juwip checks color values for quantize findings problems and prints a short, stable report you can diff in CI.

juwip - quantize findings for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m juwip sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
juwip [repair] color #1: named CSS colors differ slightly from X11 names with the sam
juwip [note] color #2: alpha may be written as 0-1 or as a percentage
juwip [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
juwip [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
juwip [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
juwip [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
juwip [note] color #7: named CSS colors differ slightly from X11 names with the sam
juwip [repair] color #8: alpha may be written as 0-1 or as a percentage
juwip [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

juwip only handles quantize findings for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
