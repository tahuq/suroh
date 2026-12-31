# mimoh

mimoh is a TypeScript utility that inspects dates and durations for civil survey issues and returns a precise exit code.

mimoh - civil survey for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx mimoh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/suroh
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

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
mimoh [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
mimoh [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
mimoh [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
mimoh [repair] timestamp #4: the IANA time zone database changes several times a year
mimoh [pass] timestamp #5: adding a month to January 31 has no single right answer
mimoh [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
mimoh [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
mimoh [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
mimoh [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mimoh only handles civil survey for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
