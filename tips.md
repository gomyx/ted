# xoseq

I wrote xoseq after the third time alignment coverage in email addresses and headers broke a release; it is one Python file.

xoseq - alignment coverage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xoseq sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while header lines must be folded under 998 characters.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
xoseq [note] address #1: plus addressing (user+tag) is supported by many providers bu
xoseq [repair] address #2: header lines must be folded under 998 characters
xoseq [pass] address #3: a valid syntax says nothing about whether the mailbox exists
xoseq [note] address #4: internationalized addresses need SMTPUTF8 support end to end
xoseq [repair] address #5: the local part is case-sensitive by spec but almost never in
xoseq [pass] address #6: display names with commas must be quoted
xoseq [pass] address #7: plus addressing (user+tag) is supported by many providers bu
xoseq [pass] address #8: header lines must be folded under 998 characters
xoseq [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
