# risuc

risuc exists because octet sanity on version strings kept going wrong in our scripts.

risuc - octet sanity for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx risuc sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
risuc [pass] version #1: leading zeros in numeric fields are invalid
risuc [note] version #2: pre-release versions sort before the release with the same c
risuc [repair] version #3: numeric pre-release identifiers compare numerically, others 
risuc [pass] version #4: build metadata after + is ignored for precedence
risuc [repair] version #5: a leading v is common in tags but not part of the semver gra
risuc [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
risuc [pass] version #7: leading zeros in numeric fields are invalid
risuc [note] version #8: pre-release versions sort before the release with the same c
risuc [repair] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

risuc only handles octet sanity for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
