# jeric

jeric is a TypeScript utility that inspects YAML documents for anchors rubric issues and returns a precise exit code.

jeric - anchors rubric for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jeric sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
jeric [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
jeric [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jeric [pass] document #3: anchors and aliases can expand exponentially (the billion la
jeric [repair] document #4: a document can hold several streams separated by ---
jeric [note] document #5: tabs are not allowed for indentation, only spaces
jeric [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jeric [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
jeric [pass] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jeric [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
