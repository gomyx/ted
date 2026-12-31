# fabem

fabem exists because userns survey on Dockerfiles kept going wrong in our scripts.

fabem - userns survey for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ted/releases) and [wiki](https://github.com/gomyx/ted/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m fabem sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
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
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
fabem [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
fabem [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
fabem [note] instruction #3: build arguments declared before FROM are only visible to FRO
fabem [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
fabem [repair] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
fabem [pass] instruction #6: a .dockerignore file controls what reaches the build context
fabem [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
fabem [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
fabem [pass] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fabem only handles userns survey for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
