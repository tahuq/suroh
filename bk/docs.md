# dixuf

dixuf exists because separator quota on YAML documents kept going wrong in our scripts.

dixuf - separator quota for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx dixuf sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
dixuf [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dixuf [note] document #2: anchors and aliases can expand exponentially (the billion la
dixuf [note] document #3: a document can hold several streams separated by ---
dixuf [pass] document #4: tabs are not allowed for indentation, only spaces
dixuf [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
dixuf [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dixuf [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dixuf [repair] document #8: anchors and aliases can expand exponentially (the billion la
dixuf [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

dixuf only handles separator quota for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
