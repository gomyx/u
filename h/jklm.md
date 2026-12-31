# zufux

zufux exists because calendar hygiene on dates and durations kept going wrong in our scripts.

zufux - calendar hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, the IANA time zone database changes several times a year.

## Running it

```sh
npx zufux sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
zufux [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
zufux [repair] timestamp #2: the IANA time zone database changes several times a year
zufux [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
zufux [note] timestamp #4: adding a month to January 31 has no single right answer
zufux [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
zufux [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
zufux [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
zufux [repair] timestamp #8: the IANA time zone database changes several times a year
zufux [repair] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zufux only handles calendar hygiene for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
