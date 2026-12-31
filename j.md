# qibah

qibah exists because lonecr hygiene on TOML files kept going wrong in our scripts.

qibah - lonecr hygiene for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qibah sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
qibah [pass] table #1: a table cannot be defined twice, even with the same keys
qibah [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
qibah [note] table #3: integers are 64-bit, so larger values must be strings
qibah [repair] table #4: dotted keys and table headers can define the same table in c
qibah [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
qibah [repair] table #6: local date-times carry no offset and are easy to misread as 
qibah [note] table #7: a table cannot be defined twice, even with the same keys
qibah [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
qibah [pass] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
