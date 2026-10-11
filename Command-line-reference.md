# Command-line reference

This page lists every flag of `alr` v0.0.10, as `alr --help` shows them. Run
`alr --help` to see the same list on your machine.

`alr` opens the full-screen view when both stdin and stdout are terminals and
neither `--plain` nor `--dry-run` is given. Otherwise it prints plain text. See
[Reading the screen](Reading-the-screen) and
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Flags

| Flag                 | Short | Value        | Default  | What it does        |
| -------------------- | ----- | ------------ | -------- | ------------------- |
| `--dir`              | `-d`  | `<folder>`   | none     | Run folder          |
| `--dry-run`          |       | -            | off      | Check the file only |
| `--sandbox-settings` |       | `<path>`     | none     | Sandbox settings    |
| `--yolo`             |       | -            | off      | No sandbox          |
| `--commit`           |       | `<mode>`     | `none`   | When to commit      |
| `--reset-failed`     |       | -            | off      | Reset failed tasks  |
| `--plain`            |       | -            | off      | Plain output        |
| `--gate-timeout`     |       | `<duration>` | per gate | Limit every gate    |
| `--install-skill`    |       | -            | -        | Install the skill   |
| `--version`          | `-v`  | -            | -        | Print the version   |
| `--help`             | `-h`  | -            | -        | Print the help      |

A dash in the Value column means the flag takes no value. The help text omits
the value names, so this table gives them.

## Details

- `--dir <folder>`: uses `<folder>/tasks.yaml` and, when it exists,
  `<folder>/sandbox.json`. Required with `--plain` and `--dry-run`. The view
  asks for it when it is missing.
- `--dry-run`: validates the task file and prints a report. It starts no
  session, runs no gate, and writes nothing. It cannot be combined with
  `--reset-failed`.
- `--sandbox-settings <path>`: runs sessions in Claude's sandbox with this
  Claude Code settings file. It cannot be combined with `--yolo`.
- `--yolo`: runs sessions with no sandbox and no permission checks. It wins over
  a folder's `sandbox.json`. A real run needs `--sandbox-settings`, a
  `sandbox.json` in the run folder, or `--yolo`. In the view, a dialog asks when
  none is given. See [Permissions and the sandbox](Permissions-and-the-sandbox).
- `--commit <mode>`: takes `none`, `task`, or `run`. The default is `none`. See
  [Commit modes](Commit-modes).
- `--reset-failed`: sets every failed task back to `pending` before the run,
  without asking.
- `--plain`: prints plain text instead of the full-screen view.
- `--gate-timeout <duration>`: a duration such as `90s` or `10m`. It overrides
  each gate's own timeout. Without it, a gate uses its own timeout, or 10 minutes
  when it has none.
- `--install-skill`: copies the bundled `gralph-docs-writer` skill into
  `~/.claude/skills`, replacing an earlier copy, and exits. It changes no run
  folder.
- `--version`, `-v`: prints the version line described below and exits.
- `--help`, `-h`: prints the help and exits.

Option abbreviations are off. `--comm task` is an unrecognized argument, not a
shortened `--commit`.

## Commit values

- `none`: never touches git. This is the default.
- `task`: commits each completed task after its gates pass.
- `run`: makes one commit after the last task. A failed or stopped run makes no
  commit.

A bare `--commit`, any other value, and `--commit-after-all` (which v0.0.9
accepted) are usage errors. Each exits 2.

## Exit codes

- `0`: success. Every task completed, or every task was already completed. A
  dry run of a valid file with no failed task. Also `--version`, `--help`, and a
  successful `--install-skill`.
- `1`: a task or gate failed, or the run hit an error after it started, such as
  a save of the task file that failed mid-run. The `error:` line names it.
- `2`: usage error, found before alr looks at the repository. Examples: an
  unknown flag, a flag with no value, a `--commit` value other than `none`,
  `task`, or `run`, a missing `-d` in plain mode or a dry run, a run folder with
  no `tasks.yaml`, both `--sandbox-settings` and `--yolo`, or neither of them in
  plain mode, `--reset-failed` with `--dry-run`, and a bad `--gate-timeout`.
- `3`: refused to start. Nothing ran, no run log was written, and the task file
  is as it was. The first stderr line names the reason.
- `4`: a commit failed, or the check before a commit found a task file or log
  folder that git can see. The task is `failed`.
- `130`: stopped by SIGINT (Ctrl-C).
- `143`: stopped by SIGTERM.

A failed save after a commit that landed exits 4 in every commit mode. After a
stop, that 4 replaces the stop's 130 or 143. See
[When a task fails](When-a-task-fails).

A bad flag exits 2. A task that fails exits 1.

## Refusal reasons

A refusal's first stderr line has this form:

```text
error: refused: dirty-tree: --commit needs a clean work tree; commit, stash, or remove:
```

The reason is one of these words. The text after it is the message.

- `dirty-tree`: a committing run found uncommitted changes. Untracked files
  count.
- `task-file-visible`: a committing run found the task file visible to git.
- `log-folder-visible`: a committing run found the run's log folder visible to
  git.
- `locked`: another committing run holds this repository's commit lock.
- `failed-tasks`: the task file holds a failed task. The table prints first.
- `invalid-task-file`: the task file cannot be read, parsed, or validated.
- `invalid-sandbox-settings`: the sandbox settings file is unreadable or
  invalid.
- `log-unwritable`: the run log folder cannot be created or opened.
- `task-file-unwritable`: saving the task file at startup failed. This is the
  `--reset-failed` reset, or, in the view, the gates it saves when it starts.
- `git-error`: git failed while alr checked the repository, or alr could not
  open or lock `alr.lock`.

A dry run is refused with the same reasons and the same exit 3 as a real run.
See [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## `--version`

```text
alr version: 0.0.10 linux/x86_64
```

The line has the version, then the operating system in lowercase, a slash, and
the architecture as Python reports it, such as `x86_64` or `arm64`. The output
shown here comes from a Linux build. This page does not show macOS output.

## Related

- [Install](Install) builds the wheel and checks `alr --version`.
- [Your first run](Your-first-run) uses `-d`, `--dry-run`, and `--yolo` in order.
- [Commit modes](Commit-modes) explains the values of `--commit`.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the output
  and the log folder.
- The requirements behind these flags are in
  [01_requirements.md](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/01_requirements.md).
