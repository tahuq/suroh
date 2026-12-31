# fuxut

fuxut is a TypeScript utility that inspects DNS records for edns catalog issues and returns a precise exit code.

fuxut - edns catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fuxut sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Sample output

```
fuxut [note] record #1: TXT records longer than 255 bytes are split into several str
fuxut [note] record #2: trailing dots make a name absolute; without one it may be co
fuxut [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
fuxut [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
fuxut [pass] record #5: wildcard records do not match names that exist with other ty
fuxut [note] record #6: a CNAME cannot coexist with other records at the same name
fuxut [note] record #7: TXT records longer than 255 bytes are split into several str
fuxut [note] record #8: trailing dots make a name absolute; without one it may be co
fuxut [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
