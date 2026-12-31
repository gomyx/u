# qeven

qeven checks version strings for increment survey problems and prints a short, stable report you can diff in CI.

qeven - increment survey for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qeven sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
qeven [note] version #1: numeric pre-release identifiers compare numerically, others 
qeven [note] version #2: build metadata after + is ignored for precedence
qeven [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
qeven [note] version #4: a leading v is common in tags but not part of the semver gra
qeven [note] version #5: leading zeros in numeric fields are invalid
qeven [repair] version #6: pre-release versions sort before the release with the same c
qeven [pass] version #7: numeric pre-release identifiers compare numerically, others 
qeven [note] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qeven only handles increment survey for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
