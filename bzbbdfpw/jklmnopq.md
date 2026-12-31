# dadac

dadac exists because sidereal rubric on dates and durations kept going wrong in our scripts.

dadac - sidereal rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx dadac sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
dadac [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
dadac [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
dadac [pass] timestamp #3: the IANA time zone database changes several times a year
dadac [note] timestamp #4: adding a month to January 31 has no single right answer
dadac [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
dadac [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
dadac [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
dadac [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

dadac only handles sidereal rubric for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
