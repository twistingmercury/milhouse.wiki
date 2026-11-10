# Command-line reference

Every flag of `alr` v0.5.1 is here, the same as `alr --help` lists them. Run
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
| `--strict`           |       | -            | off        | Fail on warnings |
| `--sandbox`          |       | `<name>`     | none       | Pick a sandbox   |
| `--sandbox-settings` |       | `<path>`     | none       | Sandbox settings |
| `--yolo`             |       | -            | off        | No sandbox       |
| `--reset-failed`     |       | -            | off        | Reset failures   |
| `--plain`            |       | -            | off        | Plain output     |
| `--action-timeout`   |       | `<duration>` | per action | Limit actions    |
| `--version`          | `-v`  | -            | -          | Print version    |
| `--help`             | `-h`  | -            | -          | Print help       |

A dash in the Value column means the flag takes no value. The help text leaves
out the value names, so the table adds them.

## Details

- `--dir <folder>`: uses `<folder>/tasks.yaml`. Required with `--plain` and
  `--dry-run`. The view asks for it if it's missing. A `<folder>/sandbox.json`
  is not read; alr prints
  `<folder>/sandbox.json is no longer read; pick a sandbox with --sandbox <name>`
  when it finds one.
- `--dry-run`: checks the task file and prints a report. It doesn't
  start a session, run an action, or write anything. You can't combine it with
  `--reset-failed`. Besides checking the structure, it reads your prompts and
  commands and prints a `warning:` line for each problem it finds. It also tells
  you which of alr's skills a real run would add or update. See
  [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).
- `--strict`: only works with `--dry-run`, and alr exits 2 without it. Any
  warning makes the dry run fail with `error: refused: task-file-warnings`
  and exit 3, so you can use it as a check in a script. Without it, warnings
  never change the result.
- `--sandbox <name>`: runs sessions in Claude's sandbox with the file
  `<name>.json` from `~/.local/alr/sandboxes/`. alr ships `tight` and `large`,
  and any other `*.json` you put there works too. alr reads the file in place
  and writes nothing to the run folder. A name with no file exits 2 and lists
  the sandboxes that exist. `yolo` and `custom` are reserved names.
- `--sandbox-settings <path>`: runs sessions in Claude's sandbox with this
  Claude Code settings file.
- `--yolo`: runs sessions with no sandbox and no permission checks.

A real run needs one of `--sandbox`, `--sandbox-settings`, `--yolo`, or a
sandbox default in `~/.local/alr/config.yaml`. Pass any two of the three flags
and alr exits 2. In the view, a dialog asks if you give none. See
[Permissions and the sandbox](Permissions-and-the-sandbox).

- `--reset-failed`: sets every failed task back to `pending` before the run,
  without asking.
- `--plain`: prints plain text instead of the full-screen view.
- `--action-timeout <duration>`: a duration such as `90s` or `10m`. It overrides
  each action's own timeout. Without it, an action uses its own timeout, or 10
  minutes if it has none. See [Actions](Actions#timeouts).
- `--version`, `-v`: prints the version line described below and exits.
- `--help`, `-h`: prints the help and exits.

You can't shorten flags. `--action` is an unrecognized argument, not a short
form of `--action-timeout`.

## Removed flags

`--commit` and `--gate-timeout` were removed in v0.1.1, and `--install-skill`
in v0.5.1. alr won't run with any of them and exits 2.

A commit is now an action in the task file; see
[Actions](Actions#coming-from-commit-modes-and-gates). alr keeps its skills up
to date on its own now; see
[Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).

## Exit codes

- `0`: success. Every task completed, or every task was already completed. A
  dry run of a valid file with no failed task passes too, and so do `--version`
  and `--help`.
- `1`: a task or one of its actions failed, or the run hit an error
  after it started, such as a save of the task file that failed mid-run. The
  `error:` line says which.
- `2`: usage error, caught before the run starts. For example: an
  unknown flag, a flag with no value, a removed flag such as `--commit`, a
  missing `-d` in plain mode or a dry run, a run folder with no `tasks.yaml`,
  two of `--sandbox`, `--sandbox-settings`, and `--yolo`, a `--sandbox` name
  with no file, or none of them (and no config default) in plain mode,
  `--reset-failed` with `--dry-run`, `--strict` without `--dry-run`, and a bad
  `--action-timeout`.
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
- `invalid-sandbox-settings`: the sandbox file is unreadable or invalid. The
  message names the flag and the file.
- `log-unwritable`: the run log folder can't be created or opened.
- `task-file-warnings`: a `--dry-run --strict` found warnings. The message gives
  how many.
- `task-file-unwritable`: saving the task file at startup failed. This is the
  `--reset-failed` reset, or, in the view, the actions it saves when it starts.

The reasons `dirty-tree`, `task-file-visible`, `log-folder-visible`,
`git-error`, and `locked` were removed in v0.1.1, with the code that raised them.

A dry run fails for the same reasons, with the same exit 3, as a real run.
See [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## `--version`

```text
alr version: 0.5.1 linux/x86_64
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
