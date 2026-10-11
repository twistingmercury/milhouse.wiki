# Commit modes

By default alr never touches git. The `--commit` flag tells it to commit the
work of completed tasks into the git repository around the current directory.
The flag takes one of three values:

- `none`: alr does not run git. This is the default.
- `task`: alr makes one commit after each completed task, once its gates pass.
- `run`: alr makes one commit after the last task, for the whole run.

A bare `--commit`, a value other than these three, and the old
`--commit-after-all` are usage errors. They exit 2.

The full rules are in the design documents:
[ADR-024](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/02_architectural_decisions.md#adr-024-one---commit-flag-with-three-modes-none-task-and-run).

## Choose a mode

- Use `none` when you want to review every change in the work tree before
  you commit it yourself.
- Use `task` when each task should be a separate commit that you can review or
  revert on its own.
- Use `run` when the whole run is one unit of work. Nothing is committed until
  the last task completes, so a failed or stopped run leaves all of its work
  uncommitted.

## Requirements of a committing run

A `task` or `run` run checks the repository before it starts. The checks run in
this order:

1. Find the git work tree around the current directory. If there is none, plain
   mode prints a notice and runs without commits. The view shows a note.
2. Check that git ignores the task file, or that the task file is outside the
   repository. alr rewrites the task file after every task, so it must never be
   committed.
3. Take the repository's commit lock. Another committing run in the same
   repository makes this one stop. See [Commit safety](#commit-safety).
4. Check that git ignores the run's `logs/` folder, or that the folder is
   outside the repository.
5. Check that the work tree is clean. Untracked files count as changes.

A run stops at the first check that fails. It prints
`error: refused: <reason>: <message>` and exits 3. The reasons are listed in
[Command-line reference](Command-line-reference#refusal-reasons).

### Ignore the task file and the logs

For a run folder inside the repository, add these lines to `.gitignore`. Use the
path from the repository root to the run folder for `<folder>`:

```gitignore
<folder>/tasks.yaml
<folder>/logs/
```

Ignoring the whole folder works too:

```gitignore
<folder>/
```

A tracked task file is not ignored, even when a `.gitignore` pattern matches
it. If the task file was committed earlier, add the ignore lines first, then
stop tracking the file and commit that change:

```sh
git rm --cached <folder>/tasks.yaml
git commit -m "Stop tracking the task file"
```

### Refusals

These are the messages from a real run that a check refused. Each one exits 3.

```text
error: refused: task-file-visible: --commit needs the task file ignored by git or outside the repository: run/tasks.yaml
```

```text
error: refused: log-folder-visible: --commit needs the log directory ignored by git or outside the repository: run/logs
```

```text
error: refused: dirty-tree: --commit needs a clean work tree; commit, stash, or remove:
?? notes.txt
```

The clean-tree message lists each changed file. The paths are relative to the
repository root.

```text
error: refused: locked: another alr run is committing in this repository
```

The `locked` refusal is covered in [Commit safety](#commit-safety).

### The repository is the one around the current directory

`--commit` looks for the repository around the directory you start `alr` from,
not the one around the run folder given by `-d`. The Claude sessions and the
gates also run in the current directory. Start `alr` from inside the repository
that the sessions should edit:

```sh
cd <repository>
alr -d <folder> --yolo --plain --commit task
```

### Do not clean ignored files

Do not run `git clean -fdx` in the repository. The `-x` option also deletes
ignored files, which include the task file and the logs. To remove untracked
files, use `git clean -fd`, which leaves ignored files alone.

## Commit safety

A committing run has three guards beyond the checks above. They keep a second
committing run out of the repository, and they keep git from committing the
work of a run after alr has gone. They do not cover every case; see
[Limits](#limits).

### One committing run per repository

A committing run takes an exclusive lock on `alr.lock` in the repository's git
directory, usually `.git/alr.lock`, and holds it until the run ends. A linked
worktree has its own git directory, so it has its own lock. A second committing
run is refused with `locked` and exits 3, in plain mode or in the view. The lock
is taken after the task file check and before the log folder and clean tree
checks, because a run that holds the lock leaves the tree dirty.

The kernel holds the lock, not the file. It is released when alr dies, even by
SIGKILL, so a killed run never leaves a stuck lock. The `alr.lock` file a run
leaves behind is not a lock, and you can delete it.

`--commit none` runs take no lock. A dry run with `--commit task` or
`--commit run` only looks at the lock. See [Limits](#limits).

### The ignore rules are checked again before each `git add`

A task's own commands can edit `.gitignore`, and `git add -A` takes no
exclusions. Right before every `git add`, alr checks again that git still
ignores the task file and the `logs/` folder. If git can see either one, nothing
is staged, the task is `failed` with `commit failed: task file visible: <path>`
or `commit failed: log folder visible: <logs dir>`, and the run exits 4. The
check covers every run folder under `logs/`, including older runs'. In `run`
mode it runs once, before the one commit. If git cannot answer the check, the
task fails with git's message.

### git runs in its own session

The `git add` and `git commit` that alr starts have no controlling terminal. A
program that prompts on `/dev/tty`, such as a signing program, fails instead of
waiting for a person. A program that opens a terminal by path (`GPG_TTY`), or a
GUI pinentry through gpg-agent, is not stopped by this and can still wait. A
Stop still ends it.

On Linux, the kernel also sends SIGTERM to those git processes if alr dies, even
by SIGKILL. git then removes its index lock, and no `git add` or `git commit`
that alr started lands after alr is gone. On other platforms there is no such
stop: a SIGKILL of alr during a commit can still let that commit land.

### Limits

The guards above do not cover these cases:

- The kernel signal reaches only the `git add` and `git commit` that alr starts.
  The hooks git runs, the gates, and the Claude sessions do not get it. After a
  SIGKILL of alr they can keep running, and one still running can write into a
  later run's commits once the lock is free. Prefer Ctrl-C or SIGTERM, which lets
  alr stop them. After a SIGKILL, check that nothing is still running before you
  rerun.
- A SIGKILL while a post-commit hook runs can leave a commit that `tasks.yaml`
  does not record. The task still says `pending`, so the next run redoes it. A
  commit that landed before the hook finished is not recorded.
- The lock stops only another committing run. A `--commit none` run in the same
  work tree is not stopped, and what it writes can be committed by the other run.
- The check before each commit covers the task file and the `logs/` folder only.
  Another ignored file that a task un-ignores, such as `.env` or build output, is
  staged by `git add -A` and committed. A pre-commit hook that edits `.gitignore`
  and runs `git add` after the check is not caught either.
- A dry run with a commit mode takes a brief shared lock. A real run that starts
  at that instant can be refused `locked`, so rerun it.
- git 2.13 or newer is required. alr runs `git rev-parse --absolute-git-dir`,
  and an older git refuses every committing run with `git-error`.

## What the commits look like

In `task` mode, each commit is named after its task and has no body. This
history comes from a run of two tasks, shown with `git log --oneline`:

```text
0ede7db Add the second file
2c0a21f Add the first file
b5a8550 Start the project
```

In `run` mode, one commit holds the whole run. Its subject is
`alr: <n> tasks completed`, or `alr: 1 task completed` for one task. Its body
lists each task that ran, as `<id>: <name>`. This is `git log -1 --format='%s%n%b'`
for a run of two tasks:

```text
alr: 2 tasks completed
1: Add the first file
2: Add the second file
```

The body lists only the tasks that ran in that run. A task that was already
completed when the run started is skipped and not listed.

In plain mode, each commit prints a `commit:` line before git runs. In `run`
mode that line names the last task, not the run's subject. The run log records
each commit as a `committed` event. See
[Plain mode and the run log](Plain-mode-and-the-run-log#runjsonl).

## Dry run

A dry run applies the same repository checks. With a committing mode, it prints
the repository root:

```text
commit: <repository-root>
<folder>/tasks.yaml is valid
```

A dry run is refused the same way as a real run: a dirty work tree, a task file
or log folder that git can see, or a lock that another run holds stops it with
`error: refused:` and exit 3.

## The full-screen view

The view's Commit dropdown offers three choices:

| Dropdown    | Same as          |
| ----------- | ---------------- |
| `none`      | `--commit none`  |
| `per task`  | `--commit task`  |
| `after all` | `--commit run`   |

- The dropdown starts from the `--commit` flag. Without the flag it reads `none`.
- It locks when you press Start, and it stays locked until you quit.
- If you choose `per task` or `after all` outside a git work tree, a note reads
  `no git repository: nothing will be committed`. The run then makes no commits.
  The note goes away when you choose `none`.

## After a failed or stopped run

A committing run leaves its work in the work tree when it does not finish. The
steps below depend on the mode.

alr never runs a `completed` task again. A failed task has the state `failed`
and needs `--reset-failed` before the next run. A stopped task stays `pending`
and needs no reset.

### Continue after a failure or stop in `task` mode

In `task` mode, each finished task is already committed. The leftovers are only
the files of the failed or interrupted task.

1. Read the `error:` line, then list the leftovers:

   ```sh
   git status --short
   ```

   The output lists only the failed or interrupted task's files. Check that
   nothing else is listed.

2. Discard those files:

   ```sh
   git reset
   git restore .
   git clean -fd
   ```

   `git reset` unstages anything staged. `git restore .` discards changes to
   tracked files. `git clean -fd` deletes untracked files that git does not
   ignore, so the ignored task file and `logs/` stay.

   If the error is `commit failed: task file visible` or `commit failed: log
   folder visible`, the task changed an ignore rule. Then `git status` lists the
   task file or the logs as new files. Restore the ignore rule first (for
   example `git restore .gitignore`), then run `git status --short` again. A
   `git clean -fd` before that deletes the task file or the run's logs.

3. Run again. Add `--reset-failed` after a failure. Add nothing after a stop:

   ```sh
   alr -d <folder> --yolo --plain --commit task --reset-failed
   ```

If you skip step 2, the run refuses to start:

```text
error: refused: dirty-tree: --commit needs a clean work tree; commit, stash, or remove:
?? partial-2.txt
```

### Continue after a failure or stop in `run` mode

In `run` mode nothing is committed, and no task is marked `completed`, until the
run's one commit lands. A failed or stopped run therefore leaves no completed
task. The failed task is `failed`, and every other task that ran is `pending`.
The leftovers are all of this run's work, and the tree was clean when the run
started, so discard all of it:

1. List the leftovers:

   ```sh
   git status --short
   ```

   If the output lists the task file or the logs folder, the ignore-rule caution
   in the `task` steps above applies: restore the rule before you clean.

2. Discard them:

   ```sh
   git reset
   git restore .
   git clean -fd
   ```

3. Run again. Add `--reset-failed` after a failure. Add nothing after a stop:

   ```sh
   alr -d <folder> --yolo --plain --commit run --reset-failed
   ```

Tasks completed by an earlier run stay completed. Their work is in that run's
commit, so this run starts with the first task that is still `pending`. A long
run that fails late is repeated from its first task.

## Related

- [Command-line reference](Command-line-reference) lists every flag.
- [When a task fails](When-a-task-fails) shows how to read a failure.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the commit
  events in the run log.
