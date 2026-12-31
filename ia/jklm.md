# porim

porim is a Python utility that inspects color values for oklab survey issues and returns a precise exit code.

porim - oklab survey for color values, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m porim sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
porim [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
porim [pass] color #2: alpha may be written as 0-1 or as a percentage
porim [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
porim [pass] color #4: named CSS colors differ slightly from X11 names with the sam
porim [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
porim [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
porim [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

porim only handles oklab survey for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
