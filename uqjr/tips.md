# daloj

I wrote daloj after the third time edns inventory in DNS records broke a release; it is one TypeScript file.

daloj - edns inventory for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Running it

```sh
npx daloj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
daloj [note] record #1: a CNAME cannot coexist with other records at the same name
daloj [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
daloj [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
daloj [repair] record #4: trailing dots make a name absolute; without one it may be co
daloj [pass] record #5: wildcard records do not match names that exist with other ty
daloj [note] record #6: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

daloj only handles edns inventory for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
