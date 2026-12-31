# dotuh

dotuh checks email addresses and headers for lineend measure problems and prints a short, stable report you can diff in CI.

dotuh - lineend measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dotuh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
dotuh [repair] address #1: plus addressing (user+tag) is supported by many providers bu
dotuh [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
dotuh [repair] address #3: a valid syntax says nothing about whether the mailbox exists
dotuh [repair] address #4: header lines must be folded under 998 characters
dotuh [note] address #5: display names with commas must be quoted
dotuh [pass] address #6: the local part is case-sensitive by spec but almost never in
dotuh [repair] address #7: plus addressing (user+tag) is supported by many providers bu
dotuh [note] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

dotuh only handles lineend measure for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
