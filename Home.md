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

## What milhouse is for

milhouse's core goal is to make ralph loops more deterministic. A ralph loop
hands work to an AI agent over and over, and left alone it's fuzzy: the agent
says it's done and nobody checks, and running it again does something
different. The agent's own output will always vary. So milhouse doesn't try to
control that. It makes everything around the agent predictable:

- **Same inputs for every task.** Each task gets a fresh session that sees the
  shared prompt and that one task, with no memory of the others. Tasks run one
  at a time, in file order.
- **Done means checked.** The agent reports an outcome on one result line, but
  that's not enough. A task only counts as completed when every
  [action](Actions) passes, and milhouse runs those shell commands itself:
  your tests, your build, your commit. The agent's say-so isn't the check.
- **milhouse owns the state.** It saves the task file after every task, stops
  on the first failure, and won't start a run while a task is marked failed. A
  completed task is never run again, so rerunning after a failure picks up
  where things stopped.
- **Predictable outcomes.** The same command gives the same kind of result: set
  exit codes, a [run log](Plain-mode-and-the-run-log) for every real run, and
  `--dry-run` and `--validate` to check a task file before it spends any tokens.
- **A second opinion you can count on.** [Task review](Task-review) sends an
  opted-in task to a fresh reviewer that assumes the work is wrong. The prompts,
  the findings file format, and the round cap are all fixed, and anything still
  open at the end becomes a GitHub issue instead of getting lost.

None of this makes the agent itself deterministic. It makes the loop around it
something you can trust, repeat, and read afterward.

## Where to start

1. [Install](Install): install milhouse from PyPI.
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
8. [Task review](Task-review): have a fresh session check a task's work, fix
   what it finds, and file what's left as GitHub issues.
9. [When a task fails](When-a-task-fails): read a failure, fix it, and run
   again.
10. [Command-line reference](Command-line-reference): every flag, the exit codes,
    and the `--version` output.

If you want to contribute, start at [Contributing](Contributing). How the
project's own loops work is in [How the loops work](How-the-loops-work).
