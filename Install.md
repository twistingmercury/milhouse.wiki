# Install alr

This page walks you through building the alr wheel from the repository and
installing it as a uv tool, so `alr` ends up on your PATH.

## Requirements

- Python 3.12 or later. The project's `requires-python` is `>=3.12`.
- [uv](https://docs.astral.sh/uv/), which does the installing.
- Docker, for `make build`. The build runs the unit tests and the end-to-end
  tests in containers.
- The `claude` CLI (Claude Code) on your PATH, for real runs. A dry run doesn't
  start it.
- Git, but only if an action in your task file uses it, such as a commit. See
  [Actions](Actions).
- Linux or macOS. alr uses Unix process groups, so it doesn't run on Windows.

## Steps

1. Check out the release tag in a clone of the repository:

   ```sh
   git checkout v0.5.1
   ```

2. Build the wheel from the repository root:

   ```sh
   make build
   ```

   The build takes its version from the newest git tag and puts the wheel in
   `dist/`, for example `dist/alr-0.5.1-py3-none-any.whl`.

3. Install the wheel as a uv tool:

   ```sh
   make install
   ```

   This runs `uv tool install dist/alr-*.whl --force`. Run it again any time to
   replace the installed copy.

4. Check the install:

   ```sh
   alr --version
   ```

   ```text
   alr version: 0.5.1 linux/x86_64
   ```

   That's the version, then your operating system and architecture.

   Run `alr --help` to list every flag, or read the
   [Command-line reference](Command-line-reference).

The first time you start a run (after the one-time setup), alr also copies its
two Claude Code skills into `~/.claude/skills` and prints `Added <path>` for
each. You don't install them
yourself. See [Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).

If your shell says `alr` isn't found, uv's tool directory isn't on your PATH
yet. Run `uv tool update-shell` and open a new shell.

To remove alr, run `make uninstall` from the repository root.

## Next

Continue with [Your first run](Your-first-run).
