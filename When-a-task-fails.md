# When a task fails

A task fails when its session reports `failed`, when a session still has no
valid result line after milhouse asks for it once, or when one of its own or
`after_task` actions fails or times out (a commit is one of those actions). When
that happens, milhouse stops the run, marks the task `failed`, and saves the reason.
A failed `after_run` action is different; see
[A failed after_run action](#a-failed-after_run-action). milhouse tries each task
once per run and never retries on its own. The one extra try is for a dropped
result line; see [A dropped result line](#a-dropped-result-line).

## How a failure looks

In plain mode the output ends with an `error:` line on stderr, and the exit code
is 1. Here's an action that failed. The action ran `test -s hello.txt`, and the file
was missing:

```text
action: test -s hello.txt
error: loop error: task 1: Create hello.txt failed: action "test -s hello.txt" failed: exit status 1
```

A session that reports `failed` gives its own reason:

```text
error: loop error: task 1: Create hello.txt failed: could not write hello.txt
```

An action that goes over its timeout says so:

```text
error: loop error: task 1: Wait too long failed: action "sleep 5" timed out after 1s
```

The full-screen view shows the same failure its own way. The summary pop-up
reads "Run failed" and names the task and its reason. The failed task has a
cross in the Tasks pane, and the failed action has a cross in the Actions pane.

![The Run failed pop-up](images/view-run-failed.png)

*The pop-up after a failed run. It names the failed task and the action that
failed.*

![The Tasks pane with a failed task marked with a cross](images/view-failed-tasks-pane.png)

*The Tasks pane after the failure. Tasks 1 and 2 are complete, and task 3 is
marked with a cross.*

![The old Gates and commits pane with a failed gate](images/view-failed-gates-pane.png)

*The failed gate is marked with a cross. This capture predates v0.1.1 and
shows the Gates & commits pane, which is now the Actions pane.*

![The Task pane holding the failing output](images/view-failed-task-pane.png)

*The Task pane keeps the output of the failed task, so you can read the
failure where it happened.*

![The strip after a failed run, with Start greyed out](images/view-failed-strip-and-menu.png)

*After a run ends, Start is greyed out. Folder, Permissions, and Reset are also
greyed out for the rest of that session. This capture predates v0.1.1 and
shows a Commit setting in the strip, which no longer exists.*

## A dropped result line

Sometimes a session does the work and then forgets the result line. When a
session exits cleanly without one, milhouse picks the same session back up, once, and
asks for only that line. If the answer is a valid line, milhouse uses it and the run
goes on as usual. If it isn't, the task fails with:

```text
error: loop error: task 1: Create hello.txt failed: session exited 0 but wrote no result line, even after one follow-up
```

The work may well be done, so look at the work tree before you rerun. A rerun
is safe either way. A session that exits with an error gets no follow-up. The
run log notes each follow-up as a `result_retry` line.

## A failed after_task action

If one of a task's own actions or an `after_task` action fails or runs out of
time, the task is marked failed. The later actions don't run, and the run exits 1. The reason is the action's text
and how it failed. A failed commit action reads the same way, and because each
command is its own action, the reason names the one that failed:

```text
error: loop error: task 2: Add the second file failed: action "git diff --cached --quiet || git commit -s -m \"$MILHOUSE_TASK_NAME\"" failed: exit status 1
```

The action's full output, including git's, is in `task-N.log`. Earlier actions
of the same task aren't undone, and the task's file changes stay in the work
tree. See
[Actions](Actions#things-to-watch-for).

## A failed after_run action

An `after_run` action runs once, after the last task, so it belongs to no task.
If one fails or times out, the run stops and exits 4:

```text
error: loop error: action "git push --dry-run" failed: exit status 1
```

Every task stays `completed`, and the run log records the result `run_failed`.
The action's output is in `task-0.log` in the run's log folder. Fix the cause
and run again: `after_run` also runs when every task is already completed, so
the rerun skips the tasks and retries only `after_run`. You don't need
`--reset-failed`, since no task failed.

## What to read

Start at the top and work down:

1. The `error:` line. It names the task and the first thing that failed.
2. The task's log, `<folder>/logs/<timestamp>/task-N.log`. It holds Claude's
   output, the action command, and the action's own output on both streams.
   For an `after_run` failure, read `task-0.log`.
3. The task in `<folder>/tasks.yaml`. milhouse saves the state and the reason there:

   ```yaml
   - id: 1
     name: Create hello.txt
     prompt: |
       ...
     state: failed
     error: 'action "test -s hello.txt" failed: exit status 1'
   ```

The same reason is in the `task_finished` line of `run.jsonl`. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Fix the cause

Most failures come from the task prompt or from the project's state:

- The session couldn't do the work. Make the prompt more specific, or split
  the task into smaller ones. Usually that means editing the task's `prompt`.
- An action checks for something the session never produced. Compare the
  action's command with the task's prompt.
- The project is in a bad state, for example a test was already failing before
  the run. Fix it by hand, then reset the task.

Leave `error` alone. A reset clears it, and a new failure writes a new one. To
skip a task, delete it from the file.

## Reset and run again

A file with a failed task can't start a run. milhouse won't run it, and it prints
every task with the failed ones marked:

```text
Some tasks failed previous runs:
   ID  STATE      NAME
   --  ---------  ----
❌  1  FAILED     Create hello.txt  ← Needs review!
    2  PENDING    Add a second line to hello.txt
error: refused: failed-tasks: fix the failed tasks and set their state to pending before running
```

The table goes to stdout, and the `error:` line to stderr. The output has
color codes too, which this page leaves out. The exit code is 3.

To reset failed tasks, pick one of these:

- Plain mode: pass `--reset-failed`. milhouse sets every failed task back to
  `pending` and starts the run, without asking:

  ```sh
  milhouse -d <folder> --yolo --plain --reset-failed
  ```

  `--reset-failed` can't be combined with `--dry-run`. milhouse saves the reset
  only after the other checks and the log folder have passed. If the save
  fails, milhouse won't run it: it stops with `task-file-unwritable`, exits 3, and
  leaves the file as it was.

- Full-screen view: press `r` before the run. The view asks first, then sets
  every failed task back to `pending`. The reset isn't available in the same
  view once a run has ended. Quit and open the view again.

A failed task blocks the next run until you reset it. A reset sets the state
back to `pending` and clears the error. It doesn't undo any file changes the
session made.

## Work left in the tree

A failed or stopped task leaves its changes in the work tree. milhouse doesn't
revert them, and it doesn't touch git, so it checks nothing about the tree. Fix
the cause, reset with `--reset-failed` if a task failed, and run again. The
failed task's edits stay, and the next session sees them.

If you want a clean start, discard the leftovers yourself first. Don't run
`git clean -fdx`: the `-x` option also deletes ignored files, which can include
the task file and the logs.

## Related

- [Actions](Actions) describes the two action lists and their limits.
- [Reading the screen](Reading-the-screen) describes each part of the view.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the logs
  and the exit codes.
