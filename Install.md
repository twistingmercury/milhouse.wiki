# Install milhouse

This page walks you through building the milhouse wheel from the repository and
installing it as a uv tool, so `milhouse` ends up on your PATH.

## Requirements

- Python 3.12 or later. The project's `requires-python` is `>=3.12`.
- [uv](https://docs.astral.sh/uv/), which does the installing.
- Docker, for `make build`. The build runs the unit tests and the end-to-end
  tests in containers.
- The `claude` CLI (Claude Code) on your PATH, for real runs. A dry run doesn't
  start it.
- Git, but only if an action in your task file uses it, such as a commit. See
  [Actions](Actions).
- Linux or macOS. milhouse uses Unix process groups, so it doesn't run on Windows.

## Steps

1. Check out the release tag in a clone of the repository:

   ```sh
   git checkout v0.6.0
   ```

2. Build the wheel from the repository root:

   ```sh
   make build
   ```

   The build takes its version from the newest git tag and puts the wheel in
   `dist/`, for example `dist/milhouse-0.6.0-py3-none-any.whl`.

3. Install the wheel as a uv tool:

   ```sh
   make install
   ```

   This runs `uv tool install dist/milhouse-*.whl --force`. Run it again any time to
   replace the installed copy.

4. Check the install:

   ```sh
   milhouse --version
   ```

   ```text
   milhouse version: 0.6.0 linux/x86_64
   ```

   That's the version, then your operating system and architecture.

   Run `milhouse --help` to list every flag, or read the
   [Command-line reference](Command-line-reference).

The first time you start a run (after the one-time setup), milhouse also copies its
two Claude Code skills into `~/.claude/skills` and prints `Added <path>` for
each. You don't install them
yourself. See [Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).

If your shell says `milhouse` isn't found, uv's tool directory isn't on your PATH
yet. Run `uv tool update-shell` and open a new shell.

To remove milhouse, run `make uninstall` from the repository root.

## Coming from alr

milhouse is what alr was called before v0.6.0, and it installs fresh, as if
you'd never had the old tool. It doesn't read anything alr left behind, and it
doesn't remove it either. These stay until you delete them yourself:

- the installed tool: `uv tool uninstall alr`
- the config folder `~/.local/alr`, which milhouse replaces with
  `~/.local/milhouse` (it asks its first-run question again)
- the skills `alr-task-file` and `alr-task-review` in `~/.claude/skills`
- the `.alr/` run folders in your projects

A task file whose actions read an `ALR_*` variable needs the new name:
`MILHOUSE_TASK_FILE`, `MILHOUSE_LOG_DIR`, `MILHOUSE_TASK_ID`, or
`MILHOUSE_TASK_NAME`.

## Next

Continue with [Your first run](Your-first-run).
