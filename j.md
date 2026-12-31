# gijex

gijex exists because vincenty survey on geographic coordinates kept going wrong in our scripts.

gijex - vincenty survey for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gijex sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
gijex [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
gijex [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
gijex [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
gijex [pass] point #4: polygons that cross the antimeridian need special handling
gijex [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
gijex [pass] point #6: ring winding order matters in GeoJSON RFC 7946
gijex [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gijex only handles vincenty survey for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
