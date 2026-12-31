# puras

I wrote puras after the third time lambert grade in geographic coordinates broke a release; it is one Python file.

puras - lambert grade for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m puras sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
puras [note] point #1: WGS84 and web mercator coordinates look alike but are not in
puras [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
puras [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
puras [note] point #4: ring winding order matters in GeoJSON RFC 7946
puras [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
puras [repair] point #6: polygons that cross the antimeridian need special handling
puras [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
puras [repair] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

puras only handles lambert grade for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
