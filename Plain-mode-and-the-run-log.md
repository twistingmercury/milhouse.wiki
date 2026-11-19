# Plain mode and the run log

Plain mode prints a run as text instead of opening the full-screen view. Either
way, every real run also writes a log folder beside the task file.

## When plain mode is used

milhouse only opens the full-screen view when stdin and stdout are both terminals.
If they aren't, or you pass `--plain`, you get plain mode. Piping the output is
enough to switch:

```sh
milhouse -d <folder> --yolo | tee run.out
```

Plain mode needs `-d`. Leave it off and milhouse stops with:

```text
error: required flag --dir not set
```

## What plain mode prints

For each pending task, milhouse prints the prompt the session gets, then the
session's output, including anything it writes to stderr. Each action gets an
`action:` line followed by its own output. A task that's already completed gets
one line and is skipped. A successful run prints nothing at the end.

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

A failed run ends with an `error:` line on stderr. See
[When a task fails](When-a-task-fails).

## Dry run

`--dry-run` checks the task file and prints what a run would do. It doesn't
start a session, run an action, or write anything, log folder included. You
don't need `--yolo` or a sandbox.

```sh
milhouse -d <folder> --dry-run
```

```text
   ID  STATE      NAME
   --  ---------  ----
    1  PENDING    Create hello.txt
    2  PENDING    Add a second line to hello.txt
task 2 actions: grep -c . hello.txt: 10m (default)
after_task: test -s hello.txt: 1m (action)
after_run: git push --dry-run: 10m (default)
my-run/tasks.yaml is valid
```

Each `task <id> actions:`, `after_task:`, or `after_run:` line shows the
timeout the action would get and where it came from: `flag` for
`--action-timeout`, `action` for the file, or `default` for the 10 minute
limit. The `task <id> actions:` lines come first, one per action in a task's
own list, in task order and then list order. Every task's actions are listed,
completed tasks included: the dry run reports the file, not the run.

After the actions, the dry run reads what your prompts and commands say and
prints a `warning:` line for each problem it finds:

```text
warning: task 2: completion-criteria: missing
```

After `warning:` comes where it found the problem (`task <id>`,
`shared prompt`, `after_task`, or `after_run`), the name of the check, and the
text it's complaining about. The checks are:

- `finish-block`: a task prompt doesn't end with a `Finish:` heading.
- `completion-criteria`: a task prompt has no `Completion criteria:` heading.
- `excluded-command-wrapped`: a prompt tells the session to run a command your
  sandbox excludes (like `docker *`), but wrapped in a redirect, a pipe, or an
  `echo`, which keeps it inside the sandbox where it can't work.
- `inline-variable`: a prompt tells the session to run `NAME=value command`,
  which the sandbox can refuse.
- `task-file-mentioned`: a task prompt or an action names `tasks.yaml`. An
  action can use `$MILHOUSE_TASK_FILE` instead.
- `no-check`: a task has no actions of its own and the file has no `after_task`
  to check it.

