# xobil

xobil exists because homoglyph triage on URLs kept going wrong in our scripts.

xobil - homoglyph triage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m xobil sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
xobil [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
xobil [pass] URL #2: internationalized domain names are compared in punycode form
xobil [pass] URL #3: query parameter order is not significant to most servers but
xobil [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
xobil [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xobil [note] URL #6: default ports (80, 443) are usually dropped in canonical for
xobil [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
xobil [repair] URL #8: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xobil only handles homoglyph triage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
