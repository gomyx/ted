# jotip

jotip is a Python utility that inspects geographic coordinates for northing coverage issues and returns a precise exit code.

jotip - northing coverage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m jotip sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
jotip [note] point #1: degrees-minutes-seconds strings use several symbol conventio
jotip [note] point #2: WGS84 and web mercator coordinates look alike but are not in
jotip [repair] point #3: polygons that cross the antimeridian need special handling
jotip [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
jotip [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
jotip [note] point #6: ring winding order matters in GeoJSON RFC 7946
jotip [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
jotip [note] point #8: WGS84 and web mercator coordinates look alike but are not in
jotip [note] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jotip only handles northing coverage for geographic coordinates. Anything else is left to other tools.
