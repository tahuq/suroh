# berab

berab exists because urn inventory on URLs kept going wrong in our scripts.

berab - urn inventory for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m berab sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
berab [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
berab [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
berab [note] URL #3: internationalized domain names are compared in punycode form
berab [pass] URL #4: query parameter order is not significant to most servers but
berab [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
berab [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
berab [note] URL #7: default ports (80, 443) are usually dropped in canonical for
berab [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
berab [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
