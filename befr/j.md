# cahob

cahob is a TypeScript utility that inspects version strings for malformed survey issues and returns a precise exit code.

cahob - malformed survey for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cahob sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
cahob [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
cahob [repair] version #2: build metadata after + is ignored for precedence
cahob [pass] version #3: numeric pre-release identifiers compare numerically, others 
cahob [pass] version #4: pre-release versions sort before the release with the same c
cahob [repair] version #5: leading zeros in numeric fields are invalid
cahob [repair] version #6: a leading v is common in tags but not part of the semver gra
cahob [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
cahob [pass] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
