# Reading the screen

The full-screen view is the default when milhouse runs in a terminal. It's
keyboard-only: milhouse doesn't read the mouse, so use the keys shown on the menu
buttons. The view has four parts, top to bottom: the strip, the menu row,
the panes, and the status line.

## The strip

![The strip and the menu row during a run](images/view-strip-and-menu.png)

*The strip and the menu row during a run. The Start button has become the stop
button, and the buttons you can't use during a run are greyed out.*

The strip holds the Permissions and Logging settings and the Start button.
There's no Commit setting, because a commit is an action in the task file. See
[Actions](Actions).

- **Permissions.** Shows what you picked: `sandbox (<name>)`, such as
  `sandbox (tight)`, `sandbox (<path>)` for a `--sandbox-settings` file, `skip`,
  or `not chosen`. See
  [Permissions and the sandbox](Permissions-and-the-sandbox).
- **Logging.** `on` writes the run's log folder, and `off` doesn't write one.
  The dropdown locks once the run starts.
- **Start.** Starts the run once the view is ready. While a run is going, it
  turns into a stop button, and after the run it's greyed out.

When the view can't start a run, a line above the menu row tells you why, for
example `choose how sessions run` or `1 failed task: press r to reset`.

## The menu row

Each menu button shows its key in brackets. The key works wherever the button
is visible.

- `s`, **(s)tart**: starts the run once the view is ready. During a run, the
  button becomes the stop button.
- `f`, **(f)older**: opens the run folder dialog. Greyed out during a run.
- `p`, **(p)ermissions**: opens the permissions dialog. Greyed out during a run.
- `a`, **(a)ctions**: opens the Actions dialog, which holds two lists, "After
  each task" and "After the run". The actions are written to `tasks.yaml` when
  you press Start. Does nothing during a run.
- `r`, **(r)eset**: asks, then sets failed tasks back to pending. Greyed out
  during a run.
- `t`, **(t)asks**: shows `tasks.yaml`, read-only. Works at any time.
- `x`, **sandbo(x)**: shows the chosen sandbox file, read-only. Works at any
  time.
- `q`, **(q)uit**: quits the view when no run is going. Greyed out during a run.
- Ctrl-C: stops the run. With no run going, exits the view.
- Esc: closes a dialog without answering it.

Folder, Permissions, Reset, and Quit are also greyed out after a run ends. The
view stays open after a failed or stopped run so you can read the result, and
the Tasks and Task panes stay as they were. Press `q` to quit. After a completed
run, the summary's Exit button ends milhouse for you.

Dialogs are where you choose and check values. The Folder and Permissions
dialogs apply your answer when you press OK. In the Actions dialog, Add and
Remove change a list, and Done keeps it. Nothing from the Actions dialog is
written to `tasks.yaml` until you press Start. Cancel or Esc leaves the setting
as it was.

![The Run folder dialog](images/view-folder-dialog.png)

*The Run folder dialog. Type a path, or pick a folder in the tree, then press
OK.*

![The Actions dialog with four after-task actions and one after-run action](images/view-actions-dialog.png)

*The Actions dialog. Each line is one action with its timeout in brackets. Add
takes the command and timeout from the two fields below the lists.*

![The tasks dialog showing tasks.yaml](images/view-tasks-dialog.png)

*The `(t)asks` dialog shows the task file as it is on disk, read-only.*

## The Tasks pane

![The Tasks pane during a run](images/view-tasks-pane.png)

*One row per task. The check is the completed task and the arrow is the one
running. The Time column counts the running task up and keeps each
finished task's time.*

The first column shows each task's state:

- `·`: pending.
- `▶`: running now.
- `✔`: completed.
- `✖`: failed.

The highlight follows the running task. Use the arrow keys to move the cursor
and read another task's output in the Task pane.

![The Tasks pane after a six-task loop, with every task completed](images/view-completed-tasks-pane.png)

*A finished loop. Tasks 1 and 2 show no time because an earlier session of the
same loop finished them, and the view leaves the time off for tasks that were
already done. Tasks 3 to 6 ran in this session and keep their times.*

## The Actions pane

![The Actions pane after the first task's four actions passed](images/view-actions-pane.png)

*The Actions pane after task 1. Each of its four `after_task` actions passed,
and the last one is the commit action, which took no time because the session
had nothing new to commit.*

Each action line starts with the task number, then a mark, the command, and its
time. The marks are `✔` for a passed action, `✖` for a failed action, and `⏱`
for an action that timed out. The pane shows action results only. milhouse doesn't
watch git, so there are no commit hashes here; git's own output is in
the log.

## The status line

![The status line during a run](images/view-status-line.png)

*The status line above the Task pane, while task 2 of 4 runs its session.*

The status line tells you where the run is. Left to right:

1. `task n of N`: the task that's running, out of the tasks that were pending at Start.
2. The step: `session` or `action k of M: <command>`, where M is the number of
   actions the running task has: its own plus the `after_task` ones.
3. The step's time.
4. `run <time>`: the time since Start.

The line is empty before the first task starts and after the run ends. Between
tasks it shows only `task n of N · run <time>`. In a narrow window the step gets
cut with `…` so the times still fit.

## The Task pane

![The Task pane during a run](images/view-task-pane.png)

*The Task pane title names the task on show. Claude's own text appears as it
is, and its tool use appears as `→ <tool> <target>` lines.*

The Task pane follows the running task. Its title names the task it shows, such
as `Task: 2 <name>`. It shows the last 5,000 lines of a task, and the run log
keeps every line. An action's command appears as `→ action <command>`, and its output
follows it.

## Stop

Press Ctrl-C, or the stop button, to stop a run. The first press cancels the
running task. Nothing is saved for it, so the next run starts it again.

A second press while the stop is under way doesn't exit right away. The view
waits up to about three seconds for the stop to finish, then exits.

The view exits with the same codes as plain mode. A stop by Ctrl-C exits 130.
A stop by SIGTERM, such as `kill` from another terminal, exits 143, and a stop
by SIGHUP, such as a closed terminal, exits 129. After a SIGTERM or SIGHUP stop
the view closes itself, since nobody is there to dismiss the summary. Ctrl-C and
the Stop button leave it open. Rows for tasks that weren't saved go back to
pending.

## The summary pop-up

![The Run finished pop-up after a completed run](images/view-run-done.png)

*The pop-up after a completed run. Its first line says "Run finished", and the
second gives the outcome and the time.*

When the run ends, a pop-up shows the outcome and the time: `Run done in <time>`
for a completed run, `Run failed in <time>` for a failed run, or `Run stopped
in <time>` for a stop. A failed or stopped run also gives the reason under the
time. The button is already focused, so Enter presses it. After a completed
run the button says Exit and Enter ends milhouse with exit code 0. After a failed or
stopped run it says Close: Enter closes the pop-up and the view stays open so
you can read the panes. Esc closes the pop-up without exiting either way.

The bottom line of the view repeats the outcome and the time after the pop-up
closes, for example `done in 4m 23s`.

![The bottom line of the view after a completed run](images/view-completed-status-line.png)

*The bottom line after the pop-up closes.*

For a failed run, see [When a task fails](When-a-task-fails).

## Related

- [Your first run](Your-first-run) walks through a run from start to finish.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the same
  run without the view.
