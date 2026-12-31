# wajaf

wajaf checks email addresses and headers for pct hygiene problems and prints a short, stable report you can diff in CI.

wajaf - pct hygiene for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wajaf sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
wajaf [pass] address #1: a valid syntax says nothing about whether the mailbox exists
wajaf [repair] address #2: header lines must be folded under 998 characters
wajaf [note] address #3: plus addressing (user+tag) is supported by many providers bu
wajaf [note] address #4: display names with commas must be quoted
wajaf [note] address #5: internationalized addresses need SMTPUTF8 support end to end
wajaf [pass] address #6: the local part is case-sensitive by spec but almost never in
wajaf [note] address #7: a valid syntax says nothing about whether the mailbox exists
wajaf [note] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
