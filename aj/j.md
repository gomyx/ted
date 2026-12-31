# wasew

wasew checks geographic coordinates for parallel hygiene problems and prints a short, stable report you can diff in CI.

wasew - parallel hygiene for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wasew sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
wasew [note] point #1: WGS84 and web mercator coordinates look alike but are not in
wasew [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
wasew [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
wasew [note] point #4: ring winding order matters in GeoJSON RFC 7946
wasew [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
wasew [note] point #6: polygons that cross the antimeridian need special handling
wasew [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
wasew [note] point #8: degrees-minutes-seconds strings use several symbol conventio
wasew [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
