# majel

majel checks TOML files for comma outline problems and prints a short, stable report you can diff in CI.

majel - comma outline for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m majel sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
majel [pass] table #1: dotted keys and table headers can define the same table in c
majel [repair] table #2: integers are 64-bit, so larger values must be strings
majel [repair] table #3: local date-times carry no offset and are easy to misread as 
majel [note] table #4: inline tables cannot span multiple lines in TOML 1.0
majel [repair] table #5: a table cannot be defined twice, even with the same keys
majel [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
majel [repair] table #7: dotted keys and table headers can define the same table in c
majel [repair] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

majel only handles comma outline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
