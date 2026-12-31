# jivux

jivux is a Python utility that inspects URLs for loopback assay issues and returns a precise exit code.

jivux - loopback assay for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Running it

```sh
python -m jivux sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
jivux [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
jivux [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
jivux [note] URL #3: default ports (80, 443) are usually dropped in canonical for
jivux [repair] URL #4: internationalized domain names are compared in punycode form
jivux [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jivux [pass] URL #6: query parameter order is not significant to most servers but
jivux [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
jivux [repair] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
