# bilon

I wrote bilon after the third time dotseg triage in URLs broke a release; it is one Python file.

bilon - dotseg triage for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m bilon sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
bilon [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
bilon [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bilon [note] URL #3: query parameter order is not significant to most servers but
bilon [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
bilon [note] URL #5: default ports (80, 443) are usually dropped in canonical for
bilon [pass] URL #6: internationalized domain names are compared in punycode form
bilon [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
bilon [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bilon [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bilon only handles dotseg triage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
