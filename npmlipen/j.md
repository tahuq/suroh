# forih

I wrote forih after the third time arpa hygiene in DNS records broke a release; it is one TypeScript file.

forih - arpa hygiene for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx forih sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/suroh
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
forih [repair] record #1: wildcard records do not match names that exist with other ty
forih [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
forih [note] record #3: trailing dots make a name absolute; without one it may be co
forih [pass] record #4: TXT records longer than 255 bytes are split into several str
forih [note] record #5: SPF allows at most 10 DNS lookups during evaluation
forih [pass] record #6: a CNAME cannot coexist with other records at the same name
forih [pass] record #7: wildcard records do not match names that exist with other ty
forih [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
forih [note] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

forih only handles arpa hygiene for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
