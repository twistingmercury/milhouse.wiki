# Plain mode and the run log

Plain mode prints a run as text, with no full-screen view. Every real run also
writes a log folder beside the task file, in either mode.

## When plain mode is used

alr uses the full-screen view only when both stdin and stdout are terminals.
Otherwise, or when you pass `--plain`, it runs in plain mode. Piping the output
is enough to switch:

```sh
alr -d <folder> --yolo | tee run.out
```

Plain mode needs `-d`. Without it, alr stops:

```text
error: required flag --dir not set
```

## What plain mode prints

For each pending task, alr prints the prompt the session receives, then the
session's output. Lines that the session writes to stderr appear as well. A gate
prints a `gate:` line, then its own output. A task that is already completed
prints one line and is skipped. Nothing prints at the end of a successful run.

This is an excerpt of a real run. The middle of the prompt is cut:

```text
You are working in the project folder. Do only the one task you are given.
...
1: Create hello.txt
...
stub session: working on the task
{"state": "completed", "error": ""}
stub session note on stderr
gate: test -s hello.txt
...
```

A failed run ends with a line on stderr that starts with `error:`. See
[When a task fails](When-a-task-fails).

## Dry run

`--dry-run` checks the task file and prints what a run would do. It starts no
session, runs no gate, and writes nothing, including no log folder. It needs
neither `--yolo` nor a sandbox file.

```sh
alr -d <folder> --dry-run
```

```text
   ID  STATE      NAME
   --  ---------  ----
    1  PENDING    Create hello.txt
    2  PENDING    Add a second line to hello.txt
gate: test -s hello.txt: 1m (gate)
my-run/tasks.yaml is valid
```

Each gate line gives the timeout the gate would use and where it came from:
`flag` for `--gate-timeout`, `gate` for the file, or `default` for the 10 minute
limit. With a sandbox file, a `sandbox settings:` line appears. With `--commit
task` or `--commit run`, a `commit:` line shows the repository's root, or says
that nothing will be committed outside a repository.

A dry run is refused the same way as a real run, with the same checks in the
same order. With a committing mode, a dirty work tree stops it with
`error: refused: dirty-tree:` and the dry run exits 3. If the file holds a
failed task, the dry run prints the table with the failed task marked, then
`error: refused: failed-tasks:`, and exits 3. It does not print `is valid`.
A dry run also refuses a log folder it could not write to, and it creates
nothing while it checks. The reasons are listed in
[Command-line reference](Command-line-reference#refusal-reasons).

## The log folder

A real run creates a folder under `logs/` beside the task file:

```text
<folder>/logs/<timestamp>/
```

The timestamp is the local start time in the form `20261008T111201`. Two runs
that start in the same second get a suffix: the second run's folder ends in
`-1`, the third in `-2`. alr does not print the folder name, so list the
`logs/` folder to find the newest run.

The folder is readable only by you (mode 700), and its files are too (mode 600),
because they hold Claude's output and gate output.

Each run folder holds `run.jsonl` and one `task-N.log` for each task that ran.

A refused run writes no log. It leaves no run folder, and no `logs/` folder that
the refused run had to create.

### run.jsonl

`run.jsonl` holds one JSON object per line. Each line has a `time` field in
RFC 3339 form, with the local offset, and an `event` field. These are the events
a real run writes:

- `run_started`: `version`, `tasks_file`, `permissions` (`sandbox` or `skip`),
  `commit` (the mode asked for: `none`, `task`, or `run`). Also
  `sandbox_settings` and `gate_timeout` when they are set.
- `task_started`: `task` (the id), `name`.
- `session_finished`: `task`, `state`, `error` (when set), `duration`.
- `gate_finished`: `task`, `cmd`, `result` (`passed`, `failed`, or
  `timed_out`), `timeout`, `duration`.
- `committed`: `task`, `hash`. Written for each commit. With `--commit task`
  there is one per task. With `--commit run` there is one, and its `task` is the
  last task that ran.
- `task_finished`: `task`, `state`, `error` (when set), `duration`. The state
  is `completed` or `failed`. In `run` mode a task whose gates passed is
  `passed`, and the run's commit logs no second `task_finished`. So if that
  commit fails, the last task still reads `passed` here, and `run_finished`
  carries the failure.
- `run_finished`: `result` (`completed`, `failed`, `commit_failed`, or
  `stopped`), `error` (when set), `exit` (the code alr returns), `duration`.

A `run_started` line from a real run, with the path shortened to `<folder>`:

```json
{"time":"2026-10-08T14:02:15-05:00","event":"run_started","version":"0.0.10","tasks_file":"<folder>/tasks.yaml","permissions":"skip","commit":"none"}
```

Durations are written as `3ms`, `1.001s`, and so on.

### task-N.log

`task-N.log` holds what happened during task `N`. Each line starts with the
local time, `HH:MM:SS`, then the text:

- Claude's output lines, from stdout and stderr.
- A `→ gate <command>` line when a gate starts, with the first line of the
  command.
- The gate's own stdout and stderr lines.
- With `--commit task`, a `→ commit <task name>` line and git's output lines.
  With `--commit run`, these lines go to the log of the last task that ran,
  because the run's commit comes after that task.

A real log from the gate-failure example:

```text
11:12:14 stub session: working on the task
11:12:14 {"state": "completed", "error": ""}
11:12:14 stub session note on stderr
11:12:14 → gate echo checking hello.txt; echo "gate note on stderr" >&2; test -s hello.txt
11:12:14 checking hello.txt
11:12:14 gate note on stderr
```

The stdout and stderr lines can interleave, so read them in order of time.

## Exit codes

- `0`: The run completed, or every task was already completed. A dry run exits
  0 for a valid file with no failed task.
- `1`: A task or gate failed, or the run hit an error after it started, such as
  a save that failed mid-run. The `error:` line names it.
- `2`: A usage error, such as an unknown flag, a bare `--commit`, a missing
  `-d` in plain mode, or a `--commit` value other than `none`, `task`, or `run`.
- `3`: Refused to start. Nothing ran and no log was written. The first stderr
  line is `error: refused: <reason>: <message>`. The reasons are listed in
  [Command-line reference](Command-line-reference#refusal-reasons).
- `4`: A commit failed, or the check before a commit found the task file or the
  log folder visible to git. The task is `failed`. See
  [Commit modes](Commit-modes#commit-safety) and
  [When a task fails](When-a-task-fails).
- `130` or `143`: Stopped by SIGINT (Ctrl-C) or SIGTERM. `run_finished` records
  `"result":"stopped"`.

The full table is in [Command-line reference](Command-line-reference#exit-codes).

## Commit and the log folder

With `--commit task` or `--commit run`, git must ignore the task file and the
`logs/` folder. Otherwise the run refuses to start. The `logs/` folder holds the
output of every session, so it must not be committed by accident:

```text
error: refused: log-folder-visible: --commit needs the log directory ignored by git or outside the repository: run/logs
```

Add the folder to `.gitignore`:

```gitignore
run/logs/
```

The same applies to the task file, which alr rewrites after each task:

```text
error: refused: task-file-visible: --commit needs the task file ignored by git or outside the repository: run/tasks.yaml
```

A committing run also needs a clean work tree when it starts, and no other
committing run may hold the repository's lock. See
[Commit modes](Commit-modes) for every check, the commit safety guards, and how
to continue after a failed or stopped run.

## Related

- [Permissions and the sandbox](Permissions-and-the-sandbox) explains the
  `permissions` and `sandbox_settings` fields.
- [When a task fails](When-a-task-fails) shows how to read a failure in these
  logs.
