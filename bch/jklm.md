# tefem

I wrote tefem after the third time nullsender sanity in email addresses and headers broke a release; it is one Python file.

tefem - nullsender sanity for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Running it

```sh
python -m tefem sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
tefem [note] address #1: the local part is case-sensitive by spec but almost never in
tefem [note] address #2: plus addressing (user+tag) is supported by many providers bu
tefem [note] address #3: internationalized addresses need SMTPUTF8 support end to end
tefem [pass] address #4: a valid syntax says nothing about whether the mailbox exists
tefem [pass] address #5: display names with commas must be quoted
tefem [repair] address #6: header lines must be folded under 998 characters
tefem [pass] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
