# pefod

pefod is a TypeScript utility that inspects DNS records for naa metrics issues and returns a precise exit code.

pefod - naa metrics for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pefod sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
pefod [pass] record #1: trailing dots make a name absolute; without one it may be co
pefod [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
pefod [pass] record #3: a CNAME cannot coexist with other records at the same name
pefod [repair] record #4: TXT records longer than 255 bytes are split into several str
pefod [repair] record #5: wildcard records do not match names that exist with other ty
pefod [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pefod only handles naa metrics for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
