# lib

A small Python library managed with [uv](https://docs.astral.sh/uv/).

- Python: 3.14 or newer (`.python-version` pins the default dev interpreter to 3.15)
- Build backend: `uv_build`

## Development

```sh
uv sync            # create .venv and install the project
uv run lib         # run the entry point
uv build           # build sdist and wheel into dist/
```

## CI/CD

- `.github/workflows/ci.yml` runs on pull requests (and when called by the
  release workflow). It tests Python 3.14 and 3.15 on Ubuntu.
- `.github/workflows/release.yml` runs on every push to `main`. It runs CI first,
  then bumps the patch version in `pyproject.toml` and `uv.lock` (0.1.0 → 0.1.1),
  commits the bump, tags `vX.Y.Z`, checks that the package builds, and creates a
  GitHub Release with notes only. No artifacts are attached, because GitHub
  release assets and Actions artifacts count against the org's storage quota. Direct pushes to `main` are released, so protect
  `main` with a PR workflow if you want review first.

## Publishing

This package must not be published to PyPI. `pyproject.toml` carries the
`Private :: Do Not Upload` classifier, which PyPI rejects. Releases are GitHub
Releases only.