A warning doesn't change the result: the dry run still ends with `is valid` and
exits 0, and a real run never prints them. Add `--strict` to make any warning a
failure (`error: refused: task-file-warnings`, exit 3). The checks only look at
the text, so they can't tell whether a task is too big or in the wrong order.
`milhouse-task-review` does that; see
[Write a task file](Write-a-task-file#generate-a-task-file-with-claude-code).
Tasks that are already `completed` are skipped.

If a real run would add or update one of milhouse's sandbox files, the dry run lists
it first, as `sandbox: <path> (added on a real run)` or
`sandbox: <path> (updated on a real run)`. The same goes for skills, as
`skill: <path> (added on a real run)`. A dry run writes nothing.

With a sandbox, a `sandbox settings:` line names the file. With `--sandbox`,
the line reads `sandbox settings: <path> (<name>)`. If the file is one milhouse ships
and it's not in `~/.local/milhouse/sandboxes/` yet, it reads
`sandbox settings: <path> (<name>; added on a real run)`, because a real run
would add it first. A dry run adds nothing. A `--sandbox-settings` file prints
`sandbox settings: <path>`. With no sandbox file at all (`--yolo`, or no sandbox
chosen), it prints `sandbox rules skipped: no sandbox settings file` instead,
and skips the `excluded-command-wrapped` check.

milhouse won't do a dry run for the same reasons it won't do a real one, and it runs
the same checks in the same order. If the file has a failed task, the dry run
prints the table with the failed task marked, then
`error: refused: failed-tasks:`, and exits 3. You won't see `is valid`.
It also won't go ahead if it couldn't write to the log folder, though it
creates nothing while it checks. The reasons are listed in
[Command-line reference](Command-line-reference#refusal-reasons).

## Validate

`--validate` is a dry run with a review at the end. It prints everything the dry run
prints, and when there's no warning, it asks a fresh Claude to read your task
file with the `milhouse-task-review` skill.

```sh
milhouse -d <folder> --validate
```

```text
my-run/tasks.yaml is valid
review: asking Claude to read my-run/tasks.yaml (this uses tokens)
task=2 | order | Task 2 needs hello.txt, which no earlier task creates | ...
review log: my-run/logs/review-20261112T143822.log
```

The review can take a few minutes. Claude's reply is printed as it came: one
line per finding, or `NO FINDINGS`. A copy goes to `logs/review-<timestamp>.log`
in the run folder (mode 600, since it's Claude's words about your project). Two
reviews in the same second get a `-1` suffix on the second log. If milhouse can't
write the log, it prints a `warning: review log:` line and still shows the
reply.

Things worth knowing:

- It uses tokens, and it needs `claude` on your PATH. The review session can
  only read files; it can't change anything or run commands, and its MCP tools
  are turned off. Your usual Claude settings, hooks included, still load.
- If the dry run printed a warning, there's no review. milhouse prints
  `review skipped: the dry run found problems; fix them and run again`. With
  `--strict` a warning is a refusal (exit 3), so there's no review either.
- What the review finds never changes the exit code. It's the dry run's own.
- A review that can't run or can't finish (no `claude`, the skill missing, a
  non-zero exit from Claude, an empty reply, or no answer within 10 minutes)
  prints `error: review: <reason>` and exits 1. `--action-timeout` changes the
  10 minutes.
- Like a real run, it adds the skills and sandbox files milhouse ships when they're
  missing, or when they differ from the shipped copies, and says so with
  `Added <path>` and `Updated <path>` lines. A plain `--dry-run` only reports
  them.
- Ctrl-C, SIGTERM, and SIGHUP (a closed terminal) stop it. They exit 130, 143,
  and 129, and the log's last line says `stopped by` and the signal. milhouse also
  stops everything Claude started. The one thing it can't clean up is milhouse itself
  being killed with SIGKILL, which leaves the session running.
- A SIGHUP that was already ignored when milhouse started, as `nohup` leaves it,
  stays ignored, so the run keeps going after the terminal closes.

## The log folder

A real run creates a folder under `logs/` beside the task file:

```text
<folder>/logs/<timestamp>/
```

The timestamp is the local start time in the form `20261008T111201`. Two runs
that start in the same second get a suffix: the second run's folder ends in
`-1`, the third in `-2`. milhouse doesn't print the folder name, so list the
`logs/` folder to find the newest run.

Only you can read the folder (mode 700) and its files (mode 600), since they
hold Claude's output and action output.

Each run folder holds `run.jsonl` and one `task-N.log` for each task that ran.
If the file has `after_run` actions, their output goes to `task-0.log`, because
they belong to no task.

If milhouse won't run, it writes no log. That means no run folder, and no `logs/`
folder either if the run would have had to create it.

### run.jsonl

`run.jsonl` holds one JSON object per line. Each line has a `time` field in
RFC 3339 form, with the local offset, and an `event` field. These are the events
a real run writes:

- `run_started`: `version`, `tasks_file`, `permissions` (`sandbox` or `skip`),
  Also `sandbox_settings` and `action_timeout` when they are set
  (`sandbox_settings` is the absolute path of the sandbox file read, or the
  `--sandbox-settings` path as given; `action_timeout` records
  `--action-timeout`).
- `task_started`: `task` (the id), `name`.
- `session_finished`: `task`, `state`, `error` (when set), `duration`.
- `result_retry`: `task`, `session_id`, `recovered` (`true` when the follow-up
  gave a valid result line, `false` when it didn't). It comes before the
  `session_finished` line for that session.
- `action_finished`: `task`, `cmd`, `result` (`passed`, `failed`, or
  `timed_out`), `timeout`, `duration`. An `after_run` action carries
  `"task": 0`.
- `task_finished`: `task`, `state`, `error` (when set), `duration`. The state
  is `completed` or `failed`.
- `run_finished`: `result` (`completed`, `failed`, `run_failed`, or
  `stopped`). `run_failed` means an `after_run` action failed; the tasks stay
  `completed`, `error` (when set), `exit` (the code milhouse returns), `duration`.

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

The stdout and stderr lines can get mixed together, so go by the time.

## Exit codes

- `0`: The run completed, or every task was already completed. A dry run exits
  0 for a valid file with no failed task.
- `1`: A task or one of its actions failed, or the run hit an error
  after it started, such as a save that failed mid-run. The `error:` line says
  which. A `--validate` review that couldn't run or finish exits 1 too.
- `2`: A usage error, such as an unknown flag, a removed flag such as `--commit`,
  or a missing `-d` in plain mode.
- `3`: milhouse wouldn't start. Nothing ran and no log was written. The first stderr
  line is `error: refused: <reason>: <message>`. The reasons are listed in
  [Command-line reference](Command-line-reference#refusal-reasons).
- `4`: An `after_run` action failed. Every task stays `completed`, and
  `run_finished` records `"result":"run_failed"`. See
  [When a task fails](When-a-task-fails#a-failed-after_run-action).
- `129`, `130`, or `143`: Stopped by SIGHUP (a closed terminal), SIGINT
  (Ctrl-C), or SIGTERM. `run_finished` records `"result":"stopped"`.

The full table is in [Command-line reference](Command-line-reference#exit-codes).

## Commit and the log folder

milhouse doesn't check whether git can see the task file or the `logs/` folder. A
commit action takes whatever is in the work tree, and `logs/` holds the output
of every session, so keep it out of your commits. The commit action I suggest
unstages `$MILHOUSE_TASK_FILE` and `$MILHOUSE_LOG_DIR` for you. Having git ignore the run
folder, say `.local/` in `.gitignore`, works too.

The run folder has to be inside the git work tree for that action, or
`git reset` rejects its paths. See [Actions](Actions#committing-after-each-task) for the
action and the reason for each part.

## Related

- [Permissions and the sandbox](Permissions-and-the-sandbox) explains the
  `permissions` and `sandbox_settings` fields.
- [When a task fails](When-a-task-fails) shows how to read a failure in these
  logs.
