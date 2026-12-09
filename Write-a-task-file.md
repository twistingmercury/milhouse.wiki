# Write a task file

A task file is a YAML file named `tasks.yaml`. It holds one shared prompt,
optional lists of actions, and an ordered list of tasks. milhouse reads it when a run
starts and saves it after each task.

Give each task list its own run folder, `.milhouse/<name>/tasks.yaml` at the
project root, where `<name>` is a short name for the work. The run folder also
holds the logs, so one folder per list keeps them apart. You point milhouse at
it with `milhouse -d .milhouse/<name>`. Git should ignore `.milhouse/`, so add
it to your `.gitignore` if it isn't there.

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

- `prompt` (required): the text every session gets before its task. It's a good
  home for the project's build and test commands, its commit rules, and the
  result line rule.
- `after_task` (optional): a list of actions that run after each task. Each
  action has:
  - `action` (required): a shell command, run with `sh -c`.
  - `timeout` (optional): a duration such as `90s` or `10m`. It must be greater
    than zero. milhouse won't take a bare number such as `30`, since it has no
    unit.
- `after_run` (optional): a list of actions, in the same form, that run once at
  the end of a run that has no failed task.
- `max_task_review_rounds` (optional): a whole number of at least 1. It caps the
  review and fix rounds for tasks that opt in. See [Task review](Task-review).

An `after_task` action runs once a task's session reports completed, and the
task counts as done only if every action passes. If an `after_run` action
fails, milhouse exits 4 and the tasks stay completed. Actions run in the folder you
started `milhouse` from, and sessions never see them. [Actions](Actions) covers the
two lists, their environment variables, and timeouts.

## The tasks

Each task has these keys:

- `id` (required): a positive integer, at most 32767. Unique in the file.
- `name` (required): not blank. Unique, ignoring case and surrounding spaces.
- `prompt` (required): not blank. The text of the task.
- `state` (optional): `pending`, `completed`, or `failed`. Empty means
  `pending`.
