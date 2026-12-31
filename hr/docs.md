# salif

salif is a TypeScript utility that inspects measured quantities for hertz ranking issues and returns a precise exit code.

salif - hertz ranking for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx salif sample.units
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, floating-point rounding makes repeated unit conversion drift.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
salif [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
salif [note] quantity #2: floating-point rounding makes repeated unit conversion drift
salif [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
salif [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
salif [repair] quantity #5: dimensionless ratios still need a stated base to compare
salif [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

salif only handles hertz ranking for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
