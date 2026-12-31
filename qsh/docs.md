# fokof

fokof is a TypeScript utility that inspects dates and durations for transition rollup issues and returns a precise exit code.

fokof - transition rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, the IANA time zone database changes several times a year.

## Running it

```sh
npx fokof sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
fokof [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
fokof [pass] timestamp #2: the IANA time zone database changes several times a year
fokof [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
fokof [note] timestamp #4: adding a month to January 31 has no single right answer
fokof [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
fokof [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
fokof [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
fokof [pass] timestamp #8: the IANA time zone database changes several times a year
fokof [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fokof only handles transition rollup for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
