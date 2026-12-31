# meqow

meqow exists because amp metrics on URLs kept going wrong in our scripts.

meqow - amp metrics for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m meqow sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form.

## Sample output

```
meqow [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
meqow [repair] URL #2: query parameter order is not significant to most servers but
meqow [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
meqow [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
meqow [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
meqow [repair] URL #6: internationalized domain names are compared in punycode form
meqow [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
meqow [pass] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