- `actions` (optional): a list of actions, in the same form as `after_task`,
  that run after this task's session and before the shared `after_task`
  actions. Leaving it out and writing `actions: []` both mean none. See
  [Actions](Actions#a-tasks-own-actions).
- `task_review` (optional): `true` or `false`, and `false` when left out. A task
  that sets it to `true` gets a fresh review session after it finishes. See
  [Task review](Task-review).

milhouse adds an `error` key to a task when it fails, so don't write one yourself.
Any other key inside a task is refused, and the message names the task:

```text
tasks[0] (id 1): action: unknown key; a task has only id, name, prompt, state, error, actions, and task_review
```

That `action:` for `actions:` slip is exactly why milhouse refuses instead of
dropping the key: dropped, the task would run with none of its checks, and the
next save would erase the evidence.

Tasks run in file order. The `id` doesn't set the order.

## What a session receives

Each session gets the shared prompt, a blank line, the task's `id` and `name`,
another blank line, and then the task's prompt. That's all it sees. Here's what
that looks like in the output of a real plain run (the prompts are shortened):

```text
You are working in the project folder. Do only the one task you are given.

End your output with one JSON line on its own:
{"state": "completed", "error": ""}

1: Create hello.txt

Create a file named hello.txt in the project folder.
```

Because every session starts fresh, a task's prompt has to say everything that
task needs. It can lean on earlier tasks' work, which is already in the folder,
but not on later tasks.

## The result line

The last non-blank line of a session's output must be a JSON object with a
`state` of `completed` or `failed`, and an `error` string:

```json
{"state": "completed", "error": ""}
```

If a session exits cleanly without a valid result line, milhouse asks it once for
only that line. If it still has none, the task fails with
`session exited 0 but wrote no result line, even after one follow-up`. A
session that exits with an error fails the task too, with no follow-up. If the
state is `failed`, milhouse records the `error` text in the task.

## Rules that reject the whole file

milhouse won't run a file with any of these problems, and it tells you which one:

- A top-level key other than `shared` and `tasks`, including a top-level
  `after_task`.
- An unknown key inside `shared`, inside a task, or inside an action.
- An `after_task` or `after_run` key inside a task. The message tells you a
  task's own actions go under `actions`, and the shared list goes under
  `shared`.
- The old names `shared.gates` and `cmd`, which are gone. The message tells you
  the new ones.
  See [Actions](Actions#coming-from-commit-modes-and-gates).
- A duplicate `id`, or a duplicate `name`.
- An empty `tasks` list.
- A task `name` that spans more than one line, or that contains a control
  character. A tab is allowed. The name is passed to actions as
  `MILHOUSE_TASK_NAME`, often used as a commit subject, and a control character
  would break the git call or garble the log.
- A `timeout` that is not a duration string.

Check a file without running it:

```sh
milhouse -d <folder> --dry-run
```

The dry run checks the same rules. It prints the tasks, then one line per
action with the timeout it would use: `task <id> actions:` lines for the tasks'
own actions first, then the `after_task:` and `after_run:` lines, then
`<folder>/tasks.yaml is valid`. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

Want a second opinion before you run it? `milhouse -d <folder> --validate` does the
dry run and then has a fresh Claude read the file with `milhouse-task-review`. It uses
tokens and can take a few minutes. See
[Plain mode and the run log](Plain-mode-and-the-run-log#validate).

## Scope each task

I'd suggest keeping each task small enough to finish and check in one session.
That usually means:

- One focused change, with a short diff.
- A check that the session can run and that shows the change works.
- Steps that leave the project's own tests and linters passing.

If you want the session to run a project check, put it in the task prompt. If
you want milhouse to run it after the session and stop the run when it fails, put it
in `after_task`, or in the task's own `actions` when only that task needs it. A
session can't always run a check, for example one that needs Docker or a host
outside its sandbox, so hand those to an action. For a task whose tests pass
both before and after (a refactor, say), see
[Actions can be programs](Actions#actions-can-be-programs).

## Prompts and the sandbox

A sandboxed session runs inside the sandbox you picked. See
[Permissions and the sandbox](Permissions-and-the-sandbox). Three things matter
when you write a prompt:

- Writes outside the project are blocked. A tool that caches under your home
  folder, such as uv with `~/.cache/uv`, fails unless the sandbox file adds that
  folder to `sandbox.filesystem.allowWrite`. Or have the task use a cache inside
  the project.
- A sandbox file can let named commands out of the sandbox with
  `sandbox.excludedCommands` and matching `permissions.allow` rules. The
  shipped `large.json` does this for `docker *`, `./build/build.sh`, and
  `./build/build.sh *`. Tight lets nothing out, so Docker is out of reach.
- A Bash call only leaves the sandbox when the exclusions cover every command
  in it. Tell the session to run such a command as its own call, exactly as
  listed, with no redirect, pipe, `;`, `&&`, or `echo`. Otherwise the call stays
  inside the sandbox and fails.

For example, with Large, write "Run `./build/build.sh` on its own." and not
"Run `./build/build.sh && echo done`." Read the sandbox file the run will use
and copy its command strings into the prompt.

## Commit and the task file

milhouse has no commit mode, and it doesn't check whether git can see `tasks.yaml`.
A commit is just an action, and it takes whatever is in the work tree. Since
milhouse rewrites the task file after every task, your commit action needs to keep
`tasks.yaml` and the logs out of the commit. The commit actions I use do that
with `git reset`; see [Actions](Actions#committing-after-each-task).

## Generate a task file with Claude Code

milhouse comes with two skills for Claude Code:

- `milhouse-task-file` has Claude write `tasks.yaml` from a plan or a build document.
  It saves the file as `.milhouse/<name>/tasks.yaml` unless you name another
  place, and it tells you to add `.milhouse/` to `.gitignore` when git isn't
  ignoring it. It never edits `.gitignore` itself.
  Every task prompt it writes ends with a `Finish:` block that tells the session
  to end with the result line.
- `milhouse-task-review` has a fresh Claude read a finished task file and point out
  problems before you run it, such as a task that needs something a later task
  builds. It only reports. `milhouse-task-file` runs it through `milhouse --validate` as
  its last step and changes nothing because of what it says.

You don't install them. Every time you start a run, milhouse makes sure both are in
`~/.claude/skills` (or in `$CLAUDE_CONFIG_DIR/skills` if you've set that
variable), and it tells you when it adds or updates one:

```text
Added /home/you/.claude/skills/milhouse-task-review
Updated /home/you/.claude/skills/milhouse-task-file
```

If both are already current, it says nothing. `milhouse --dry-run` tells you what it
would do (`skill: <path> (added on a real run)`) and writes nothing.

Those two folders belong to milhouse. It replaces one whenever it differs from the
copy that came with your milhouse, so don't edit them in place. That goes for a
symlink or a file with one of those names too: milhouse warns and replaces it. To
tailor a skill, copy it under another name. milhouse never touches any other folder
in `~/.claude/skills`. If milhouse can't write the folder, it prints a warning and
the run goes on.

Before v0.2.0 the skill was named `gralph-docs-writer`, and before v0.6.0 the
two skills were `alr-task-file` and `alr-task-review`. milhouse doesn't touch an
old folder by any of those names, so remove them yourself. `milhouse --install-skill` is gone as
of v0.5.1, since milhouse does this on its own now.

The skill's rules don't match this page everywhere, so check the file it writes
against this page and do a dry run before you use it:

- The skill asks whether milhouse should commit after each task. If so, it ends
  `after_task` with the commit action from [Actions](Actions). A
  `--sandbox-settings` file inside the repository needs its own `.gitignore` line or
  `git reset` path.
