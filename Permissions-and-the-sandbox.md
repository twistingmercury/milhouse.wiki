# Permissions and the sandbox

Every real run must choose how Claude's sessions run: inside a sandbox, or
with no sandbox and no permission checks. alr has no default, so a session
never runs unsandboxed by accident. There are three answers:

- A **preset**, `tight` or `large`. alr writes the settings file for you.
- A **settings file** of your own, a Claude Code settings JSON file.
- **No sandbox**, `--yolo`.

## Presets: `--sandbox tight|large`

A preset is a fixed answer to "what may sessions touch?" that alr turns into
a settings file, so you do not write one.

- **Tight** gives sessions no network and no Docker, and hides your credential
  folders.
- **Large** lets sessions reach a fixed list of package and source hosts, and
  runs `docker *` outside the sandbox, with your full access. It also hides the
  credential folders.

The credential folders are `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.config/gh`,
`~/.netrc`, and `~/.claude`. The hosts are `github.com`,
`*.githubusercontent.com`, `crates.io`, `*.crates.io`, `pypi.org`,
`files.pythonhosted.org`, `registry.npmjs.org`, `proxy.golang.org`,
`sum.golang.org`, and `storage.googleapis.com`.

```sh
alr -d <folder> --sandbox tight
```

The same preset always produces the same bytes. Tight is this file:

```json
{
  "sandbox": {
    "allowUnsandboxedCommands": false,
    "enabled": true,
    "failIfUnavailable": true,
    "filesystem": {
      "denyRead": ["~/.ssh", "~/.aws", "~/.gnupg", "~/.config/gh", "~/.netrc", "~/.claude"]
    }
  }
}
```

Large adds `network.allowedDomains` with the host list and
`excludedCommands: ["docker *"]`. Docker is the one thing that weakens the
sandbox: an excluded command runs with your full access, and `docker *` covers
everything Docker can do, including a compose file the session just wrote.

### The file alr writes

A preset is written to `<folder>/sandbox.json`, the same file alr reads when
no flag is given, so the next run of that folder needs no flag and the folder
still reproduces the run. The file is alr's to replace: a preset overwrites
whatever `sandbox.json` is there. alr does not tell its own file from one you
wrote, so keep a hand-written file under another name and pass it with
`--sandbox-settings`.

The file is written when the run starts, after every check has passed. In the
view that is when you press Start; Cancel or Quit discards the choice. A
refused run leaves the folder as it was, and a `--dry-run` prints the path and
writes nothing. A `sandbox.json` alr cannot write is refused with
`sandbox-file-unwritable`, exit 3.

The file alr writes is a regular file. If `sandbox.json` is a symlink, a
preset replaces the link itself, not the file it points to. If it is a
folder, the run is refused.

## No sandbox: `--yolo`

`--yolo` runs each session with `claude --print --dangerously-skip-permissions`.
Claude can then run any command and edit any file that your user can, without
asking. Use it only in a folder you trust and that you can restore.

```sh
alr -d <folder> --yolo
```

## Your own settings file: `--sandbox-settings`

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

A preset's file carries the same three keys, so the file alone describes the
box, and alr still forces them at run time, so a hand edit cannot weaken them.

## What the sandbox does not cover

The sandbox applies to Claude's sessions only. alr runs the actions (through
`sh -c`) itself, outside the sandbox and with your user's rights. A commit
action also runs the repository's git hooks. Check the task file's actions
before you run it. See [Actions](Actions).

## Where the choice comes from

`--sandbox`, `--sandbox-settings`, and `--yolo` are each one answer. Any two
together are a usage error, exit 2. Then alr takes the first of these that
applies:

1. One of the three flags: that answer. `--sandbox` and `--yolo` win over a
   `sandbox.json` in the run folder, and `--sandbox` replaces it.
2. `<folder>/sandbox.json`: when it exists and no flag is given, the run is
   sandboxed with that file. A file that is unreadable or not a JSON object is
   refused with `invalid-sandbox-settings`, exit 3. If alr wrote the file,
   this means someone edited it: delete it or pass `--sandbox`.
3. None of these: in plain mode the run stops with an error, exit 2. In the
   full-screen view a dialog asks.

A dry run needs no choice and starts no session.

Plain mode records the choice in the first line of `run.jsonl`, as
`"permissions":"sandbox"` or `"permissions":"skip"`. The file in the folder is
the record of which preset ran. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

Examples of the errors:

```text
error: pass --sandbox-settings <path>, or --yolo to run without a sandbox
```

```text
error: --sandbox-settings and --yolo cannot be used together
```

```text
error: --sandbox cannot be used with --sandbox-settings or --yolo
```

## The full-screen view

With no choice made, the view opens the permissions dialog before a run can
start. Press `p` to open it at any time before Start. It offers, in this order:

- **Use the settings file `<path>`.** Shown only when a file answered the
  question: the run folder's `sandbox.json`, or the `--sandbox-settings` file.
  Nothing is written.
- **Tight sandbox.**
- **Large sandbox.**
- **Skip permissions (no sandbox).** Same as `--yolo`.

The choice that answered the question at launch starts selected. With nothing
given, Tight does.

![The permissions dialog with the run folder's own file chosen](images/view-permissions-presets-dialog.png)

*The dialog with the run folder's own file chosen. The switches are greyed
because a file of your own is used as it is, and the preview shows the file.*

Three switches sit under the options: sessions may reach the web, sessions may
run Docker (outside the sandbox), and hide credential folders. Choosing a
preset sets them. Moving one departs from the preset, and the strip then reads
`sandbox (tight, adjusted)` or `sandbox (large, adjusted)`. The switches are
greyed when the folder's file or Skip is chosen. The command line has the two
presets and no switches.

![The permissions dialog with the Large preset chosen, showing the file it writes](images/view-permissions-large-preset.png)

*The dialog with Large chosen. The preview shows the file alr writes to the run
folder's `sandbox.json` when you press Start.*

OK keeps the choice; Start writes the file. Cancel, or Esc, leaves the choice
as it was. Start stays off until a choice is made. The strip shows the choice
as `Permissions: sandbox (tight)`, `sandbox (large)`, `sandbox` for a file,
`skip`, or `not chosen`.

## Related

- [Your first run](Your-first-run) uses `--yolo` in a short example.
- [Reading the screen](Reading-the-screen) shows where the permissions setting
  appears.
- [Command-line reference](Command-line-reference) lists the three flags.
- The design is in
  [ADR-027](https://github.com/twistingmercury/agentic_loop_runner/blob/develop/docs/design/02_architectural_decisions.md#adr-027-sandbox-presets-alr-writes-the-run-folders-sandboxjson).
