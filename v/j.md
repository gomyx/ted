# lubow

lubow is a TypeScript utility that inspects DNS records for formerr checkup issues and returns a precise exit code.

lubow - formerr checkup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lubow sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
lubow [pass] record #1: TXT records longer than 255 bytes are split into several str
lubow [note] record #2: trailing dots make a name absolute; without one it may be co
lubow [pass] record #3: wildcard records do not match names that exist with other ty
lubow [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
lubow [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
lubow [repair] record #6: a CNAME cannot coexist with other records at the same name
lubow [repair] record #7: TXT records longer than 255 bytes are split into several str
lubow [pass] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lubow only handles formerr checkup for DNS records. Anything else is left to other tools.
