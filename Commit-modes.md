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
3. Check that git ignores the run's `logs/` folder, or that the folder is
   outside the repository.
4. Check that the work tree is clean. Untracked files count as changes.

A run stops at the first check that fails and exits 1.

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

These are the messages from a real run that a check refused. Each one exits 1.

```text
error: --commit needs the task file ignored by git or outside the repository: run/tasks.yaml
```

```text
error: --commit needs the log directory ignored by git or outside the repository: run/logs
```

```text
error: --commit needs a clean work tree; commit, stash, or remove:
?? notes.txt
```

The clean-tree message lists each changed file. The paths are relative to the
repository root.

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

A dirty work tree stops a dry run too, with the same error and exit 1.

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

3. Run again. Add `--reset-failed` after a failure. Add nothing after a stop:

   ```sh
   alr -d <folder> --yolo --plain --commit task --reset-failed
   ```

If you skip step 2, the run refuses to start:

```text
error: --commit needs a clean work tree; commit, stash, or remove:
?? partial-2.txt
```

### Continue after a failure or stop in `run` mode

In `run` mode nothing is committed until the last task completes. The leftovers
hold the work of every task that completed in this run, not only the failed or
interrupted one. Do not stash, restore, or clean them:

- `git clean -fd` deletes the completed tasks' files for good.
- `git stash` moves them out of the work tree. The next run commit does not
  contain them, and you have to restore them by hand.

Commit the completed work yourself first:

1. List the leftovers:

   ```sh
   git status --short
   ```

2. Delete only the failed or interrupted task's files, by name. Keep the
   completed tasks' files:

   ```sh
   rm partial-2.txt
   ```

3. Commit everything that is left, by hand, with a message of your choice:

   ```sh
   git add -A
   git commit -m "<message>"
   ```

   This commit takes every file in the work tree, so step 2 must remove each
   partial file you do not want.

4. Run again. Add `--reset-failed` after a failure. Add nothing after a stop:

   ```sh
   alr -d <folder> --yolo --plain --commit run --reset-failed
   ```

The hand commit holds the earlier work. The run commit holds only the tasks
that ran in this run. For a failed task 2 and a completed task 1, the history
looks like this:

```text
55e7573 alr: 1 task completed
1acd728 Add the first file by hand
9de2b0e Start the project
```

## Related

- [Command-line reference](Command-line-reference) lists every flag.
- [When a task fails](When-a-task-fails) shows how to read a failure.
- [Plain mode and the run log](Plain-mode-and-the-run-log) describes the commit
  events in the run log.
