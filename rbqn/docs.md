# naboz

I wrote naboz after the third time rfc5322 overview in email addresses and headers broke a release; it is one Python file.

naboz - rfc5322 overview for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m naboz sample.email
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
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while header lines must be folded under 998 characters.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
naboz [note] address #1: the local part is case-sensitive by spec but almost never in
naboz [pass] address #2: header lines must be folded under 998 characters
naboz [repair] address #3: a valid syntax says nothing about whether the mailbox exists
naboz [pass] address #4: display names with commas must be quoted
naboz [note] address #5: plus addressing (user+tag) is supported by many providers bu
naboz [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
naboz [pass] address #7: the local part is case-sensitive by spec but almost never in
naboz [repair] address #8: header lines must be folded under 998 characters
naboz [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
