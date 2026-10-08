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

- `0`: success. This covers a run in which every task completed, a run in which
  every task was already completed, a dry run of a valid file (including a file
  that holds a failed task), `--version`, `--help`, and a successful
  `--install-skill`.
- `1`: an error in the startup checks, in the run, or in a commit. Examples: a
  missing `-d` in plain mode, both `--sandbox-settings` and `--yolo`,
  `--reset-failed` with `--dry-run`, a bad `--gate-timeout`, a failed task, a
  stopped run, and a commit that a repository check refused.
- `2`: a command-line syntax error, found before alr checks anything else. Examples:
  an unknown flag, a flag with no value, and a `--commit` value other than
  `none`, `task`, or `run`.

A bad flag exits 2. Almost every other error exits 1.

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
