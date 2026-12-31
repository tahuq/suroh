# sifid

sifid is a TypeScript utility that inspects YAML documents for cycle metrics issues and returns a precise exit code.

sifid - cycle metrics for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx sifid sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
sifid [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
sifid [note] document #2: tabs are not allowed for indentation, only spaces
sifid [pass] document #3: a document can hold several streams separated by ---
sifid [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sifid [note] document #5: anchors and aliases can expand exponentially (the billion la
sifid [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sifid [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
sifid [pass] document #8: tabs are not allowed for indentation, only spaces
sifid [note] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sifid only handles cycle metrics for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
