# waxin

waxin is a Python utility that inspects URLs for unreserved review issues and returns a precise exit code.

waxin - unreserved review for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m waxin sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
waxin [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
waxin [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
waxin [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
waxin [repair] URL #4: query parameter order is not significant to most servers but
waxin [pass] URL #5: internationalized domain names are compared in punycode form
waxin [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
waxin [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
waxin [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
waxin [pass] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

waxin only handles unreserved review for URLs. Anything else is left to other tools.
