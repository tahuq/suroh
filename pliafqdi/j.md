# vozoj

vozoj is a TypeScript utility that inspects DNS records for svcb rubric issues and returns a precise exit code.

vozoj - svcb rubric for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vozoj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, a CNAME cannot coexist with other records at the same name.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
vozoj [pass] record #1: wildcard records do not match names that exist with other ty
vozoj [note] record #2: a CNAME cannot coexist with other records at the same name
vozoj [repair] record #3: trailing dots make a name absolute; without one it may be co
vozoj [note] record #4: TXT records longer than 255 bytes are split into several str
vozoj [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
vozoj [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
vozoj [pass] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
