# fuhap

I wrote fuhap after the third time multiply review in color values broke a release; it is one Python file.

fuhap - multiply review for color values, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fuhap sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
fuhap [repair] color #1: alpha may be written as 0-1 or as a percentage
fuhap [repair] color #2: named CSS colors differ slightly from X11 names with the sam
fuhap [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
fuhap [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fuhap only handles multiply review for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
