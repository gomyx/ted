# fupeb

fupeb checks version strings for semantic breakdown problems and prints a short, stable report you can diff in CI.

fupeb - semantic breakdown for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Running it

```sh
npx fupeb sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: build metadata after + is ignored for precedence. Also, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
fupeb [pass] version #1: build metadata after + is ignored for precedence
fupeb [note] version #2: pre-release versions sort before the release with the same c
fupeb [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
fupeb [repair] version #4: a leading v is common in tags but not part of the semver gra
fupeb [repair] version #5: numeric pre-release identifiers compare numerically, others 
fupeb [note] version #6: leading zeros in numeric fields are invalid
fupeb [note] version #7: build metadata after + is ignored for precedence
fupeb [pass] version #8: pre-release versions sort before the release with the same c
fupeb [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
