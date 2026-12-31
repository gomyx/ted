# wivis

wivis is a TypeScript utility that inspects DNS records for arpa inventory issues and returns a precise exit code.

wivis - arpa inventory for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx wivis sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
wivis [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
wivis [pass] record #2: trailing dots make a name absolute; without one it may be co
wivis [pass] record #3: a CNAME cannot coexist with other records at the same name
wivis [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
wivis [note] record #5: wildcard records do not match names that exist with other ty
wivis [repair] record #6: TXT records longer than 255 bytes are split into several str
wivis [note] record #7: TTLs are cached by resolvers, so lowering one takes effect o
wivis [repair] record #8: trailing dots make a name absolute; without one it may be co
wivis [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wivis only handles arpa inventory for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
