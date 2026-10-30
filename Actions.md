# Actions

Actions are the shell commands alr runs for you around each task: run the
tests, commit, push, whatever you like. They live in two lists under `shared`
in the task file. Committing is just one more action. alr doesn't know or care
about git, so if you want a commit after every task, you ask for it here.

The thinking behind this is in
[ADR-026](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/02_architectural_decisions.md#adr-026-commits-are-actions-the-task-file-has-after_task-and-after_run).

## The two lists

Each entry has an `action` and, if you want one, a `timeout` such as `90s` or
`10m`. That's all an entry can hold.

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

| List         | When it runs                                  | If an action fails                                  |
| ------------ | --------------------------------------------- | --------------------------------------------------- |
| `after_task` | After each task, once Claude says it finished | The task is marked failed and the run stops; exit 1 |
| `after_run`  | Once at the end, if no task failed            | The run stops, but the tasks stay done; exit 4      |

A few things worth knowing:

- A task counts as done only when Claude says it finished and every
  `after_task` action passes. If one fails or runs out of time, the task is
  marked failed and the reason is that command. The actions after it don't run.
- `after_run` runs at the end of every run that has no failed task, even one
  where every task was already done. So if an `after_run` action fails, just
  run the folder again: alr skips the finished tasks and retries `after_run`.
- Leave `after_task` out and the full-screen view asks you what it should be.
  Write `after_task: []` and it knows you want none. For `after_run`, leaving
  it out and writing `[]` mean the same thing: none.
- Both lists go under `shared`. alr won't accept them on a single task.

## One command per action

alr doesn't mind how you write an action. `make test && git commit -am done`
is one action and works fine. After a few months of running loops, though,
I'd suggest giving each command its own entry, as the example above does.

The reason is what you see when something breaks. alr already runs the list in
order and stops at the first failure, so you lose nothing by splitting a chain.
What you gain is that the failure names the exact command, in the task's
reason, the status line, and the Actions pane. With a chain, it names the
whole chain and you're off to the log to work out which part fell over.

If you really do need a bunch of commands to run as one step, put them in a
shell script and make the action call the script. The action stays simple,
the script is where the logic lives, and you can run it by hand to debug it.

The `||` in the commit action is the one place I'd keep things on a line. It's
not two commands, it's one step: "commit if there's anything to commit".

## Timeouts

Every action has a time limit. alr uses the first of these it finds:

1. `--action-timeout <duration>` on the command line, which overrides every
   action's own timeout.
2. The action's own `timeout`.
3. 10 minutes.

Running out of time fails the task like any other failure, but the message
says so:

```text
error: loop error: task 1: Wait too long failed: action "sleep 5" timed out after 1s
```

`alr --dry-run` prints each action's limit and where it came from. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## Environment variables

Your actions can use these:

| Variable        | Value                           | Set for      |
| --------------- | ------------------------------- | ------------ |
| `ALR_TASK_FILE` | Absolute path of `tasks.yaml`   | both lists   |
| `ALR_LOG_DIR`   | Absolute path of the log folder | both lists   |
| `ALR_TASK_ID`   | The task's `id`                 | `after_task` |
| `ALR_TASK_NAME` | The task's `name`               | `after_task` |

Put them in double quotes, as `"$ALR_TASK_NAME"`, so the shell treats the
value as text and never as a command. `after_run` actions don't get the two
task variables, even if an outer alr set them.

## Committing after each task

The three commit actions from the example are what I use. Put them last in
`after_task`, since alr doesn't undo earlier actions when a later one fails:

```yaml
after_task:
  - action: git add -A -- :/
  - action: git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "$ALR_TASK_NAME"
```

The bundled skill and template still write these as one action joined with
`&&`. Feel free to split it when you edit the file. Here's what each one is
for:

- `git add -A -- :/` stages everything from the repository root, wherever you
  started `alr`.
- `git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"` takes the run folder's own
  files back out. alr rewrites `tasks.yaml` after every task and the logs hold
  every session's output, so neither belongs in a commit. This works whether
  the run folder is ignored (say, `.local/` in `.gitignore`) or not.
- `git diff --cached --quiet ||` skips the commit when nothing is staged. A
  task that changed nothing has nothing to commit, and without this a clean
  tree would make the action fail.
- `git commit -s -m "$ALR_TASK_NAME"` commits with the task's name as the
  subject. Signing, hooks, and the message are all up to you.

The run folder (`tasks.yaml` and `logs/`) has to be inside the git work tree
for the `git reset` action. If it's outside, git refuses the paths (exit 128),
so drop that action and keep the run folder out of the repository. A sandbox
settings file inside the repository needs its own `.gitignore` line or
`git reset` path too.

To commit once for the whole run instead, put the same three actions in
`after_run` with a fixed message. There's an example in the next section.

## Coming from commit modes and gates

These are gone, with no aliases. Use one of them and alr stops with a message
that names its replacement:

| Before           | Now                                       |
| ---------------- | ----------------------------------------- |
| `--commit task`  | The commit actions last in `after_task`   |
| `--commit run`   | The commit actions in `after_run` (below) |
| `shared.gates`   | `shared.after_task`                       |
| `cmd:` in a gate | `action:`                                 |
| `--gate-timeout` | `--action-timeout`                        |

`--commit` on its own exits 2.

For what `--commit run` used to do:

```yaml
after_run:
  - action: git add -A -- :/
  - action: git reset -q -- "$ALR_TASK_FILE" "$ALR_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "alr: tasks completed"
```

Remember that `after_run` actions have no `ALR_TASK_ID` or `ALR_TASK_NAME`,
and that by the time they run every task has already been saved as done.

The run log changed too: `gate_finished` is now `action_finished`, and the
`run_started` field `gate_timeout` is now `action_timeout`. Exit 4 used to mean
a failed commit. See [Plain mode and the run log](Plain-mode-and-the-run-log).

## Things to watch for

- **alr only stops what it started.** If alr itself is killed with SIGKILL, an
  action or a Claude session can keep going. Stop it with Ctrl-C or SIGTERM
  instead, which lets alr clean up, and after a SIGKILL check nothing is still
  running before you start again.
- **Two runs can share a work tree.** alr takes no lock, so two runs in one tree
  can commit each other's changes.
- **A task doesn't get its own commit.** The commit actions take whatever is in
  the work tree at the time.
- **Earlier actions stick when a later one fails.** Order is yours to get
  right. A failed `after_task` action also leaves the task's file changes in
  the work tree.

## Related

- [Write a task file](Write-a-task-file) covers the task-file rules.
- [When a task fails](When-a-task-fails) shows a failed action and how to carry
  on.
- [Command-line reference](Command-line-reference) covers `--action-timeout`
  and the exit codes.
