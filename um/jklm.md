# lufor

lufor exists because dhparam baseline on TLS certificates kept going wrong in our scripts.

lufor - dhparam baseline for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m lufor sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
lufor [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
lufor [note] certificate #2: intermediate certificates must be sent by the server; client
lufor [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
lufor [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
lufor [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
lufor [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
lufor [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
lufor [pass] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lufor only handles dhparam baseline for TLS certificates. Anything else is left to other tools.
