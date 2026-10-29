# Contributing

This page is for people who change alr. The design documents are in the
repository, at
[docs/design](https://github.com/twistingmercury/agentic_loop_runner/tree/develop/docs/design).
Start with the overview there, and read the decision records before you change
behavior.

## Repository layout

Packages under `src/alr/`:

- `cli.py` and `main.py`: the command line, startup checks, and routing.
  `main.py` is the `alr` entry point.
- `engine/`: the run loop, actions (`engine/actions.py`), sandbox flags, and
  result parsing. alr runs no git of its own, so there are no commits here.
  The engine never prints. It calls a front end for every process and event.
- `plain/`: the plain-mode front end, the start and dry-run paths, and the
  report printed before a run.
- `stream/`: the front end the full-screen view uses. It parses Claude's
  stream-json output into activity lines.
- `tui/`: the full-screen view, built with Textual: the app, panes, dialogs, and
  the checks before a run starts.
- `record/`: the run events and the run log writer.

Other modules: `tasks.py` (the task file), `durations.py`, `errors.py`,
`skillinstall.py` (`--install-skill`), and `skills/` (the bundled skill).

Tests: `tests/unit/` holds the unit tests. `tests/e2e/` holds the end-to-end
tests.

## Make targets

```text
Available targets:
  help              Show this help
  test              Run analyze, then the unit tests (e2e runs in a container: make e2e)
  analyze           Runs formatting and linting
  build             Builds the wheel, then runs the e2e tests in a container
  install           Install the locally build wheel
  uninstall         Uninstalls alr
```

- `make test` runs `make analyze` first, then `uv run pytest -n auto tests/unit`.
- `make analyze` runs `ruff format` and `ruff check --fix`. It changes files.
- `make build` builds the wheel with Docker, runs the unit tests and lint in the
  build image, then runs the end-to-end tests in a container against that wheel.
  The wheel is written to `dist/`.
- `make install` installs `dist/alr-*.whl` as a uv tool. `make uninstall`
  removes it.

The `test` help text mentions `make e2e`, but v0.1.1 has no `e2e` target.
The end-to-end tests run as part of `make build`.

For a development checkout, the README's Quick Start has the commands to sync
dependencies and run `alr` from source.

## Unit tests and end-to-end tests

The unit tests run in-process under pytest. `make test` runs them in parallel
with `pytest-xdist`. They use a fake `claude` placed first on `PATH`.

The end-to-end tests are black-box. They run `alr` as an installed command in a
container, against the built wheel. They share no code, fixtures, or helpers with
the unit tests. A failure there means the installed tool behaves differently, not
that a unit test has a bug.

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
- Write comments that explain why the code has its shape. Rewrite code that
  needs a comment to say what it does.
- Do not add inline lint or security suppressions such as `# noqa` or
  `# nolint`. Fix the code.
- Keep docstrings. Do not remove them in cleanup passes.

## Branches and pull requests

1. Branch from `develop`. Name the branch for the change, such as
   `feature/action-output`.
2. Open a pull request into `develop`.
3. The project owner pushes branches and tags releases.

Each release has a version tag such as `v0.1.1`, a `CHANGELOG.md` entry in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) form, and a version
bump commit. The version in `pyproject.toml` is not the release version: the
build sets it from the newest tag.

The project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Before 1.0, minor and patch releases can change behavior, and the changelog
records each change.

## Related

- [How the loops work](How-the-loops-work) describes how this project builds
  itself with alr.
