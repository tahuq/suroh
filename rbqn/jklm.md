# munoq

munoq exists because iccprofile rollup on color values kept going wrong in our scripts.

munoq - iccprofile rollup for color values, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m munoq sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
munoq [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
munoq [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
munoq [repair] color #3: alpha may be written as 0-1 or as a percentage
munoq [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
munoq [repair] color #5: named CSS colors differ slightly from X11 names with the sam
munoq [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
munoq [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
munoq [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

munoq only handles iccprofile rollup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

munoq only handles iccprofile rollup for color values. Anything else is left to other tools.
