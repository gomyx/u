# lufuk

lufuk checks geographic coordinates for wkt review problems and prints a short, stable report you can diff in CI.

lufuk - wkt review for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m lufuk sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
lufuk [note] point #1: polygons that cross the antimeridian need special handling
lufuk [note] point #2: ring winding order matters in GeoJSON RFC 7946
lufuk [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
lufuk [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
lufuk [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
lufuk [pass] point #6: WGS84 and web mercator coordinates look alike but are not in
lufuk [pass] point #7: polygons that cross the antimeridian need special handling
lufuk [note] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lufuk only handles wkt review for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
