# How the loops work

This page describes how alr's own changes are built with alr. A loop is a run
folder that holds a `tasks.yaml`, run on a feature branch with a commit action
last in `after_task`.

## The process

1. Write the change as a list of tasks. The build plans live in
   [docs/plans](https://github.com/twistingmercury/agentic_loop_runner/tree/develop/docs/plans).
2. Put the task file in a run folder under `.local/`. The repository ignores
   `.local/`, so the run folder and its logs stay out of commits.
3. Start from a clean work tree on a feature branch created from `develop`.
   alr does not check the tree, so a clean start keeps each commit to one
   task's work.
4. Run the loop. Each session leaves its changes in the work tree and does not
   commit. When a task completes, alr runs the task's `after_task` actions, and
   the commit action commits the work with the task's name as the message. A
   failed task's changes stay uncommitted. For the steps after a failure, see
   [Actions](Actions) and [When a task fails](When-a-task-fails).
5. After the loop, read-only reviewers look at the result. They do not edit the
   code. Reviews are not part of alr.
6. Make one fix pass for the review findings.
7. Build with `make build` and open a pull request into `develop`.

## What the history shows

Recent feature work reached `develop` through pull requests, such as
`Replace --commit with after_task and after_run actions (ADR-026) (#12)`.
Each release has a version bump commit that also adds its changelog entry.

## Limits

- The loop process is the project owner's practice. The repository's own docs
  describe the design and the plans, not the review steps.
- A loop stops at the first failed task, so the next step starts only after the
  failure is fixed and reset. See [When a task fails](When-a-task-fails).

## Related

- [Contributing](Contributing) covers the code layout, the tests, and the pull
  request flow.
