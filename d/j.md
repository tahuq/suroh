# runob

runob exists because gradient layout on color values kept going wrong in our scripts.

runob - gradient layout for color values, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m runob sample.color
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
runob [note] color #1: alpha may be written as 0-1 or as a percentage
runob [repair] color #2: named CSS colors differ slightly from X11 names with the sam
runob [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
runob [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
runob [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
runob [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
runob [note] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

runob only handles gradient layout for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
