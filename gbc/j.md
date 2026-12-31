# veluv

I wrote veluv after the third time keytag coverage in DNS records broke a release; it is one TypeScript file.

veluv - keytag coverage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx veluv sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
veluv [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
veluv [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
veluv [pass] record #3: trailing dots make a name absolute; without one it may be co
veluv [repair] record #4: a CNAME cannot coexist with other records at the same name
veluv [repair] record #5: wildcard records do not match names that exist with other ty
veluv [pass] record #6: TXT records longer than 255 bytes are split into several str
veluv [repair] record #7: SPF allows at most 10 DNS lookups during evaluation
veluv [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

veluv only handles keytag coverage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
