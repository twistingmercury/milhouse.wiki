# Command-line reference

Every flag of `milhouse` v0.5.3 is here, the same as `milhouse --help` lists them. Run
`milhouse --help` to see them on your machine.

`milhouse` opens the full-screen view when stdin and stdout are both terminals and
you haven't passed `--plain`, `--dry-run`, or `--validate`. Otherwise it prints plain text. See
[Reading the screen](Reading-the-screen) and
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Flags

| Flag                 | Short | Value        | Default    | What it does     |
| -------------------- | ----- | ------------ | ---------- | ---------------- |
| `--dir`              | `-d`  | `<folder>`   | none       | Run folder       |
| `--dry-run`          |       | -            | off        | Check file only  |
| `--validate`         |       | -            | off        | Dry run + review |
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

- `--dir <folder>`: uses `<folder>/tasks.yaml`. Required with `--plain`,
  `--dry-run`, and `--validate`. The view asks for it if it's missing. A `<folder>/sandbox.json`
  is not read; milhouse prints
  `<folder>/sandbox.json is no longer read; pick a sandbox with --sandbox <name>`
  when it finds one.
- `--dry-run`: checks the task file and prints a report. It doesn't
  start a session, run an action, or write anything. You can't combine it with
  `--reset-failed`. Besides checking the structure, it reads your prompts and
  commands and prints a `warning:` line for each problem it finds. It also tells
  you which of milhouse's skills a real run would add or update. See
  [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).
- `--validate`: does everything `--dry-run` does, and then, if the dry run
  printed no warning, starts a fresh Claude Code session that reads your task
  file with the `milhouse-task-review` skill. It prints what Claude says, one line
  per finding or `NO FINDINGS`, and keeps a copy in
  `<folder>/logs/review-<timestamp>.log`. It uses tokens, and it needs `claude`
  on your PATH. What the review finds never changes the exit code. A review that
  can't run or can't finish prints `error: review: <reason>` and exits 1. Like
  a real run, it adds the skills and sandbox files milhouse ships when they're
  missing. You can't combine it with `--reset-failed`. See
  [Plain mode and the run log](Plain-mode-and-the-run-log#validate).
- `--strict`: only works with `--dry-run` or `--validate`, and milhouse exits 2
  without one of them. Any warning makes the dry run fail with
  `error: refused: task-file-warnings` and exit 3, so you can use it as a check
  in a script. With `--validate` that also means no review. Without it,
  warnings never change the result.
- `--sandbox <name>`: runs sessions in Claude's sandbox with the file
  `<name>.json` from `~/.local/milhouse/sandboxes/`. milhouse ships `tight` and `large`,
  and any other `*.json` you put there works too. milhouse reads the file in place
  and writes nothing to the run folder. A name with no file exits 2 and lists
  the sandboxes that exist. `yolo` and `custom` are reserved names.
- `--sandbox-settings <path>`: runs sessions in Claude's sandbox with this
  Claude Code settings file.
- `--yolo`: runs sessions with no sandbox and no permission checks.

A real run needs one of `--sandbox`, `--sandbox-settings`, `--yolo`, or a
sandbox default in `~/.local/milhouse/config.yaml`. Pass any two of the three flags
and milhouse exits 2. In the view, a dialog asks if you give none. See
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
in v0.5.1. milhouse won't run with any of them and exits 2.

A commit is now an action in the task file; see
[Actions](Actions#coming-from-commit-modes-and-gates). milhouse keeps its skills up
to date on its own now; see
[Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).

## Exit codes

- `0`: success. Every task completed, or every task was already completed. A
  dry run of a valid file with no failed task passes too, and so do `--version`
  and `--help`.
- `1`: a task or one of its actions failed, or the run hit an error
  after it started, such as a save of the task file that failed mid-run. The
  `error:` line says which. A `--validate` review that couldn't run or finish
  exits 1 too.
- `2`: usage error, caught before the run starts. For example: an
  unknown flag, a flag with no value, a removed flag such as `--commit`, a
  missing `-d` in plain mode, a dry run, or a validate, a run folder with no `tasks.yaml`,
  two of `--sandbox`, `--sandbox-settings`, and `--yolo`, a `--sandbox` name
  with no file, or none of them (and no config default) in plain mode,
  `--reset-failed` with `--dry-run` or `--validate`, `--strict` without
  `--dry-run` or `--validate`, and a bad `--action-timeout`.
- `3`: milhouse wouldn't start. Nothing ran, no run log was written, and the task
  file is untouched. The first stderr line gives the reason.
- `4`: an `after_run` action failed. Every task stays `completed`, and a rerun
  retries `after_run`.
- `129`: stopped by SIGHUP, such as a closed terminal or a dropped ssh session.
- `130`: stopped by SIGINT (Ctrl-C).
- `143`: stopped by SIGTERM.

A SIGHUP that was already ignored when milhouse started (`nohup` leaves it that way)
stays ignored in plain mode, `--dry-run`, and `--validate`, so a plain run keeps
going after its terminal closes. The full-screen view can't run without its
terminal, so it stops on SIGHUP either way. Every stop kills the session's whole
process group, so a closed terminal doesn't leave a Claude session running.

See [When a task fails](When-a-task-fails) for a failed action.

A bad flag exits 2. A task that fails exits 1.

## Refusal reasons

When milhouse won't start, the first stderr line looks like this:

```text
error: refused: failed-tasks: fix the failed tasks and set their state to pending before running
```

The reason is one of the words below. The text after it is the message.

- `failed-tasks`: the task file holds a failed task. The table prints first.
- `invalid-task-file`: the task file can't be read, parsed, or validated.
- `invalid-sandbox-settings`: the sandbox file is unreadable or invalid. The
  message names the flag and the file.
- `log-unwritable`: the run log folder can't be created or opened.
- `task-file-warnings`: a `--dry-run --strict` (or `--validate --strict`) found warnings. The message gives
  how many.
- `task-file-unwritable`: saving the task file at startup failed. This is the
  `--reset-failed` reset, or, in the view, the actions it saves when it starts.

The reasons `dirty-tree`, `task-file-visible`, `log-folder-visible`,
`git-error`, and `locked` were removed in v0.1.1, with the code that raised them.

A dry run fails for the same reasons, with the same exit 3, as a real run.
See [Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## `--version`

```text
milhouse version: 0.6.1 linux/x86_64
“Everything's coming up Milhouse!”
```

The first line has the version, then the operating system in lowercase, a slash, and
the architecture as Python reports it, such as `x86_64` or `arm64`. The output
shown here comes from a Linux build, and this page doesn't show macOS output.

## Related

- [Install](Install) installs milhouse and checks `milhouse --version`.
- [Your first run](Your-first-run) uses `-d`, `--dry-run`, and `--yolo` in order.
- [Actions](Actions) explains `--action-timeout` and the task file's actions.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the output
  and the log folder.
- The requirements behind these flags are in
  [01_requirements.md](https://github.com/twistingmercury/milhouse/blob/develop/docs/design/01_requirements.md).
