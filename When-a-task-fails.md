# When a task fails

A task fails when its session reports `failed`, when a session produces no
valid result line, or when a gate fails or times out. alr then stops the run,
marks the task `failed`, and saves the reason. alr makes one attempt per task
per run and never retries on its own.

## How a failure looks

The plain output ends with an `error:` line on stderr, and the exit code is 1.
This is a gate that failed. The gate ran `test -s hello.txt`, and the file was
missing:

```text
gate: test -s hello.txt
error: loop error: task 1: Create hello.txt failed: gate "test -s hello.txt" failed: exit status 1
```

A session that reports `failed` gives its own reason:

```text
error: loop error: task 1: Create hello.txt failed: could not write hello.txt
```

A gate over its timeout is reported as a timeout, not as a failure:

```text
error: loop error: task 1: Wait too long failed: gate "sleep 5" timed out after 1s
```

The full-screen view shows the same failure in its own way. The summary pop-up
reads "Run failed" and names the task and its reason. The failed task has a
cross in the Tasks pane, and the failed gate has a cross in the Gates & commits
pane.

![The Run failed pop-up](images/view-run-failed.png)

*The pop-up after a failed run. It names the failed task and the gate that
failed.*

![The Tasks pane with a failed task marked with a cross](images/view-failed-tasks-pane.png)

*The Tasks pane after the failure. Tasks 1 and 2 are complete, and task 3 is
marked with a cross.*

![The Gates and commits pane with a failed gate](images/view-failed-gates-pane.png)

*The failed gate is marked with a cross in the Gates & commits pane.*

![The Task pane holding the failing output](images/view-failed-task-pane.png)

*The Task pane keeps the output of the failed task, so you can read the
failure where it happened.*

![The strip after a failed run, with Start greyed out](images/view-failed-strip-and-menu.png)

*After a run ends, Start is greyed out. Folder, Permissions, and Reset are also
greyed out for the rest of that session. The strip in this capture reads
`Commit: per task`. In v0.0.10 the Commit dropdown starts at `none`.*

## What to read

Read these in order:

1. The `error:` line. It names the task and the first thing that failed.
2. The task's log, `<folder>/logs/<timestamp>/task-N.log`. It holds Claude's
   output, the gate command, and the gate's own output on both streams.
3. The task in `<folder>/tasks.yaml`. alr saved the state and the reason:

   ```yaml
   - id: 1
     name: Create hello.txt
     prompt: |
       ...
     state: failed
     error: 'gate "test -s hello.txt" failed: exit status 1'
   ```

The same reason is in the `task_finished` line of `run.jsonl`. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Fix the cause

Most failures come from the task prompt or from the project's state:

- The session could not do the work. Make the prompt more specific, or split
  the task into smaller tasks. Usually this means editing the task's `prompt`.
- A gate checks something the session did not produce. Check the gate command
  against the task's prompt.
- The project is in a bad state, for example a test was already failing before
  the run. Fix it by hand, then reset the task.

Leave `error` alone. A reset clears it, and a new failure writes a new one. To
skip a task, delete it from the file.

## Reset and run again

A file that holds a failed task cannot start a run. alr refuses it and prints
every task, with the failed ones marked:

```text
Some tasks failed previous runs:
   ID  STATE      NAME
   --  ---------  ----
❌  1  FAILED     Create hello.txt  ← Needs review!
    2  PENDING    Add a second line to hello.txt
error: fix the failed tasks and set their state to pending before running
```

The output also contains color codes, which this page leaves out. The exit
code is 1.

To reset failed tasks, pick one of these:

- Plain mode: pass `--reset-failed`. alr sets every failed task back to
  `pending` and starts the run, without asking:

  ```sh
  alr -d <folder> --yolo --plain --reset-failed
  ```

  `--reset-failed` cannot be combined with `--dry-run`.

- Full-screen view: press `r` before the run. The view asks first, then sets
  every failed task back to `pending`. The reset is not available in the same
  view after a run has ended. Quit and open the view again.

A failed task blocks the next run until it is reset. A reset sets the state back
to `pending` and clears the error. A reset does not undo any file changes the
session made.

## Work left in the tree

A failed or stopped task leaves its changes in the work tree. alr does not
revert them. With `--commit task` or `--commit run`, the next committing run
refuses to start until the work tree is clean. For example, a failed task in
`task` mode can leave `work.txt`:

```text
error: --commit needs a clean work tree; commit, stash, or remove:
?? work.txt
```

The steps depend on the mode. In `task` mode, only the failed or interrupted
task's files need discarding. In `run` mode, the work tree also holds the work
of every task that completed in the run, and that work must be committed by
hand. Do not stash or clean it. Follow the steps for your mode in
[Commit modes](Commit-modes#after-a-failed-or-stopped-run). They also cover the
reset.

## Related

- [Commit modes](Commit-modes) gives the steps after a failed or stopped
  committing run.
- [Reading the screen](Reading-the-screen) describes each part of the view.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the logs
  and the exit codes.
