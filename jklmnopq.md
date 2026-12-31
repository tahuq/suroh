# wegus

wegus checks DNS records for matching outline problems and prints a short, stable report you can diff in CI.

wegus - matching outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx wegus sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.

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
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
wegus [pass] record #1: a CNAME cannot coexist with other records at the same name
wegus [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
wegus [repair] record #3: wildcard records do not match names that exist with other ty
wegus [pass] record #4: TXT records longer than 255 bytes are split into several str
wegus [pass] record #5: trailing dots make a name absolute; without one it may be co
wegus [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
wegus [pass] record #7: a CNAME cannot coexist with other records at the same name
wegus [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
wegus [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wegus only handles matching outline for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
