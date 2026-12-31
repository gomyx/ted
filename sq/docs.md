# panav

panav is a TypeScript utility that inspects measured quantities for hectare recap issues and returns a precise exit code.

panav - hectare recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx panav sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/ted
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
panav [note] quantity #1: dimensionless ratios still need a stated base to compare
panav [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
panav [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
panav [note] quantity #4: US customary and imperial gallons differ by about 20 percent
panav [note] quantity #5: floating-point rounding makes repeated unit conversion drift
panav [note] quantity #6: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

panav only handles hectare recap for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

panav only handles hectare recap for measured quantities. Anything else is left to other tools.
