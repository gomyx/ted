# hunuc

hunuc checks dates and durations for stratum findings problems and prints a short, stable report you can diff in CI.

hunuc - stratum findings for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx hunuc sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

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
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
hunuc [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
hunuc [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
hunuc [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
hunuc [pass] timestamp #4: adding a month to January 31 has no single right answer
hunuc [pass] timestamp #5: the IANA time zone database changes several times a year
hunuc [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
hunuc [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
hunuc [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
hunuc [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hunuc only handles stratum findings for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
