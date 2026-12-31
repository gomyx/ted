# goruh

goruh exists because secp256r1 breakdown on TLS certificates kept going wrong in our scripts.

goruh - secp256r1 breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m goruh sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
goruh [pass] certificate #1: intermediate certificates must be sent by the server; client
goruh [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
goruh [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
goruh [note] certificate #4: public certificate lifetimes are capped and keep getting sho
goruh [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
goruh [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
goruh [note] certificate #7: intermediate certificates must be sent by the server; client
goruh [repair] certificate #8: wildcards cover exactly one label, not sub-subdomains
goruh [pass] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
