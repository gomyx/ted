# kilic

kilic is a Python utility that inspects TOML files for emptyarr sanity issues and returns a precise exit code.

kilic - emptyarr sanity for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kilic sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
kilic [pass] table #1: a table cannot be defined twice, even with the same keys
kilic [repair] table #2: local date-times carry no offset and are easy to misread as 
kilic [note] table #3: dotted keys and table headers can define the same table in c
kilic [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
kilic [note] table #5: integers are 64-bit, so larger values must be strings
kilic [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kilic only handles emptyarr sanity for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
