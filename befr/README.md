# tokis

tokis checks Dockerfiles for buildx baseline problems and prints a short, stable report you can diff in CI.

tokis - buildx baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m tokis sample.docker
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
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/ted
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
tokis [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
tokis [note] instruction #2: build arguments declared before FROM are only visible to FRO
tokis [pass] instruction #3: a .dockerignore file controls what reaches the build context
tokis [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
tokis [note] instruction #5: the latest tag is mutable and breaks reproducible builds
tokis [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
tokis [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
tokis [note] instruction #8: build arguments declared before FROM are only visible to FRO
tokis [note] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tokis only handles buildx baseline for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
