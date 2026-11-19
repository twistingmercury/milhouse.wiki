# milhouse: run a task list through Claude Code

milhouse (Agentic Loop Runner) is a task-loop runner. You list your tasks in a
`tasks.yaml` file, and milhouse hands each one to a fresh Claude Code session. You
can also have it run shell commands for you, either after each task
(`after_task`) or once at the end of the run (`after_run`). A task only counts
as done when its own and `after_task` commands pass. A commit is just one more of those
commands.

![A run in progress in the full-screen view](images/view-full-running.png)

*The full-screen view during a run: the Tasks pane marks the running task, the
Task pane follows its output, and the Actions pane fills in as each task's
actions finish.*

This wiki documents milhouse v0.5.3.

## Where to start

1. [Install](Install): build the wheel from the repository and install it.
2. [Your first run](Your-first-run): run a two-task example from start to
   finish.
3. [Write a task file](Write-a-task-file): the `tasks.yaml` format and its
   rules.
4. [Reading the screen](Reading-the-screen): each part of the full-screen view.
5. [Permissions and the sandbox](Permissions-and-the-sandbox): choose how
   sessions run, with a sandbox file or none.
6. [Plain mode and the run log](Plain-mode-and-the-run-log): output without the
   view, the log folder, and exit codes.
7. [Actions](Actions): run a command after each task or after the run, such as
   a build, a check, or a commit.
8. [When a task fails](When-a-task-fails): read a failure, fix it, and run
   again.
9. [Command-line reference](Command-line-reference): every flag, the exit codes,
   and the `--version` output.

If you want to contribute, start at [Contributing](Contributing). How the
project's own loops work is in [How the loops work](How-the-loops-work).
