# Actions

An action is a shell command that alr runs itself, through `sh -c`, in the
folder you started `alr` from. The task file has two lists of actions under
`shared`. A commit is just an action: alr has no commit mode, does not look at
git, and does not promise a task its own commit.

The design is in
[ADR-026](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/02_architectural_decisions.md#adr-026-commits-are-actions-the-task-file-has-after_task-and-after_run).

## The two lists

Each entry has `action` (required) and `timeout` (optional, such as `90s` or
`10m`). Nothing else is allowed.

```yaml
shared:
  prompt: |
    ...
  after_task:
    - action: uv run pytest
      timeout: 10m
    - action: git add -A -- :/
    - action: git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"
    - action: git diff --cached --quiet || git commit -s -m "$ALR_TASK_NAME"
  after_run:
    - action: git push --dry-run
```

## One command per action

Give each command its own `action` entry instead of joining commands with
`&&`. alr runs the list in order and stops at the first failure, which is
what `&&` does, and it names the failed action in the task's reason, the
status line, and the Actions pane. With a chain, the reason names the whole
chain and you have to read the log to find which part failed. With one
command per action, the reason names the command.

The `||` in the commit action above is not a chain of two actions. It is one
step, "commit when something is staged", and it stays on one line.

| List         | When it runs                                            | If an action fails                                              |
| ------------ | ------------------------------------------------------- | --------------------------------------------------------------- |
| `after_task` | After each task's session reports `completed`, in order | The task is `failed` and later actions do not run; exit 1       |
| `after_run`  | Once at the end of every run that has no failed task    | The run stops, the tasks stay `completed`; exit 4               |

- A task is `completed` only after its session reported success and every
  `after_task` action exited 0. A failed or timed-out action saves the task as
  `failed`, with that action's text as the reason.
- `after_run` runs once, after the last task. It also runs when every task was
  already completed, so a rerun after an `after_run` failure retries it.
- A failed `after_run` action changes no task. Every task stays `completed`, so
  the rerun skips them all and runs `after_run` again.
- An absent `after_task` is undecided: the full-screen view asks for it.
  `after_task: []` is a decision that there are none. An absent `after_run` and
  `after_run: []` both mean none.
- Both lists go under `shared`. A per-task `after_task` or `after_run` is
  refused.

## Timeouts

Each action has a time limit. alr picks the first of these that applies:

1. `--action-timeout <duration>`, which overrides every action's own timeout.
2. The action's own `timeout`.
3. 10 minutes.

A timeout counts as a failure, but it is reported as a timeout:

```text
error: loop error: task 1: Wait too long failed: action "sleep 5" timed out after 1s
```

`alr --dry-run` prints each action's limit and where it came from. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## Environment variables

alr sets these on the action's process:

| Variable        | Value                           | Set for      |
| --------------- | ------------------------------- | ------------ |
| `ALR_TASK_FILE` | Absolute path of `tasks.yaml`   | both lists   |
| `ALR_LOG_DIR`   | Absolute path of the log folder | both lists   |
| `ALR_TASK_ID`   | The task's `id`                 | `after_task` |
| `ALR_TASK_NAME` | The task's `name`               | `after_task` |

Use them in double quotes, as `"$ALR_TASK_NAME"`, so a value is data to the
shell and never code. An `ALR_TASK_ID` or `ALR_TASK_NAME` inherited from an
outer alr does not reach `after_run` actions.

## The recommended commit actions

A commit is three actions. Put them last in `after_task`, because alr does not
undo an earlier action when a later one fails:

```yaml
after_task:
  - action: git add -A -- :/
  - action: git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "$ALR_TASK_NAME"
```

The bundled skill and template still write these as one action joined with
`&&`. Split it when you edit the file. Each part is there for a reason:

- `git add -A -- :/` adds everything from the repository root, wherever you
  started `alr`.
- `git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"` unstages the run folder's
  own files. alr rewrites `tasks.yaml` after every task and the logs hold every
  session's output, so neither belongs in a commit. An ignored run folder (for
  example `.local/` in `.gitignore`) works, and a visible one is still kept out.
- `git diff --cached --quiet ||` skips the commit when nothing is staged. A task
  that changed nothing has nothing to commit, and without this a clean tree
  makes the action fail.
- `git commit -s -m "$ALR_TASK_NAME"` commits with the task's name as the
  subject. Signing, hooks, and the message are the action's job.

The run folder (`tasks.yaml` and `logs/`) must be inside the git work tree for
the `git reset` action. If it is outside, git refuses the paths (exit 128), so
drop that action and keep the run folder out of the repository. A sandbox settings
file inside the repository needs its own `.gitignore` line or `git reset` path.

To commit once for the whole run, put the same three actions in `after_run`
with a fixed message. See the table below.

## Migrating from commit modes and gates

These were removed with no aliases. Each is refused with a message that names
its replacement:

| Before           | Now                                       |
| ---------------- | ----------------------------------------- |
| `--commit task`  | The commit actions last in `after_task`   |
| `--commit run`   | The commit actions in `after_run` (below) |
| `shared.gates`   | `shared.after_task`                       |
| `cmd:` in a gate | `action:`                                 |
| `--gate-timeout` | `--action-timeout`                        |

`--commit` itself now exits 2.

For `--commit run`, use actions such as these:

```yaml
after_run:
  - action: git add -A -- :/
  - action: git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "alr: tasks completed"
```

An `after_run` action has no `ALR_TASK_ID` or `ALR_TASK_NAME`, and it runs after
every task has already been saved `completed`.

The run log changed too: `gate_finished` is now `action_finished`, and the
`run_started` field `gate_timeout` is now `action_timeout`. Exit 4 used to mean
a failed commit. See [Plain mode and the run log](Plain-mode-and-the-run-log).

## Limits

- **alr ends only what it started.** After a SIGKILL of alr, an action or a
  Claude session can keep running. Prefer Ctrl-C or SIGTERM, which lets alr stop
  them, and after a SIGKILL check that nothing is still running before you
  rerun.
- **Nothing stops two runs from sharing a work tree.** alr takes no lock, so two
  runs in one tree can commit each other's changes.
- **A task is not guaranteed its own commit.** The commit actions take whatever
  is in the work tree.
- **An earlier action's effects stay when a later one fails.** Order is yours to
  get right. A failed `after_task` action leaves the task's file changes in the
  work tree too.

## Related

- [Write a task file](Write-a-task-file) lists the task-file rules.
- [When a task fails](When-a-task-fails) shows a failed action and how to
  continue.
- [Command-line reference](Command-line-reference) lists `--action-timeout` and
  the exit codes.
