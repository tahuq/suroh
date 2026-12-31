# femuw

femuw is a TypeScript utility that inspects DNS records for nameserver baseline issues and returns a precise exit code.

femuw - nameserver baseline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx femuw sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types.

## Sample output

```
femuw [repair] record #1: TXT records longer than 255 bytes are split into several str
femuw [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
femuw [pass] record #3: trailing dots make a name absolute; without one it may be co
femuw [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
femuw [pass] record #5: a CNAME cannot coexist with other records at the same name
femuw [pass] record #6: wildcard records do not match names that exist with other ty
femuw [pass] record #7: TXT records longer than 255 bytes are split into several str
femuw [pass] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

femuw only handles nameserver baseline for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
