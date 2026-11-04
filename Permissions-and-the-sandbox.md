# Permissions and the sandbox

Every real run has to say how Claude's sessions run: inside a sandbox, or
with no sandbox and no permission checks. alr has no default, so a session
never ends up unsandboxed by accident. You've got three choices:

- A **preset**, `tight` or `large`. alr writes the settings file for you.
- A **settings file** of your own, a Claude Code settings JSON file.
- **No sandbox**, `--yolo`.

## Presets: `--sandbox tight|large`

A preset is a fixed answer to "what may sessions touch?" that alr turns into
a settings file, so you don't have to write one.

- **Tight** gives sessions no network and no Docker, and hides your credential
  folders.
- **Large** lets sessions reach a fixed list of package and source hosts, and
  lets them run `docker` and `./build/build.sh` outside the sandbox, with your
  full access. It also hides the credential folders.

The credential folders are `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.config/gh`,
`~/.netrc`, and `~/.claude`. The hosts are `github.com`,
`*.githubusercontent.com`, `crates.io`, `*.crates.io`, `pypi.org`,
`files.pythonhosted.org`, `registry.npmjs.org`, `proxy.golang.org`,
`sum.golang.org`, and `storage.googleapis.com`.

```sh
alr -d <folder> --sandbox tight
```

A preset always writes exactly the same file. Tight is this one:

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

Large adds `network.allowedDomains` with the host list, plus two things for
Docker:

- `sandbox.excludedCommands: ["docker *", "./build/build.sh", "./build/build.sh *"]`
  runs those commands outside the sandbox.
- A top-level `permissions.allow` of `Bash(docker *)`, `Bash(./build/build.sh)`,
  and `Bash(./build/build.sh *)`. A command outside the sandbox still goes
  through Claude Code's permission check, and an unattended session has nobody
  to approve it, so without these rules `docker` was just denied.

`./build/build.sh` is on the list because it calls Docker, and inside the
sandbox it can't reach the Docker socket.

Docker is the one thing that weakens the sandbox: an excluded command runs with
your full access, and `docker *` covers everything Docker can do, including a
compose file the session just wrote. Running `build.sh` outside the sandbox
doesn't add to that. A session can edit `build.sh`, but it could already run
`docker run -v /:/host` and reach the whole machine. If you don't want that,
use Tight.

### The file alr writes

A preset is written to `<folder>/sandbox.json`, the same file alr reads when
no flag is given, so the next run of that folder needs no flag and the folder
still reproduces the run. alr treats that file as its own to replace: a preset
overwrites whatever `sandbox.json` is there, and alr can't tell its file from
one you wrote. Keep a hand-written file under another name and pass it with
`--sandbox-settings`.

alr writes the file when the run starts, once every check has passed. In the
view that's when you press Start; Cancel or Quit throws the choice away. If alr
won't start, the folder is left as it was, and `--dry-run` prints the path and
writes nothing. If alr can't write `sandbox.json`, it won't start at all. The
reason it gives is `sandbox-file-unwritable`, exit 3.

The file alr writes is a regular file. If `sandbox.json` is a symlink, a
preset replaces the link itself, not the file it points to. If it's a
folder, alr won't run it.

## No sandbox: `--yolo`

`--yolo` runs each session with `claude --print --dangerously-skip-permissions`.
Claude can then run any command and edit any file your user can, without
asking. Only use it in a folder you trust and can restore.

```sh
alr -d <folder> --yolo
```

## Your own settings file: `--sandbox-settings`

A sandboxed session runs with a Claude Code settings file. alr passes it as
`--settings` with `--permission-mode acceptEdits`. alr only reads the file, when the
run starts, and never writes to it.

alr sets three keys in the sandbox block, whatever the file says:

- `sandbox.enabled`: `true`. The sandbox is on.
- `sandbox.allowUnsandboxedCommands`: `false`. A session can't ask to run
  outside it.
- `sandbox.failIfUnavailable`: `true`. The run stops instead of continuing
  unsandboxed.

Everything else in the file goes to Claude as is. The file has to be a JSON
object. Here's a small example:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]}}}
```

With that file, each session gets this argument after `--settings`:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]},"enabled":true,"allowUnsandboxedCommands":false,"failIfUnavailable":true}}
```

A preset's file carries the same three keys, so the file alone describes the
box. alr still forces them at run time, so a hand edit can't weaken them.

## What the sandbox does not cover

The sandbox applies to Claude's sessions only. alr runs the actions (through
`sh -c`) itself, outside the sandbox and with the same access you have. A commit
action also runs the repository's git hooks. Check the task file's actions
before you run it. See [Actions](Actions).

## Where the choice comes from

`--sandbox`, `--sandbox-settings`, and `--yolo` are each a complete answer, so
any two together are a usage error, exit 2. Otherwise alr takes the first of
these that applies:

1. One of the three flags: that answer. `--sandbox` and `--yolo` win over a
   `sandbox.json` in the run folder, and `--sandbox` replaces it.
2. `<folder>/sandbox.json`: when it exists and no flag is given, the run is
   sandboxed with that file. alr won't run with a file that's unreadable or
   isn't a JSON object; it stops with `invalid-sandbox-settings`, exit 3. If
   alr wrote the file, someone edited it: delete it or pass `--sandbox`.
3. None of these: in plain mode the run stops with an error, exit 2. In the
   full-screen view a dialog asks.

A dry run needs no choice and starts no session.

Plain mode records the choice in the first line of `run.jsonl`, as
`"permissions":"sandbox"` or `"permissions":"skip"`. The file in the folder is
the record of which preset ran. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

Here's what those errors look like:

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

If nothing's been chosen, the view opens the permissions dialog before a run
can start. You can press `p` to open it any time before Start. The options, in
order:

- **Use the settings file `<path>`.** Only shown when a file already answers
  the question: the run folder's `sandbox.json`, or the `--sandbox-settings` file.
  Nothing is written.
- **Tight sandbox.**
- **Large sandbox.**
- **Skip permissions (no sandbox).** Same as `--yolo`.

Whatever answered the question at launch starts selected. With nothing
given, Tight does.

![The permissions dialog with the run folder's own file chosen](images/view-permissions-presets-dialog.png)

*The dialog with the run folder's own file chosen. The switches are greyed
because a file of your own is used as it is, and the preview shows the file.*

Three switches sit under the options: sessions may reach the web, sessions may
run Docker (outside the sandbox), and hide credential folders. Choosing a
preset sets them. Moving one takes you off the preset, and the strip then reads
`sandbox (tight, adjusted)` or `sandbox (large, adjusted)`. The switches are
greyed out when the folder's file or Skip is chosen. The command line has the two
presets but no switches.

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
