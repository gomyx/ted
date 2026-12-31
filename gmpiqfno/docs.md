# budoj

budoj checks color values for blend roster problems and prints a short, stable report you can diff in CI.

budoj - blend roster for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m budoj sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
budoj [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
budoj [pass] color #2: named CSS colors differ slightly from X11 names with the sam
budoj [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
budoj [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
budoj [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
budoj [note] color #6: alpha may be written as 0-1 or as a percentage
budoj [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
budoj [pass] color #8: named CSS colors differ slightly from X11 names with the sam
budoj [repair] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

budoj only handles blend roster for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
