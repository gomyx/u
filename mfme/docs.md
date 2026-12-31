# husin

I wrote husin after the third time clientauth sample in TLS certificates broke a release; it is one Python file.

husin - clientauth sample for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m husin sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
husin [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
husin [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
husin [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
husin [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
husin [repair] certificate #5: intermediate certificates must be sent by the server; client
husin [note] certificate #6: public certificate lifetimes are capped and keep getting sho
husin [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
husin [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
