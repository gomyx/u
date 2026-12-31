# peliv

I wrote peliv after the third time radian rollup in measured quantities broke a release; it is one TypeScript file.

peliv - radian rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx peliv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
peliv [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
peliv [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
peliv [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
peliv [pass] quantity #4: dimensionless ratios still need a stated base to compare
peliv [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
peliv [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
peliv [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
peliv [note] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
