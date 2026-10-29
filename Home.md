# alr: run a task list through Claude Code

alr (Agentic Loop Runner) is a task-loop runner. It gives each task in a
`tasks.yaml` file to a fresh Claude Code session and runs the actions you set:
shell commands that must exit 0 before a task counts as done (`after_task`), or
once at the end of the run (`after_run`). A commit is one such action.

![A run in progress in the full-screen view](images/view-full-running.png)

*The full-screen view during a run: the Tasks pane marks the running task, and
the Task pane follows the running task's output. This capture predates v0.1.1.
Its strip shows a Commit setting, and its lower pane is the Gates & commits
pane. Neither exists now: the pane is called Actions.*

This wiki documents alr v0.1.1.

## Where to start

1. [Install](Install): build the wheel from the repository and install it.
2. [Your first run](Your-first-run): run a two-task example from start to
   finish.
3. [Write a task file](Write-a-task-file): the `tasks.yaml` format and its
   rules.
4. [Reading the screen](Reading-the-screen): each part of the full-screen view.
5. [Permissions and the sandbox](Permissions-and-the-sandbox): choose how
   sessions run.
6. [Plain mode and the run log](Plain-mode-and-the-run-log): output without the
   view, the log folder, and exit codes.
7. [Actions](Actions): run a command after each task or after the run, such as
   a build, a check, or a commit.
8. [When a task fails](When-a-task-fails): read a failure, fix it, and run
   again.
9. [Command-line reference](Command-line-reference): every flag, the exit codes,
   and the `--version` output.

Contributors start at [Contributing](Contributing). The project's own loop
process is in [How the loops work](How-the-loops-work).
