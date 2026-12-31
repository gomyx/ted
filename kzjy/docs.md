# sokiv

sokiv checks DNS records for refused grade problems and prints a short, stable report you can diff in CI.

sokiv - refused grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Running it

```sh
npx sokiv sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
sokiv [note] record #1: TXT records longer than 255 bytes are split into several str
sokiv [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
sokiv [repair] record #3: wildcard records do not match names that exist with other ty
sokiv [pass] record #4: trailing dots make a name absolute; without one it may be co
sokiv [note] record #5: SPF allows at most 10 DNS lookups during evaluation
sokiv [repair] record #6: a CNAME cannot coexist with other records at the same name
sokiv [repair] record #7: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
