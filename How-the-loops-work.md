# How the loops work

This is how milhouse's own changes get built with milhouse. A loop is a run folder with a
`tasks.yaml` in it, run on a feature branch with a commit action last in
`after_task`.

## The process

1. Write the change as a list of tasks. The build plans live in
   [docs/plans](https://github.com/twistingmercury/milhouse/tree/develop/docs/plans).
2. Put the task file in a run folder under `.local/`. The repository ignores
   `.local/`, so the run folder and its logs stay out of commits.
3. Start from a clean work tree on a feature branch created from `develop`.
   milhouse doesn't check the tree, so starting clean keeps each commit down to one
   task's work.
4. Run the loop. Sessions leave their changes in the work tree and don't
   commit. When a task completes, milhouse runs its own actions and then its `after_task` actions, and the
   commit action commits the work with the task's name as the message. If a
   task fails, its changes stay uncommitted. What to do next is in
   [Actions](Actions) and [When a task fails](When-a-task-fails).
5. After the loop, read-only reviewers look at the result. They don't edit the
   code. Reviews aren't part of milhouse.
6. Do one fix pass for whatever the reviewers found.
7. Build with `make build` and open a pull request into `develop`.

## What the history shows

Recent feature work reached `develop` through pull requests, such as
`Replace --commit with after_task and after_run actions (ADR-026) (#12)`.
Each release has a version bump commit that also adds its changelog entry.

## Limits

- This loop process is how the project owner works. The repository's own docs
  cover the design and the plans, not the review steps.
- A loop stops at the first failed task, so the next step has to wait until the
  failure is fixed and reset. See [When a task fails](When-a-task-fails).

## Related

- [Contributing](Contributing) covers the code layout, the tests, and the pull
  request flow.
