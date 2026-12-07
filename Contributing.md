# Contributing

This page is for anyone changing milhouse. The design documents live in the
repository, at
[docs/design](https://github.com/twistingmercury/milhouse/tree/develop/docs/design).
Start with the overview there, and read the decision records before you change
behavior.

## Repository layout

Packages under `src/milhouse/`:

- `cli.py` and `main.py`: the command line, startup checks, and routing.
  `main.py` is the `milhouse` entry point.
- `engine/`: the run loop, actions (`engine/actions.py`), sandbox flags, and
  result parsing. milhouse runs no git of its own, so nothing here commits.
  The engine never prints; it calls a front end for every process and event.
- `plain/`: the plain-mode front end, the start and dry-run paths, and the
  report printed before a run.
- `stream/`: the front end the full-screen view uses. It parses Claude's
  stream-json output into activity lines.
- `tui/`: the full-screen view, built with Textual: the app, panes, dialogs, and
  the checks before a run starts.
- `record/`: the run events and the run log writer.

Other modules: `tasks.py` (the task file), `durations.py`, `errors.py`,
`skillinstall.py` (the startup sync of the bundled skills), and `skills/` (the
bundled skills).

Tests: `tests/unit/` holds the unit tests. `tests/e2e/` holds the end-to-end
tests.

## Make targets

```text
Available targets:
  help              Show this help
  test              Run analyze, then the unit tests
  analyze           Runs formatting and linting
  build             Builds the wheel, then runs the e2e tests in a container
  install           Install the locally build wheel
  uninstall         Uninstalls milhouse
```

- `make test` runs `make analyze` first, then `uv run pytest -n auto tests/unit`.
- `make analyze` runs `ruff format` and `ruff check --fix`. It edits your files.
- `make build` builds the wheel with Docker, runs the unit tests and lint in the
  build image, then runs the end-to-end tests in a container against that wheel.
  The wheel ends up in `dist/`.
- `make install` installs `dist/milhouse-*.whl` as a uv tool. `make uninstall`
  removes it.

There's no separate target for the end-to-end tests. They run as part of
`make build`.

For a development checkout, the README's Quick Start has the commands to sync
dependencies and run `milhouse` from source.

## Build and install from source

You need [uv](https://docs.astral.sh/uv/) and Docker, because `make build` runs
the unit tests and the end-to-end tests in containers.

1. Check out the tag you want in a clone of the repository, for example
   `git checkout v0.6.1`.
2. Run `make build`. The version comes from the newest git tag, and the wheel
   lands in `dist/`.
3. Run `make install` to install the wheel as a uv tool. Run it again any time to
   replace the installed copy.

## Unit tests and end-to-end tests

The unit tests run in-process under pytest. `make test` runs them in parallel
with `pytest-xdist`. They use a fake `claude` placed first on `PATH`.

The end-to-end tests are black-box: they run `milhouse` as an installed command in a
container, against the built wheel, and share no code, fixtures, or helpers with
the unit tests. So a failure there means the installed tool behaves differently,
not that a unit test is buggy.

## Code style

The project follows these rules. The lint configuration selects the `F` and `N`
ruff rules.

- Handle errors and edge cases first and return early. Keep the main path at the
  left margin.
- Put a blank line after every `if` block, except before the closing brace or an
  `else`.
- Move a non-trivial loop body or callback into a named function.
- Give each function one job. Split a long function along its seams.
- Use type hints.
- Write comments that explain why the code has its shape. If code needs a
  comment to say what it does, rewrite the code.
- Don't add inline lint or security suppressions such as `# noqa` or
  `# nolint`. Fix the code.
- Keep docstrings. Don't remove them in cleanup passes.

## Branches and pull requests

1. Branch from `develop`. Name the branch for the change, such as
   `feature/action-output`.
2. Open a pull request into `develop`.
3. The project owner pushes branches and tags releases.

Each release has a version tag such as `v0.1.1`, a `CHANGELOG.md` entry in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) form, and a version
bump commit. The version in `pyproject.toml` isn't the release version: the
build takes it from the newest tag.

The project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Before 1.0, minor and patch releases can change behavior, and the changelog
records each change.

## Related

- [How the loops work](How-the-loops-work) describes how this project builds
  itself with milhouse.
