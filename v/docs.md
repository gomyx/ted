# hebiq

I wrote hebiq after the third time publish layout in Dockerfiles broke a release; it is one Python file.

hebiq - publish layout for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m hebiq sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
hebiq [repair] instruction #1: build arguments declared before FROM are only visible to FRO
hebiq [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
hebiq [repair] instruction #3: a .dockerignore file controls what reaches the build context
hebiq [note] instruction #4: the latest tag is mutable and breaks reproducible builds
hebiq [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
hebiq [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
hebiq [repair] instruction #7: build arguments declared before FROM are only visible to FRO
hebiq [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
hebiq [note] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
