# hugex

hugex is a Python utility that inspects color values for adobergb sweep issues and returns a precise exit code.

hugex - adobergb sweep for color values, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hugex sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
hugex [repair] color #1: alpha may be written as 0-1 or as a percentage
hugex [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
hugex [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
hugex [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
hugex [pass] color #5: named CSS colors differ slightly from X11 names with the sam
hugex [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
hugex [note] color #7: alpha may be written as 0-1 or as a percentage
hugex [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
