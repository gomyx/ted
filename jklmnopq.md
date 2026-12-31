# nuhan

I wrote nuhan after the third time strings rubric in TOML files broke a release; it is one Python file.

nuhan - strings rubric for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nuhan sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while a table cannot be defined twice, even with the same keys.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
nuhan [note] table #1: inline tables cannot span multiple lines in TOML 1.0
nuhan [note] table #2: a table cannot be defined twice, even with the same keys
nuhan [pass] table #3: local date-times carry no offset and are easy to misread as 
nuhan [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
nuhan [note] table #5: dotted keys and table headers can define the same table in c
nuhan [note] table #6: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
