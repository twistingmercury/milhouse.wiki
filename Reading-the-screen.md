# Reading the screen

The full-screen view is the default when alr runs in a terminal. It is
keyboard-only: alr does not read the mouse, so use the keys shown in the menu
buttons. The view has four parts, from top to bottom: the strip, the menu row,
the panes, and the status line.

## The strip

![The strip and the menu row during a run](images/view-strip-and-menu.png)

*The strip, with the Commit, Permissions, and Logging settings and the Start
button, above the menu row. This capture was taken with the Commit dropdown at
`per task`, which v0.0.9 showed by default. In v0.0.10 the dropdown starts at
`none`.*

- **Commit.** Chooses what the run commits: `none` (the default), `per task`
  (`--commit task`), or `after all` (`--commit run`). It starts from the
  `--commit` flag and locks when the run starts. If you choose `per task` or
  `after all` outside a git work tree, a note says that nothing will be
  committed. See [Commit modes](Commit-modes).
- **Permissions.** Shows the choice: `sandbox`, `skip`, or `not chosen`. See
  [Permissions and the sandbox](Permissions-and-the-sandbox).
- **Logging.** `on` writes the run's log folder. `off` writes none. The dropdown
  locks when the run starts.
- **Start.** Starts the run when the view is ready. While a run goes, the button
  turns into a stop button. After the run it is greyed out.

When the view cannot start a run, a line above the menu row gives the reason,
for example `choose how sessions run` or `1 failed task: press r to reset`.

## The menu row

Each menu button shows its key in brackets. The key works wherever the button
is visible.

- `s`, **(s)tart**: starts the run when the view is ready. During a run, the
  button becomes the stop button.
- `f`, **(f)older**: opens the run folder dialog. Greyed out during a run.
- `p`, **(p)ermissions**: opens the permissions dialog. Greyed out during a run.
- `g`, **(g)ates**: opens the gates dialog. Gates are written to `tasks.yaml`
  when you press Start. Does nothing during a run.
- `r`, **(r)eset**: asks, then sets failed tasks back to pending. Greyed out
  during a run.
- `t`, **(t)asks**: shows `tasks.yaml`, read-only. Works at any time.
- `x`, **sandbo(x)**: shows the sandbox settings file, read-only. Works at any
  time.
- `q`, **(q)uit**: quits the view when no run is going. Greyed out during a run.
- Ctrl-C: stops the run. With no run going, exits the view.
- Esc: closes a dialog without an answer.

Folder, Permissions, Reset, and Quit are also greyed out after a run ends. The
view stays open after the run so you can read the result, and the Tasks and Task
panes stay as they were. Press `q` to quit.

Dialogs are for choosing and checking values. The Folder and Permissions
dialogs apply their answer when you press OK. In the Gates dialog, Add and
Remove change a list, and Done keeps it. Nothing from the Gates dialog is written
to `tasks.yaml` until you press Start. Cancel, or Esc, leaves the setting as it
was.

## The Tasks pane

![The Tasks pane during a run](images/view-tasks-pane.png)

*One row per task. The arrow marks the running task. The Time column counts
the running task up and keeps each finished task's time.*

The first column shows each task's state:

- `·`: pending.
- `▶`: running now.
- `✔`: completed.
- `✖`: failed.
- `●`: passed its gates and waits for the commit. Only `run` mode has this
  state. If the run ends without the commit, the row returns to `·`. A failed
  commit marks the last such row `✖`.

The view moves the highlight to the running task. Move the cursor with the
arrow keys to read another task's output in the Task pane.

![The Tasks pane after a six-task loop, with every task completed](images/view-completed-tasks-pane.png)

*A finished loop. Tasks 1 and 2 have no time, because an earlier session of the
same loop finished them. The view shows an already completed task without a
time. Tasks 3 to 6 ran in this session and keep their times.*

## The Gates & commits pane

![The Gates & commits pane during a run](images/view-gates-pane.png)

*Each gate result, with its time, and a commit line after each commit. The task
number comes first.*

Each gate line starts with the task number, then a mark, the command, and its
time. The marks are `✔` for a passed gate, `✖` for a failed gate, and `⏱` for a
gate that timed out. After a commit, the pane shows `<task>. commit <hash>` with
the first seven characters of the commit hash.

![The Gates & commits pane after a six-task loop](images/view-completed-gates-pane.png)

*Each completed task shows its gate results, then a commit line.*

## The status line

![The status line during a run](images/view-status-line.png)

*The status line above the Task pane, while task 2 of 6 runs its session.*

The status line says where the run is. Its parts are, in order:

1. `task n of N`: the task that is running, out of the pending tasks at Start.
2. The step: `session`, `gate k of M: <command>`, or `commit`.
3. The step's time.
4. `run <time>`: the time since Start.

The line is empty before the first task starts and after the run ends. Between
tasks it shows only `task n of N · run <time>`. In a narrow window the step is
cut with `…` so the times still show.

## The Task pane

![The Task pane during a run](images/view-task-pane.png)

*The Task pane title names the task on show. Claude's tool use appears as
`→ <tool> <target>` lines.*

The Task pane follows the running task. Its title names the task it shows, such
as `Task: 2 <name>`. It shows the last 5,000 lines of a task, and the run log
keeps every line. A gate's command appears as `→ gate <command>`, and its output
follows it.

## Stop

Press Ctrl-C, or the stop button, to stop a run. The first press cancels the
task that is running. Nothing is saved for that task, so the next run starts it
again. A commit that is under way gets a short grace period to finish cleanly.

A second press while the stop is under way does not exit at once. The view
waits, for about three seconds at most, for the stop to finish, then exits.

The view exits with the same codes as plain mode. A stop by Ctrl-C exits 130.
A stop by SIGTERM, such as `kill` from another terminal, exits 143. A stop that
lands after a commit has landed still saves the tasks that commit covers, so the
rows show them as completed. Rows that were not saved return to pending.

## The summary pop-up

![The Run finished pop-up after a completed run](images/view-run-done.png)

*The pop-up after a completed run. Its first line says "Run finished", and the
second gives the outcome and the time.*

When the run ends, a pop-up shows the outcome and the time: `Run done in <time>`
for a completed run, `Run failed in <time>` for a failed run, or `Run stopped
in <time>` for a stop. A failed or stopped run also gives the reason under the
time. Press Close, or Esc, to dismiss it.

The bottom line of the view repeats the outcome and the time after the pop-up
closes, for example `done in 4m 23s`.

![The bottom line of the view after a completed run](images/view-completed-status-line.png)

*The bottom line after the pop-up closes.*

For a failed run, see [When a task fails](When-a-task-fails).

## Related

- [Your first run](Your-first-run) walks through a run from start to finish.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the same
  run without the view.
