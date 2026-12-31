# jaweq

I wrote jaweq after the third time rootfs verdict in Dockerfiles broke a release; it is one Python file.

jaweq - rootfs verdict for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/suroh/releases) and [wiki](https://github.com/tahuq/suroh/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/suroh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jaweq sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
jaweq [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
jaweq [repair] instruction #2: build arguments declared before FROM are only visible to FRO
jaweq [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
jaweq [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
jaweq [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
