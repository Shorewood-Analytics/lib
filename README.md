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

- `.github/workflows/ci.yml` runs on pushes to `main` and on pull requests. It
  tests Python 3.14 and 3.15 on Ubuntu and macOS.
- `.github/workflows/release.yml` runs when a `v*` tag is pushed. It checks that
  the tag matches the version in `pyproject.toml`, builds the distributions, and
  creates a GitHub Release with them attached.
