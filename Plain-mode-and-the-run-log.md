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
session's output. Lines that the session writes to stderr appear as well. An
action prints an `action:` line, then its own output. A task that is already completed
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
action: test -s hello.txt
...
```

A failed run ends with a line on stderr that starts with `error:`. See
[When a task fails](When-a-task-fails).

## Dry run

`--dry-run` checks the task file and prints what a run would do. It starts no
session, runs no action, and writes nothing, including no log folder. It needs
neither `--yolo` nor a sandbox file.

```sh
alr -d <folder> --dry-run
```

```text
   ID  STATE      NAME
   --  ---------  ----
    1  PENDING    Create hello.txt
    2  PENDING    Add a second line to hello.txt
after_task: test -s hello.txt: 1m (action)
after_run: git push --dry-run: 10m (default)
my-run/tasks.yaml is valid
```

Each `after_task:` or `after_run:` line gives the timeout the action would use
and where it came from: `flag` for `--action-timeout`, `action` for the file, or
`default` for the 10 minute limit. With a sandbox file, a `sandbox settings:`
line names it. With `--sandbox`, the line reads
`sandbox settings: <folder>/sandbox.json (tight preset; written on a real run)`,
and nothing is written.

A dry run is refused the same way as a real run, with the same checks in the
same order. If the file holds a failed task, the dry run prints the table with
the failed task marked, then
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
because they hold Claude's output and action output.

Each run folder holds `run.jsonl` and one `task-N.log` for each task that ran.
If the file has `after_run` actions, their output goes to `task-0.log`, because
they belong to no task.

A refused run writes no log. It leaves no run folder, and no `logs/` folder that
the refused run had to create.

### run.jsonl

`run.jsonl` holds one JSON object per line. Each line has a `time` field in
RFC 3339 form, with the local offset, and an `event` field. These are the events
a real run writes:

- `run_started`: `version`, `tasks_file`, `permissions` (`sandbox` or `skip`),
  Also `sandbox_settings` and `action_timeout` when they are set
  (`action_timeout` records `--action-timeout`).
- `task_started`: `task` (the id), `name`.
- `session_finished`: `task`, `state`, `error` (when set), `duration`.
- `action_finished`: `task`, `cmd`, `result` (`passed`, `failed`, or
  `timed_out`), `timeout`, `duration`. An `after_run` action carries
  `"task": 0`.
- `task_finished`: `task`, `state`, `error` (when set), `duration`. The state
  is `completed` or `failed`.
- `run_finished`: `result` (`completed`, `failed`, `run_failed`, or
  `stopped`). `run_failed` means an `after_run` action failed; the tasks stay
  `completed`, `error` (when set), `exit` (the code alr returns), `duration`.

A `run_started` line from a real run, with the path shortened to `<folder>`:

```json
{"time":"2026-10-08T14:02:15-05:00","event":"run_started","version":"0.1.1","tasks_file":"<folder>/tasks.yaml","permissions":"skip"}
```

Durations are written as `3ms`, `1.001s`, and so on.

### task-N.log

`task-N.log` holds what happened during task `N`. Each line starts with the
local time, `HH:MM:SS`, then the text:

- Claude's output lines, from stdout and stderr.
- A `→ action <command>` line when an action starts, with the first line of the
  command.
- The action's own stdout and stderr lines, git's included when the action is a
  commit.

`task-0.log` holds the same for `after_run` actions.

A real log from the action-failure example (recorded before v0.1.1, when the
marker read `→ gate`):

```text
11:12:14 stub session: working on the task
11:12:14 {"state": "completed", "error": ""}
11:12:14 stub session note on stderr
11:12:14 → action echo checking hello.txt; echo "action note on stderr" >&2; test -s hello.txt
11:12:14 checking hello.txt
11:12:14 action note on stderr
```

The stdout and stderr lines can interleave, so read them in order of time.

## Exit codes

- `0`: The run completed, or every task was already completed. A dry run exits
  0 for a valid file with no failed task.
- `1`: A task or one of its `after_task` actions failed, or the run hit an error
  after it started, such as
  a save that failed mid-run. The `error:` line names it.
- `2`: A usage error, such as an unknown flag, a removed flag such as `--commit`,
  or a missing `-d` in plain mode.
- `3`: Refused to start. Nothing ran and no log was written. The first stderr
  line is `error: refused: <reason>: <message>`. The reasons are listed in
  [Command-line reference](Command-line-reference#refusal-reasons).
- `4`: An `after_run` action failed. Every task stays `completed`, and
  `run_finished` records `"result":"run_failed"`. See
  [When a task fails](When-a-task-fails#a-failed-after_run-action).
- `130` or `143`: Stopped by SIGINT (Ctrl-C) or SIGTERM. `run_finished` records
  `"result":"stopped"`.

The full table is in [Command-line reference](Command-line-reference#exit-codes).

## Commit and the log folder

alr does not check whether git can see the task file or the `logs/` folder. A
commit action takes whatever is in the work tree, and the `logs/` folder holds
the output of every session, so keep it out of the commit. The recommended
commit action unstages `$ALR_TASK_FILE` and `$ALR_LOG_DIR` for you. Git ignoring
the run folder, for example `.local/` in `.gitignore`, also works.

The run folder must be inside the git work tree for that action, or `git reset`
refuses its paths. See [Actions](Actions#the-recommended-commit-action) for the
action and the reason for each part.

## Related

- [Permissions and the sandbox](Permissions-and-the-sandbox) explains the
  `permissions` and `sandbox_settings` fields.
- [When a task fails](When-a-task-fails) shows how to read a failure in these
  logs.
