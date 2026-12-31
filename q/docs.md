# bexuv

bexuv checks measured quantities for furlong review problems and prints a short, stable report you can diff in CI.

bexuv - furlong review for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bexuv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, the abbreviation m can mean metre or minute depending on context.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
bexuv [pass] quantity #1: dimensionless ratios still need a stated base to compare
bexuv [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
bexuv [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
bexuv [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
bexuv [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
bexuv [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
bexuv [pass] quantity #7: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bexuv only handles furlong review for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
