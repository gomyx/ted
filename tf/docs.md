# pagah

pagah exists because sigalg scorecard on TLS certificates kept going wrong in our scripts.

pagah - sigalg scorecard for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m pagah sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
pagah [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
pagah [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
pagah [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
pagah [repair] certificate #4: intermediate certificates must be sent by the server; client
pagah [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
pagah [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
pagah [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
pagah [note] certificate #8: public certificate lifetimes are capped and keep getting sho
pagah [note] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
