# Install milhouse

This page walks you through installing milhouse from PyPI as a uv tool, so
`milhouse` ends up on your PATH.

## Requirements

- Python 3.12 or later. The project's `requires-python` is `>=3.12`.
- [uv](https://docs.astral.sh/uv/), which does the installing.
- The `claude` CLI (Claude Code) on your PATH, for real runs. A dry run doesn't
  start it.
- Git, but only if an action in your task file uses it, such as a commit. See
  [Actions](Actions).
- The [GitHub CLI](https://cli.github.com/) (`gh`), installed and logged in, but
  only if you use [Task review](Task-review). That's how findings left open
  become GitHub issues. milhouse doesn't check for `gh` at startup.
- Linux or macOS. milhouse uses Unix process groups, so it doesn't run on Windows.

## Steps

1. Install it as a uv tool:

   ```sh
   uv tool install milhouse
   ```

   To upgrade later, run `uv tool upgrade milhouse`.

2. Check the install:

   ```sh
   milhouse --version
   ```

   ```text
   milhouse version: 0.6.1 linux/x86_64
   “Everything's coming up Milhouse!”
   ```

   The first line is the version, then your operating system and architecture.

   Run `milhouse --help` to list every flag, or read the
   [Command-line reference](Command-line-reference).

The first time you start a run (after the one-time setup), milhouse also copies its
two Claude Code skills into `~/.claude/skills` and prints `Added <path>` for
each. You don't install them
yourself. See [Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).

If your shell says `milhouse` isn't found, uv's tool directory isn't on your PATH
yet. Run `uv tool update-shell` and open a new shell.

To remove milhouse, run `uv tool uninstall milhouse`.

Want to build it from source instead? See [Contributing](Contributing#build-and-install-from-source).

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
