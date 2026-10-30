# Write a task file

A task file is a YAML file named `tasks.yaml` that holds one shared prompt, an
optional lists of actions, and an ordered list of tasks. alr reads it when a run
starts and saves it after each task.

## Shape

```yaml
shared:
  prompt: |
    You are working in the project folder. Do only the one task you are given.

    End your output with one JSON line on its own:
    {"state": "completed", "error": ""}
  after_task:
    - action: test -s hello.txt
      timeout: 1m
tasks:
  - id: 1
    name: Create hello.txt
    prompt: |
      Create a file named hello.txt in the project folder.
```

The file has exactly two top-level keys, `shared` and `tasks`.

## The shared block

- `prompt` (required): text that every session receives before its task. Put
  the project's build and test commands, its commit rules, and the result line
  rule here.
- `after_task` (optional): a list of actions that run after each task. Each
  action has:
  - `action` (required): a shell command, run with `sh -c`.
  - `timeout` (optional): a duration such as `90s` or `10m`. It must be greater
    than zero. A bare number such as `30` is rejected because it has no unit.
- `after_run` (optional): a list of actions, in the same form, that run once at
  the end of a run that has no failed task.

An `after_task` action runs after a task's session reports completed. The task
counts as done only if every action exits 0. A failed `after_run` action exits
4 and leaves the tasks completed. Actions run in the folder you started `alr`
from. Sessions do not see actions. The two lists, their environment variables,
and timeouts are on [Actions](Actions).

## The tasks

Each task has these keys:

- `id` (required): a positive integer, at most 32767. Unique in the file.
- `name` (required): not blank. Unique, ignoring case and surrounding spaces.
- `prompt` (required): not blank. The text of the task.
- `state` (optional): `pending`, `completed`, or `failed`. Empty means
  `pending`.

alr writes `error` into a task when it fails. Do not write that key yourself.
Other keys inside a task are ignored and are dropped the first time alr saves
the file.

Tasks run in file order. The `id` does not set the order.

## What a session receives

Each session gets the shared prompt, a blank line, then the task's `id` and
`name`, a blank line, and the task's prompt. The session sees nothing else. The
output from a real plain run shows this layout (the prompts are shortened):

```text
You are working in the project folder. Do only the one task you are given.

End your output with one JSON line on its own:
{"state": "completed", "error": ""}

1: Create hello.txt

Create a file named hello.txt in the project folder.
```

Because each session starts fresh, a task prompt must say everything that task
needs. It may refer to earlier tasks' work, which is already in the folder, but
not to later tasks.

## The result line

The last non-blank line of a session's output must be a JSON object with a
`state` of `completed` or `failed`, and an `error` string:

```json
{"state": "completed", "error": ""}
```

A missing or invalid result line fails the task with
`no valid result line in session output`. A session that exits non-zero fails
too. A `failed` state makes alr record the `error` text in the task.

## Rules that reject the whole file

alr refuses to run a file with any of these problems, and names the problem:

- A top-level key other than `shared` and `tasks`, including a top-level
  `after_task`.
- An unknown key inside `shared` or inside an action.
- An `after_task` or `after_run` key inside a task.
- The removed names `shared.gates` and `cmd`. The message names the new ones.
  See [Actions](Actions#migrating-from-commit-modes-and-gates).
- A duplicate `id`, or a duplicate `name`.
- An empty `tasks` list.
- A task `name` that spans more than one line, or that contains a control
  character. A tab is allowed. The name reaches actions as `ALR_TASK_NAME`, often
  as a commit subject, and a control character breaks the git call or garbles
  the log.
- A `timeout` that is not a duration string.

Check a file without running it:

```sh
alr -d <folder> --dry-run
```

The dry run applies the same rules. It prints the tasks, one `after_task:` or
`after_run:` line per action with the timeout it would use, and
`<folder>/tasks.yaml is valid`. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## Scope each task

Keep each task small enough to finish and check in one session:

- One focused change, with a short diff.
- A check that the session can run and that shows the change works.
- Steps that leave the project's own tests and linters passing.

Put project checks in the task prompt when the session should run them. Put a
check in `after_task` when alr should run it after the session and stop the run
if it fails. A session cannot always run a check, for example one that needs
Docker or a host outside its sandbox, so give those checks to an action.

## Commit and the task file

alr has no commit mode, and it does not check whether git can see `tasks.yaml`.
A commit is an action, and a commit action takes whatever is in the work tree.
alr rewrites the task file after every task, so the commit action must keep
`tasks.yaml` and the logs out of the commit. The recommended action does this
with `git reset`; see [Actions](Actions#the-recommended-commit-action).

## Generate a task file with Claude Code

alr bundles a skill, `alr-task-file`, that writes `tasks.yaml` with Claude
Code from a plan or a build document. Install it into `~/.claude/skills`:

```sh
alr --install-skill
```

Before v0.2.0 the skill was named `gralph-docs-writer`. The command leaves an
old folder by that name alone, so remove it yourself.

The command replaces an earlier copy of the skill and exits. If the skill's
folder is a symlink or a file, the command stops and asks you to remove it.

The skill's rules differ from this page in places. Check the file it writes
against this page, and run the dry run before you use it:

- The skill validates with `gralph -t <tasks.yaml> --dry-run`. alr has no `-t`
  flag. Use `alr -d <folder> --dry-run`.
- The skill asks whether alr should commit after each task. If so, it ends
  `after_task` with the commit action on [Actions](Actions). A sandbox settings
  file inside the repository needs its own `.gitignore` line or `git reset`
  path.
