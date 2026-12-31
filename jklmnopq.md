# sapar

I wrote sapar after the third time delegation hygiene in DNS records broke a release; it is one TypeScript file.

sapar - delegation hygiene for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/u/releases) and [wiki](https://github.com/gomyx/u/wiki)

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx sapar sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/u
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output

```
sapar [pass] record #1: trailing dots make a name absolute; without one it may be co
sapar [note] record #2: SPF allows at most 10 DNS lookups during evaluation
sapar [pass] record #3: wildcard records do not match names that exist with other ty
sapar [pass] record #4: TXT records longer than 255 bytes are split into several str
sapar [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
sapar [note] record #6: a CNAME cannot coexist with other records at the same name
sapar [pass] record #7: trailing dots make a name absolute; without one it may be co
sapar [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
sapar [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sapar only handles delegation hygiene for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
