# Actions

Actions are the shell commands milhouse runs for you around each task: run the
tests, commit, push, whatever you like. They live in two lists under `shared`
in the task file, and a task can carry a list of its own. Committing is just
one more action. milhouse doesn't know or care about git, so if you want a commit
after every task, you ask for it here.

The thinking behind this is in
[ADR-026](https://github.com/twistingmercury/milhouse/blob/develop/docs/design/02_architectural_decisions.md#adr-026-commits-are-actions-the-task-file-has-after_task-and-after_run)
and, for a task's own list,
[ADR-029](https://github.com/twistingmercury/milhouse/blob/develop/docs/design/02_architectural_decisions.md#adr-029-a-task-may-carry-its-own-actions-run-before-sharedafter_task).

## The two lists

Each entry has an `action` and, if you want one, a `timeout` such as `90s` or
`10m`. That's all an entry can hold.

```yaml
shared:
  prompt: |
    ...
  after_task:
    - action: uv run pytest
      timeout: 10m
    - action: git add -A -- :/
    - action: git reset -q -- "$MILHOUSE_TASK_FILE" "$MILHOUSE_LOG_DIR"
    - action: git diff --cached --quiet || git commit -s -m "$MILHOUSE_TASK_NAME"
  after_run:
    - action: git push --dry-run
```

| List         | When it runs                                  | If an action fails                                  |
| ------------ | --------------------------------------------- | --------------------------------------------------- |
| `after_task` | After each task, once Claude says it finished | The task is marked failed and the run stops; exit 1 |
| `after_run`  | Once at the end, if no task failed            | The run stops, but the tasks stay done; exit 4      |

A few things worth knowing:

- A task counts as done only when Claude says it finished and every action
  passes, its own and `after_task` alike. If one fails or runs out of time, the
  task is marked failed and the reason is that command. The actions after it
  don't run.
- `after_run` runs at the end of every run that has no failed task, even one
  where every task was already done. So if an `after_run` action fails, just
  run the folder again: milhouse skips the finished tasks and retries `after_run`.
- Leave `after_task` out and the full-screen view asks you what it should be.
  Write `after_task: []` and it knows you want none. For `after_run`, leaving
  it out and writing `[]` mean the same thing: none.
- Both lists go under `shared`. A task that wants checks of its own gets an
  `actions` list instead; that's the next section.

## A task's own actions

Not every task wants the same checks. A docs task has no business waiting for
the unit tests, and a shell-script task wants ShellCheck, not a Markdown lint.
So a task can carry its own `actions` list. The entries look exactly like the
shared ones: an `action` and, if you want one, a `timeout`.

```yaml
shared:
  prompt: |
    ...
  after_task:
    - action: git add -A -- :/
    - action: git reset -q -- "$MILHOUSE_TASK_FILE" "$MILHOUSE_LOG_DIR"
    - action: git diff --cached --quiet || git commit -s -m "$MILHOUSE_TASK_NAME"
  after_run:
    - action: git push --dry-run
tasks:
  - id: 1
    name: Update the source
    prompt: |
      ...
    actions:
      - action: uv run ruff format --check
      - action: uv run pytest -n auto tests/unit
        timeout: 15m
  - id: 2
    name: Update the README
    prompt: |
      ...
    actions:
      - action: markdownlint README.md
  - id: 3
    name: Update build.sh
    prompt: |
      ...
    actions:
      - action: shellcheck build/build.sh
      - action: bats tests/build
```

Once Claude says a task finished, milhouse runs the task's own actions in order,
then `after_task` in order, as one list. The order is fixed: the task's checks
go first because they're the ones that can say the task's work is wrong, and
the shared list goes last so the commit is the last thing that happens. There's
no way to run something after the shared list. The first action that fails or
runs out of time, from either list, marks the task failed and nothing after it
runs. So a failed check in a task's own list means no commit for that task.

Keep the commit in `shared.after_task`, never in a task's own list. That way
every task is committed the same way, and a task can't forget to.

A few more things worth knowing:

- Leaving `actions` out and writing `actions: []` both mean none. There's no
  "ask me" state for a task's list, and the view doesn't edit it; it lives in
  the file.
- A task's own actions run through `sh -c` in the folder you started `milhouse` from,
  with the same variables and the same timeout rules as `after_task`. In the
  run log they're `action_finished` events under the task, same as always.
- A task that's already `completed` is skipped whole, its own actions included.
- The same command in both lists runs twice. milhouse doesn't compare them.
- A bad entry is refused with the task named, as in
  `tasks[0] (id 1): actions[1]: timeout: ...`, so you know which task to fix.
- A task may have only `id`, `name`, `prompt`, `state`, `error`, and `actions`.
  Anything else is refused:

  ```text
  tasks[0] (id 1): action: unknown key; a task has only id, name, prompt, state, error, and actions
  ```

  milhouse used to drop unknown task keys quietly, but with a per-task list that's
  a trap: `action:` typed for `actions:` would run the task with none of its
  checks and then erase the evidence on the next save. `after_task` or
  `after_run` on a task gets its own message, which points you at `actions`
  and `shared`.

`milhouse --dry-run` lists a task's own actions too, as `task <id> actions:` lines
before the `after_task:` ones. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## Actions can be programs

An action is simply a cli command. It can be a program you wrote, a python
script, bash script, or any other scripting language your system supports. milhouse
runs it and asks one question: did it exit 0? Anything that can answer yes or no
can sit in a task's `actions`. Claude does the work, and the action proves it. The
proof can be as clever as you like: parse the code Claude just wrote, compare
it with the old version, call an API, open the file the build produced. milhouse
doesn't limit what a check can do. Your imagination does.

Here's the case that made this click for me. I had Claude clean up this repo's
own code, 18 tasks of pure refactoring: flatten a nested function, split
another, reorder a file. Refactors don't change behaviour, so every test passed
before the session started and after it ended, whether or not Claude had done
anything. The tests couldn't tell me if a task was finished.

So I wrote one Python script and kept it in the run folder, next to
`tasks.yaml`. It uses `ast` to read the code and has a few subcommands:

| Subcommand    | Fails unless                                  |
| ------------- | --------------------------------------------- |
| `depth`       | a function nests no deeper than N blocks      |
| `lines`       | a function is at most N lines long            |
| `nofor`       | a function holds no `for` loop                |
| `absent`      | nothing in the file is called NAME any more   |
| `order`       | the top-level names appear in the order given |
| `blankbefore` | a given line is preceded by a blank line      |

Each task then listed the checks that prove its own change. These are two of
the 18, cut down to the actions:

```yaml
tasks:
  - id: 6
    name: Flatten the line-assembly loop in proc.py read_lines
    prompt: |
      ...
    actions:
      - action: python3 -I "$(dirname "$MILHOUSE_TASK_FILE")/shape.py" depth src/milhouse/engine/proc.py read_lines 2
      - action: python3 -I "$(dirname "$MILHOUSE_TASK_FILE")/shape.py" nofor src/milhouse/engine/proc.py read_lines
  - id: 14
    name: Order helpers in call order in tasks.py
    prompt: |
      ...
    actions:
      - action: python3 -I "$(dirname "$MILHOUSE_TASK_FILE")/shape.py" order src/milhouse/tasks.py parse_tasks parse_timeout _check_tags _root_nodes
```

Every check failed on the old code and passed once the right change was made,
so a task only counted as done when the code really looked different. Thirty
checks across 18 tasks cost me one script of about 140 lines. When a check
failed, the message said exactly what was wrong, such as `read_lines nests 3
blocks deep, the limit is 2`, and the task went red for that reason instead of
for a vague one.

You can start much smaller. This is `nesting.py`, the `depth` check on its own:

```python
"""Fail when a function nests blocks deeper than allowed.

usage: nesting.py FILE FUNCTION MAX
"""

import ast
import sys
from pathlib import Path

BLOCKS = (ast.If, ast.For, ast.While, ast.With, ast.Try)


def depth(node: ast.AST) -> int:
    deepest = 0
    for child in ast.iter_child_nodes(node):
        deepest = max(deepest, depth(child))
    return deepest + isinstance(node, BLOCKS)


path, name, limit = sys.argv[1], sys.argv[2], int(sys.argv[3])
tree = ast.parse(Path(path).read_text())
functions = [n for n in ast.walk(tree) if isinstance(n, ast.FunctionDef) and n.name == name]
if not functions:
    sys.exit(f"{name} not found in {path}")

found = max(depth(statement) for statement in functions[0].body)
if found > limit:
    sys.exit(f"{name} nests {found} blocks deep; the limit is {limit}")
```

`MILHOUSE_TASK_FILE` is the absolute path of `tasks.yaml`, so `dirname` of it is the
run folder, and the action works from wherever you started `milhouse`:

```yaml
tasks:
  - id: 1
    name: Flatten load in loader.py
    prompt: |
      Make `load` in `src/loader.py` nest no deeper than two blocks. Move the
      innermost body into a named function. Behaviour must not change.
    actions:
      - action: python3 -I "$(dirname "$MILHOUSE_TASK_FILE")/nesting.py" src/loader.py load 2
      - action: uv run pytest -n auto tests/unit
```

The check goes first, so a session that left the function alone fails on the
real reason instead of slipping through on green tests. The second line is
still worth having, because flattening is only a win if nothing broke.

Where it goes from here is up to you. A few things a script can check that no
off-the-shelf tool does for you:

- **The task stayed in its lane.** Read `git diff --name-only` and fail if the
  session touched any file the task didn't name.
- **The public API didn't move.** Import the module before and after, compare
  the functions and signatures, and fail on any difference.
- **The output is byte-identical.** Run the program on a fixed input and
  compare it with a saved golden file.
- **Nothing got slower.** Time a benchmark and fail if it regressed more than
  5%.
- **The generated files are valid.** Check the migration applied, the schema
  validates, or the docs build with no broken links.
- **A reviewer signs off.** Call another model or a review tool and turn its
  verdict into an exit code.

Some habits that keep a check like this honest:

- **Run it on the untouched code first.** If it passes before the work, it
  proves nothing. It should fail now and pass once the task is done.
- **Make sure it can pass.** Try it on a correct solution, including ones that
  differ from what you pictured. A check that no right change could satisfy
  fails the task every time, and the fault is yours, not Claude's.
- **One check per action.** Several checks for one task are several entries, so
  the failure names the one that broke.
- **Keep `-I`.** It stops Python importing a file from the current folder by
  accident. The check should only run its own script.
- **Say the checks exist in the shared prompt.** A line like "milhouse runs a
  structural check after your session" tells Claude what will be judged.

## One command per action

milhouse doesn't mind how you write an action. `make test && git commit -am done`
is one action and works fine. After a few months of running loops, though,
I'd suggest giving each command its own entry, as the example above does.

The reason is what you see when something breaks. milhouse already runs the list in
order and stops at the first failure, so you lose nothing by splitting a chain.
What you gain is that the failure names the exact command, in the task's
reason, the status line, and the Actions pane. With a chain, it names the
whole chain and you're off to the log to work out which part fell over.

If you really do need a bunch of commands to run as one step, put them in a
shell script and make the action call the script. The action stays simple,
the script is where the logic lives, and you can run it by hand to debug it.

The `||` in the commit action is the one place I'd keep things on a line. It's
not two commands, it's one step: "commit if there's anything to commit".

## Timeouts

Every action has a time limit. milhouse uses the first of these it finds:

1. `--action-timeout <duration>` on the command line, which overrides every
   action's own timeout.
2. The action's own `timeout`.
3. 10 minutes.

Running out of time fails the task like any other failure, but the message
says so:

```text
error: loop error: task 1: Wait too long failed: action "sleep 5" timed out after 1s
```

`milhouse --dry-run` prints each action's limit and where it came from. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

## Environment variables

Your actions can use these:

| Variable             | Value                           | Set for                       |
| -------------------- | ------------------------------- | ----------------------------- |
| `MILHOUSE_TASK_FILE` | Absolute path of `tasks.yaml`   | every action                  |
| `MILHOUSE_LOG_DIR`   | Absolute path of the log folder | every action                  |
| `MILHOUSE_TASK_ID`   | The task's `id`                 | a task's own and `after_task` |
| `MILHOUSE_TASK_NAME` | The task's `name`               | a task's own and `after_task` |

Put them in double quotes, as `"$MILHOUSE_TASK_NAME"`, so the shell treats the
value as text and never as a command. `after_run` actions don't get the two
task variables, even if an outer milhouse set them.

## Committing after each task

The three commit actions from the example are what I use. Put them last in
`after_task`, since milhouse doesn't undo earlier actions when a later one fails:

```yaml
after_task:
  - action: git add -A -- :/
  - action: git reset -q -- "$MILHOUSE_TASK_FILE" "$MILHOUSE_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "$MILHOUSE_TASK_NAME"
```

The bundled skill and template write these three for you. Here's what each
one is for:

- `git add -A -- :/` stages everything from the repository root, wherever you
  started `milhouse`.
- `git reset -q -- "$MILHOUSE_TASK_FILE" "$MILHOUSE_LOG_DIR"` takes the run folder's own
  files back out. milhouse rewrites `tasks.yaml` after every task and the logs hold
  every session's output, so neither belongs in a commit. This works whether
  the run folder is ignored (say, `.local/` in `.gitignore`) or not.
- `git diff --cached --quiet ||` skips the commit when nothing is staged. A
  task that changed nothing has nothing to commit, and without this a clean
  tree would make the action fail.
- `git commit -s -m "$MILHOUSE_TASK_NAME"` commits with the task's name as the
  subject. Signing, hooks, and the message are all up to you.

The run folder (`tasks.yaml` and `logs/`) has to be inside the git work tree
for the `git reset` action. If it's outside, git refuses the paths (exit 128),
so drop that action and keep the run folder out of the repository. A
`--sandbox-settings` file inside the repository needs its own `.gitignore` line or
`git reset` path too.

To commit once for the whole run instead, put the same three actions in
`after_run` with a fixed message. There's an example in the next section.

## Coming from commit modes and gates

These are gone, with no aliases. Use one of them and milhouse stops with a message
that names its replacement:

| Before           | Now                                       |
| ---------------- | ----------------------------------------- |
| `--commit task`  | The commit actions last in `after_task`   |
| `--commit run`   | The commit actions in `after_run` (below) |
| `shared.gates`   | `shared.after_task`                       |
| `cmd:` in a gate | `action:`                                 |
| `--gate-timeout` | `--action-timeout`                        |

`--commit` on its own exits 2.

For what `--commit run` used to do:

```yaml
after_run:
  - action: git add -A -- :/
  - action: git reset -q -- "$MILHOUSE_TASK_FILE" "$MILHOUSE_LOG_DIR"
  - action: git diff --cached --quiet || git commit -s -m "milhouse: tasks completed"
```

Remember that `after_run` actions have no `MILHOUSE_TASK_ID` or `MILHOUSE_TASK_NAME`,
and that by the time they run every task has already been saved as done.

The run log changed too: `gate_finished` is now `action_finished`, and the
`run_started` field `gate_timeout` is now `action_timeout`. Exit 4 used to mean
a failed commit. See [Plain mode and the run log](Plain-mode-and-the-run-log).

## Things to watch for

- **milhouse only stops what it started.** If milhouse itself is killed with SIGKILL, an
  action or a Claude session can keep going. Stop it with Ctrl-C or SIGTERM
  instead, which lets milhouse clean up, and after a SIGKILL check nothing is still
  running before you start again.
- **Two runs can share a work tree.** milhouse takes no lock, so two runs in one tree
  can commit each other's changes.
- **A task doesn't get its own commit.** The commit actions take whatever is in
  the work tree at the time.
- **Earlier actions stick when a later one fails.** Order is yours to get
  right. A failed `after_task` action also leaves the task's file changes in
  the work tree.

## Related

- [Write a task file](Write-a-task-file) covers the task-file rules.
- [When a task fails](When-a-task-fails) shows a failed action and how to carry
  on.
- [Command-line reference](Command-line-reference) covers `--action-timeout`
  and the exit codes.
