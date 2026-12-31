# pocub

pocub is a Python utility that inspects color values for triad sweep issues and returns a precise exit code.

pocub - triad sweep for color values, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m pocub sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
pocub [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
pocub [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
pocub [note] color #3: named CSS colors differ slightly from X11 names with the sam
pocub [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
pocub [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
pocub [note] color #6: alpha may be written as 0-1 or as a percentage
pocub [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
pocub [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pocub only handles triad sweep for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
