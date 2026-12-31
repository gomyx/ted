# tekoc

tekoc is a TypeScript utility that inspects dates and durations for transition sanity issues and returns a precise exit code.

tekoc - transition sanity for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx tekoc sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
tekoc [repair] timestamp #1: adding a month to January 31 has no single right answer
tekoc [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
tekoc [note] timestamp #3: the IANA time zone database changes several times a year
tekoc [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
tekoc [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
tekoc [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
tekoc [note] timestamp #7: adding a month to January 31 has no single right answer
tekoc [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
tekoc [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tekoc only handles transition sanity for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
