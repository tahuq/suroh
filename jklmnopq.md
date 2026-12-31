# mehez

mehez checks version strings for spaces rating problems and prints a short, stable report you can diff in CI.

mehez - spaces rating for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mehez sample.semver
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
| `-` | read from stdin |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
mehez [note] version #1: pre-release versions sort before the release with the same c
mehez [note] version #2: a leading v is common in tags but not part of the semver gra
mehez [repair] version #3: leading zeros in numeric fields are invalid
mehez [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mehez only handles spaces rating for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
