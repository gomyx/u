# fosup

fosup is a Python utility that inspects TLS certificates for stapling verdict issues and returns a precise exit code.

fosup - stapling verdict for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m fosup sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
fosup [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
fosup [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
fosup [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
fosup [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
fosup [repair] certificate #5: intermediate certificates must be sent by the server; client
fosup [pass] certificate #6: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fosup only handles stapling verdict for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
