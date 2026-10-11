# When a task fails

A task fails when its session reports `failed`, when a session produces no
valid result line, when a gate fails or times out, or when its commit fails
(see [A failed commit](#a-failed-commit)). alr then stops the run,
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

## A failed commit

With `--commit task` or `--commit run`, a task whose gates pass still fails when
git will not commit its work. The run exits 4, and the task is `failed` with the
reason. The reason is the first line of git's output, or of the hook's output:

```text
error: loop error: task 2: Add the second file failed: commit failed: <first line of git's output>
```

The full output is in `task-N.log`. In `run` mode the message names no task,
because the one commit covers every task that ran:

```text
error: loop error: commit failed: <first line of git's output>
```

A failed commit leaves its work staged in `task` mode. The check before each
commit can fail instead, when git can see the task file or the log folder. Then
nothing is staged, and the reason is `commit failed: task file visible: <path>`
or `commit failed: log folder visible: <logs dir>`. Either way the work is still
uncommitted, so clean up before you run again. See
[Commit modes](Commit-modes#after-a-failed-or-stopped-run).

### A save fails after a commit

If the commit lands and alr then cannot save `tasks.yaml`, the run exits 4, and
the error names the commit:

```text
error: loop error: commit <hash> was made but tasks.yaml was not updated; mark the tasks it covers completed before rerunning: <reason>
```

This happens in `task` and `run` mode, and after a stop too: the 4 replaces the
stop's 130 or 143. The commit exists, but the file still says `pending`, so a
plain rerun would do that work again. Set the `state` of each task the commit
covers to `completed` in `tasks.yaml`, then run again. In `run` mode the commit
body lists those tasks. In `task` mode the commit's subject is the task's name.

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
error: refused: failed-tasks: fix the failed tasks and set their state to pending before running
```

The table goes to stdout, and the `error:` line to stderr. The output also
contains color codes, which this page leaves out. The exit code is 3.

To reset failed tasks, pick one of these:

- Plain mode: pass `--reset-failed`. alr sets every failed task back to
  `pending` and starts the run, without asking:

  ```sh
  alr -d <folder> --yolo --plain --reset-failed
  ```

  `--reset-failed` cannot be combined with `--dry-run`. alr saves the reset
  only after the repository checks and the log folder have passed. If the save
  fails, the run is refused with `task-file-unwritable` and exits 3, and the
  file is left as it was.

- Full-screen view: press `r` before the run. The view asks first, then sets
  every failed task back to `pending`. The reset is not available in the same
  view after a run has ended. Quit and open the view again.

A failed task blocks the next run until it is reset. A reset sets the state back
to `pending` and clears the error. A reset does not undo any file changes the
session made.

## Work left in the tree

A failed or stopped task leaves its changes in the work tree. alr does not
revert them. What to do next depends on the commit mode:

- `none`: alr never runs git, so the tree is not checked and nothing needs
  discarding. Fix the cause, reset with `--reset-failed` if a task failed, and
  run again. The failed task's edits stay, and the next session sees them.
- `task`: each earlier task is already committed. Only the failed or
  interrupted task's files need discarding. A failed commit leaves them staged,
  so unstage them first.
- `run`: nothing is committed and nothing is completed. The work tree holds the
  work of every task that ran in this run, not only the failed or interrupted
  one. The tree was clean when the run started, so all of that work came from
  this run. Discard all of it, then run again. Do not commit it by hand: its
  tasks are still `pending`, so a commit would be redone by the next run.

With `--commit task` or `--commit run`, the next committing run refuses to
start until the work tree is clean:

```text
error: refused: dirty-tree: --commit needs a clean work tree; commit, stash, or remove:
?? work.txt
```

The exact commands, the `--reset-failed` call for each mode, and a caution about
the task file and the logs folder are in
[Commit modes](Commit-modes#after-a-failed-or-stopped-run).

## Related

- [Commit modes](Commit-modes) gives the steps after a failed or stopped
  committing run.
- [Reading the screen](Reading-the-screen) describes each part of the view.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the logs
  and the exit codes.
