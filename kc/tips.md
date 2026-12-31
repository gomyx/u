# gumup

gumup checks color values for analogous metrics problems and prints a short, stable report you can diff in CI.

gumup - analogous metrics for color values, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m gumup sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
gumup [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
gumup [repair] color #2: alpha may be written as 0-1 or as a percentage
gumup [pass] color #3: named CSS colors differ slightly from X11 names with the sam
gumup [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
gumup [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
gumup [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
gumup [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
gumup [note] color #8: alpha may be written as 0-1 or as a percentage
gumup [note] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gumup only handles analogous metrics for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
