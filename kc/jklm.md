# bohed

bohed exists because localtime ranking on TOML files kept going wrong in our scripts.

bohed - localtime ranking for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Running it

```sh
python -m bohed sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
bohed [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
bohed [note] table #2: a table cannot be defined twice, even with the same keys
bohed [note] table #3: integers are 64-bit, so larger values must be strings
bohed [repair] table #4: local date-times carry no offset and are easy to misread as 
bohed [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
bohed [pass] table #6: dotted keys and table headers can define the same table in c
bohed [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
bohed [note] table #8: a table cannot be defined twice, even with the same keys
bohed [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
