# Permissions and the sandbox

Every real run must choose how Claude's sessions run: inside a sandbox defined
by a Claude Code settings file, or with no sandbox and no permission checks.
alr has no default, so a session never runs unsandboxed by accident.

## No sandbox: `--yolo`

`--yolo` runs each session with `claude --print --dangerously-skip-permissions`.
Claude can then run any command and edit any file that your user can, without
asking. Use it only in a folder you trust and that you can restore.

```sh
alr -d <folder> --yolo
```

## Sandbox: a settings file

A sandboxed session runs with a Claude Code settings file. alr passes it as
`--settings` with `--permission-mode acceptEdits`. The file is read when the run
starts and is never written.

alr sets three keys in the sandbox block, whatever the file says:

- `sandbox.enabled`: `true`. The sandbox is on.
- `sandbox.allowUnsandboxedCommands`: `false`. A session cannot ask to run
  outside it.
- `sandbox.failIfUnavailable`: `true`. The run stops instead of continuing
  unsandboxed.

Other keys in the file pass to Claude unchanged. The file must be a JSON object.
Here is a small example:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]}}}
```

With that file, each session gets this argument after `--settings`:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]},"enabled":true,"allowUnsandboxedCommands":false,"failIfUnavailable":true}}
```

## What the sandbox does not cover

The sandbox applies to Claude's sessions only. alr runs the gates (through
`sh -c`) and the git commands of a committing run itself, outside the sandbox
and with your user's rights. A `--commit task` or `--commit run` run also runs
the repository's git hooks. Check the task file's gates before you run it. See
[Commit modes](Commit-modes).

## Where the choice comes from

alr takes the first of these that applies:

1. `--sandbox-settings <file>` and `--yolo` together: an error, exit 1.
2. `--yolo`: no sandbox. It wins over a sandbox file in the run folder.
3. `--sandbox-settings <file>`: the sandbox with that file. It wins over the
   run folder's sandbox file.
4. `<folder>/sandbox.json`: when it exists and no flag is given, the run is
   sandboxed with that file.
5. None of these: in plain mode the run stops with an error, exit 1. In the
   full-screen view a dialog asks.

A dry run needs no choice and starts no session.

Plain mode records the choice in the first line of `run.jsonl`, as
`"permissions":"sandbox"` or `"permissions":"skip"`. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

Examples of the errors:

```text
error: pass --sandbox-settings <path>, or --yolo to run without a sandbox
```

```text
error: --sandbox-settings and --yolo cannot be used together
```

## The full-screen view

With no choice made, the view opens the permissions dialog before a run can
start. The dialog offers two options:

- **Sandbox, with a settings file.** A path field is filled with the run
  folder's `sandbox.json` when there is one. The file is checked when you press
  OK. A file that is missing or is not a JSON object stays on the dialog with
  its error.
- **Skip permissions (no sandbox).** Same as `--yolo`.

Cancel leaves the choice unset. Start stays off until a choice is made. The
strip shows the current choice as `Permissions: sandbox`, `Permissions: skip`,
or `Permissions: not chosen`.

## Related

- [Your first run](Your-first-run) uses `--yolo` in a short example.
- [Reading the screen](Reading-the-screen) shows where the permissions setting
  appears.
