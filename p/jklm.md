# tivac

tivac is a Python utility that inspects email addresses and headers for starttls checkup issues and returns a precise exit code.

tivac - starttls checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m tivac sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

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
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
tivac [pass] address #1: a valid syntax says nothing about whether the mailbox exists
tivac [note] address #2: header lines must be folded under 998 characters
tivac [repair] address #3: the local part is case-sensitive by spec but almost never in
tivac [pass] address #4: display names with commas must be quoted
tivac [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
tivac [repair] address #6: plus addressing (user+tag) is supported by many providers bu
tivac [note] address #7: a valid syntax says nothing about whether the mailbox exists
tivac [repair] address #8: header lines must be folded under 998 characters
tivac [note] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tivac only handles starttls checkup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
