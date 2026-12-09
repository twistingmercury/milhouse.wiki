# Task review

A task review is a second pair of eyes on one task's work. When you opt a task
in, milhouse starts a fresh Claude Code session after the task finishes, and
that session's only job is to find what's wrong with the result. If it finds
something, another fresh session fixes it, and the check runs again.

It costs extra sessions, so turn it on only for the tasks that are worth it.

## Turn it on

Add `task_review: true` to a task:

```yaml
shared:
  prompt: |
    ...
  max_task_review_rounds: 2
tasks:
  - id: 3
    name: Add the parser
    task_review: true
    prompt: |
      ...
    actions:
      - action: python3 -m unittest
```

- `task_review` (optional, default `false`): opt this task in.
- `max_task_review_rounds` (optional, in the `shared` block): a whole number of
  at least 1. It caps how many review and fix rounds a task gets. Without it,
  milhouse uses the default in `~/.local/milhouse/config.yaml`, which is `1`.

A task that doesn't opt in runs exactly as before.

## What happens

1. The task's session runs, then the task's own `actions`.
2. A fresh session reviews the work and writes its findings to a file.
3. If there are no findings, the review is done. If there are, a fresh session
   fixes them, the task's own `actions` run again, and the review repeats.
4. This stops when a review finds nothing, or when the rounds run out. If they
   run out with findings still open, one last review runs with no fix after it.
5. The shared `after_task` actions run once, after the last review. That's why
   a commit there holds the reviewed code.

With the default of 1 round, a task that has a problem gets a review, a fix, and
a final review. An opted-in task can use up to `2 × max_task_review_rounds + 2`
sessions in all.

Put actions on a task you opt in, and make them ones that fail on bad work. The
review isn't a substitute for them.

## What the reviewer does

The review session is told to assume the work is wrong. It uses `git` to see
what changed, runs the code when it has to, and reports only what it can
reproduce. It checks the work against the code-shape and obvious-code rules
that are written into its prompt, and against any rules its own session loads,
such as your project's `CLAUDE.md`. It never changes code.

The fixing session gets only the findings. It fixes those and nothing else.
When a finding is a wrong behavior that no test caught, the fix includes a new
test that fails without the fix and passes with it, even if the task's own
prompt limits which tests to write. The reviewer doesn't report a test of
behavior the task asks for, so a later round won't ask to remove it.

## Findings that stay open

Findings still open at the end of the last review become GitHub issues, one per
finding. This needs the `gh` command (the [GitHub CLI](https://cli.github.com/))
installed and logged in. milhouse checks with `gh auth status` once, before the
first issue. If that fails, it logs one note and files nothing.

Each issue has a title of `<rule>: <file>` and a body with the file, the line,
the rule, and why it matters. It goes to the repository `gh` picks from the
folder you started `milhouse` in.

A few things to know:

- A task still counts as completed when findings are left open. The issues are
  how you hear about them.
- A task that fails files no issues.
- milhouse never files issues for a task that was already completed, so an
  issue it missed (no `gh`, or a stop while it was filing) is one you file by
  hand from the findings file.

## Where to look afterward

A task that opts in always logs to the run folder's `logs` folder, so the
findings have somewhere to go. Each run gets its own timestamped folder, and in
it:

- `findings-task<id>-round<n>.yaml` holds the findings from round `n`.
- `findings-task<id>-final.yaml` holds the last review's findings, when one ran
  after the rounds ran out.
- `run.jsonl` has a `review_step_finished` event for each review and fix, with
  the round and how many findings there were, and an `issue_filed` event for
  each issue.
- The task's own log has a line such as `issue filed: <url>` for each issue.

A findings file is a YAML list of findings, and an empty list (`[]`) means a
clean review. If the file is missing or isn't valid YAML, the review didn't
finish and the task fails. See [When a task fails](When-a-task-fails). The log
folder and `run.jsonl` are covered in
[Plain mode and the run log](Plain-mode-and-the-run-log).

## Change the prompts

milhouse copies its two prompts to `~/.local/milhouse/prompts/` the first time it
runs: `task_review.md` and `task_remediation.md`. It reads them from there, so
you can edit them, for example to add rules for your language. Both must keep
the `{findings_file}` marker, and milhouse refuses to run a prompt without it.
It never rewrites a prompt you've changed.

## Next

Back to [Write a task file](Write-a-task-file).
