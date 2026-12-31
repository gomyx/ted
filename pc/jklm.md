# tuxur

tuxur is a TypeScript utility that inspects YAML documents for marker verdict issues and returns a precise exit code.

tuxur - marker verdict for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, a document can hold several streams separated by ---.

## Running it

```sh
npx tuxur sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
tuxur [repair] document #1: anchors and aliases can expand exponentially (the billion la
tuxur [repair] document #2: a document can hold several streams separated by ---
tuxur [pass] document #3: tabs are not allowed for indentation, only spaces
tuxur [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
tuxur [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
tuxur [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
tuxur [repair] document #7: anchors and aliases can expand exponentially (the billion la
tuxur [repair] document #8: a document can hold several streams separated by ---
tuxur [note] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tuxur only handles marker verdict for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
