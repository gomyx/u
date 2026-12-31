# lefox

lefox checks measured quantities for milli grade problems and prints a short, stable report you can diff in CI.

lefox - milli grade for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx lefox sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
lefox [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
lefox [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
lefox [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
lefox [repair] quantity #4: dimensionless ratios still need a stated base to compare
lefox [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
lefox [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
lefox [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lefox only handles milli grade for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
