# Command-line reference

Every flag of `alr` v0.2.0 is here, the same as `alr --help` lists them. Run
`alr --help` to see them on your machine.

`alr` opens the full-screen view when stdin and stdout are both terminals and
you haven't passed `--plain` or `--dry-run`. Otherwise it prints plain text. See
[Reading the screen](Reading-the-screen) and
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Flags

| Flag                 | Short | Value        | Default    | What it does     |
| -------------------- | ----- | ------------ | ---------- | ---------------- |
| `--dir`              | `-d`  | `<folder>`   | none       | Run folder       |
| `--dry-run`          |       | -            | off        | Check file only  |
| `--sandbox`          |       | `<preset>`   | none       | Sandbox preset   |
| `--sandbox-settings` |       | `<path>`     | none       | Sandbox settings |
| `--yolo`             |       | -            | off        | No sandbox       |
| `--reset-failed`     |       | -            | off        | Reset failures   |
| `--plain`            |       | -            | off        | Plain output     |
| `--action-timeout`   |       | `<duration>` | per action | Limit actions    |
| `--install-skill`    |       | -            | -          | Install skill    |
| `--version`          | `-v`  | -            | -          | Print version    |
| `--help`             | `-h`  | -            | -          | Print help       |

A dash in the Value column means the flag takes no value. The help text leaves
out the value names, so the table adds them.

## Details

- `--dir <folder>`: uses `<folder>/tasks.yaml` and, when it exists,
  `<folder>/sandbox.json`. Required with `--plain` and `--dry-run`. The view
  asks for it if it's missing.
- `--dry-run`: checks the task file and prints a report. It doesn't
  start a session, run an action, or write anything. You can't combine it with
  `--reset-failed`.
- `--sandbox <preset>`: runs sessions in Claude's sandbox with a preset,
  `tight` or `large`. The preset is written to `<folder>/sandbox.json` when the
  run starts, replacing any file already there. A dry run writes nothing.
- `--sandbox-settings <path>`: runs sessions in Claude's sandbox with this
  Claude Code settings file.
- `--yolo`: runs sessions with no sandbox and no permission checks. It wins over
  a folder's `sandbox.json`.

A real run needs one of `--sandbox`, `--sandbox-settings`, a `sandbox.json` in
the run folder, or `--yolo`. Pass any two of the three flags and alr exits 2. In the
view, a dialog asks if you give none. See
[Permissions and the sandbox](Permissions-and-the-sandbox).

- `--reset-failed`: sets every failed task back to `pending` before the run,
  without asking.
- `--plain`: prints plain text instead of the full-screen view.
- `--action-timeout <duration>`: a duration such as `90s` or `10m`. It overrides
  each action's own timeout. Without it, an action uses its own timeout, or 10
  minutes if it has none. See [Actions](Actions#timeouts).
- `--install-skill`: copies the bundled task-file skill into `~/.claude/skills`,
  replacing an earlier copy, and exits. The skill is named `alr-task-file`.
  Before v0.2.0 it was `gralph-docs-writer`, and an old folder by that name in
  `~/.claude/skills` is left alone, so remove it yourself. It doesn't touch any
  run folder.
- `--version`, `-v`: prints the version line described below and exits.
- `--help`, `-h`: prints the help and exits.

You can't shorten flags. `--action` is an unrecognized argument, not a short
form of `--action-timeout`.

## Removed flags

`--commit` and `--gate-timeout` were removed in v0.1.1. alr won't run with either one and
exits 2. A commit is now an action in the task file; see
[Actions](Actions#coming-from-commit-modes-and-gates).

## Exit codes

- `0`: success. Every task completed, or every task was already completed. A
  dry run of a valid file with no failed task passes too, and so do `--version`,
  `--help`, and a successful `--install-skill`.
- `1`: a task or one of its `after_task` actions failed, or the run hit an error
  after it started, such as a save of the task file that failed mid-run. The
  `error:` line says which.
- `2`: usage error, caught before the run starts. For example: an
  unknown flag, a flag with no value, a removed flag such as `--commit`, a
  missing `-d` in plain mode or a dry run, a run folder with no `tasks.yaml`,
  two of `--sandbox`, `--sandbox-settings`, and `--yolo`, or none of them in
  plain mode,
  `--reset-failed` with `--dry-run`, and a bad `--action-timeout`.
- `3`: alr wouldn't start. Nothing ran, no run log was written, and the task
  file is untouched. The first stderr line gives the reason.
- `4`: an `after_run` action failed. Every task stays `completed`, and a rerun
  retries `after_run`.
- `130`: stopped by SIGINT (Ctrl-C).
- `143`: stopped by SIGTERM.

See [When a task fails](When-a-task-fails) for a failed action.

A bad flag exits 2. A task that fails exits 1.

## Refusal reasons

When alr won't start, the first stderr line looks like this:

```text
error: refused: failed-tasks: fix the failed tasks and set their state to pending before running
```

The reason is one of the words below. The text after it is the message.

- `failed-tasks`: the task file holds a failed task. The table prints first.
- `invalid-task-file`: the task file can't be read, parsed, or validated.
- `invalid-sandbox-settings`: the sandbox settings file is unreadable or
  invalid.
- `log-unwritable`: the run log folder can't be created or opened.
- `task-file-unwritable`: saving the task file at startup failed. This is the
  `--reset-failed` reset, or, in the view, the actions it saves when it starts.
- `sandbox-file-unwritable`: a preset's `sandbox.json` could not be written to
  the run folder.

The reasons `dirty-tree`, `task-file-visible`, `log-folder-visible`,
`git-error`, and `locked` were removed in v0.1.1, with the code that raised them.

A dry run fails for the same reasons, with the same exit 3, as a real run.
See [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## `--version`

```text
alr version: 0.2.0 linux/x86_64
```

The line has the version, then the operating system in lowercase, a slash, and
the architecture as Python reports it, such as `x86_64` or `arm64`. The output
shown here comes from a Linux build, and this page doesn't show macOS output.

## Related

- [Install](Install) builds the wheel and checks `alr --version`.
- [Your first run](Your-first-run) uses `-d`, `--dry-run`, and `--yolo` in order.
- [Actions](Actions) explains `--action-timeout` and the task file's actions.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the output
  and the log folder.
- The requirements behind these flags are in
  [01_requirements.md](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/01_requirements.md).
