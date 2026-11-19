# Permissions and the sandbox

Every real run has to say how Claude's sessions run: inside a sandbox, or
with no sandbox and no permission checks. milhouse has no default, so a session
never ends up unsandboxed by accident. You've got three choices:

- A **sandbox** from `~/.local/milhouse/sandboxes/`, picked by name with
  `--sandbox <name>`.
- A **settings file** kept somewhere else, a Claude Code settings JSON file,
  with `--sandbox-settings <path>`.
- **No sandbox**, `--yolo`.

## Sandboxes: `--sandbox <name>`

A sandbox is a Claude Code settings file in `~/.local/milhouse/sandboxes/`. Its name
is the file name without `.json`. `--sandbox tight` reads `tight.json`.

milhouse ships two, `tight.json` and `large.json`. They're ordinary files, so you
can edit them, and you can add your own, say `my_sandbox.json`, and pick it
with `--sandbox my_sandbox`.

```sh
milhouse -d <folder> --sandbox tight
```

milhouse reads the file in place each time a run starts. It doesn't copy it into the
run folder, so an edit reaches the next run of every folder.

What counts as a sandbox:

- Every `*.json` file directly in `~/.local/milhouse/sandboxes/`. Subfolders and
  dotfiles don't count.
- A name can only have letters, digits, `-`, and `_`. A file named any other
  way isn't listed.
- `yolo` and `custom` are reserved. A `yolo.json` or `custom.json` isn't
  listed, and `--sandbox custom` is an unknown name.

A name with no file is a usage error, exit 2. The message lists the sandboxes
that exist:

```text
error: --sandbox: no sandbox named typo; the sandboxes are: large, tight
```

### The shipped files

- **Tight** gives sessions no network and no Docker, and hides your credential
  folders.
- **Large** lets sessions reach a fixed list of package and source hosts, and
  lets them run `docker` and `./build/build.sh` outside the sandbox, with your
  full access. It can also write the package caches of common build tools (see
  [Writes outside the project](#writes-outside-the-project)). It hides the
  credential folders too.

The credential folders are `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.config/gh`,
`~/.netrc`, and `~/.claude`. The hosts are `github.com`,
`*.githubusercontent.com`, `crates.io`, `*.crates.io`, `pypi.org`,
`files.pythonhosted.org`, `registry.npmjs.org`, `proxy.golang.org`,
`sum.golang.org`, `storage.googleapis.com`, `api.nuget.org`, and
`repo.maven.apache.org`.

Tight is this file:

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

### How the files get there

milhouse owns `tight.json` and `large.json`. Every real run compares them with the
copies it ships:

- Missing, or the whole `sandboxes/` folder missing: milhouse adds the file and
  prints `Added <path>`.
- The same as the shipped file: nothing happens and nothing is printed.
- Different (you edited it, or a newer milhouse ships a changed one): milhouse
  overwrites it with the shipped file and prints `Updated <path>`. It keeps no
  backup.

So a fix to a shipped sandbox reaches you on the next run, and an edit made in
place to `tight.json` or `large.json` doesn't survive. To tailor one, copy it
under another name, say `my_large.json`, and pick that with
`--sandbox my_large`. milhouse never touches a file with any other name.

If a file can't be updated (the folder is read-only, say), milhouse prints
`warning: sandbox <name>: <path>: <reason>` on stderr and the run goes on with
the file that's there. A missing file it can't add is different: that stops the
run with `config-unwritable`, because there's nothing to pick. A symlink at
`tight.json` or `large.json` is replaced with the real file, and the target it
pointed at is left alone.

A dry run writes nothing. For each file a real run would change it prints
`sandbox: <path> (added on a real run)` or
`sandbox: <path> (updated on a real run)`. `--validate` syncs the files like a
real run.

### Letting commands out of the sandbox

A sandbox file can let named commands out. `sandbox.excludedCommands` lists
them, and matching `permissions.allow` rules let an unattended session run
them. Large does this for `docker *`, `./build/build.sh`, and
`./build/build.sh *`.

A Bash call only leaves the sandbox when the exclusions cover every command in
it. So your task prompts need to tell the session to run such a command as its
own call, exactly as listed, with no redirect, pipe, `;`, `&&`, or `echo`
around it. See [Write a task file](Write-a-task-file#prompts-and-the-sandbox).

### Writes outside the project

A sandboxed session can write inside the project and nowhere else. A tool that
caches under your home folder fails unless the sandbox lets it write there.
Large does that for these folders:

| Tool | Folder |
| ---- | ------ |
| uv | `~/.cache/uv` |
| pip | `~/.cache/pip` |
| npm | `~/.npm` |
| Go modules and checksums | `~/go/pkg` |
| Go build cache | `~/.cache/go-build` |
| Cargo | `~/.cargo/registry` |
| .NET | `~/.nuget/packages` |
| Maven | `~/.m2/repository` |
| Gradle | `~/.gradle` |

I checked each one with a real sandboxed Claude Code session: the tool failed
with a read-only file system under the old Large and worked with these
folders. Not checked: Cargo's git dependencies (`~/.cargo/git`) and the Gradle
plugin hosts. A writable cache has a cost: a session could poison it for later
builds that read it. Tight writes nothing outside the project.

For a tool that isn't on the list, add its folder to
`sandbox.filesystem.allowWrite` in your own sandbox file (a copy of Large under
another name), or have the task use a cache inside the project:

```json
{"sandbox":{"filesystem":{"allowWrite":["~/.cache/uv"]}}}
```

### Java builds under Large

Maven and Gradle can write their caches and reach Maven Central, but they still
fail with `407 Proxy Authentication Required`. The sandbox sends network traffic
through a local proxy that wants a login, and the login is inside the
`HTTPS_PROXY` variable. Most tools read it from there. Java tools don't. Hand
it over from a small script and the builds work. This split of `HTTPS_PROXY`
prints nothing:

```sh
rest=${HTTPS_PROXY#*//}
creds=${rest%%@*}
hostport=${rest##*@}
export JVM_PROXY_USER=${creds%%:*}
export JVM_PROXY_PASS=${creds#*:}
export JVM_PROXY_HOST=${hostport%%:*}
export JVM_PROXY_PORT=${hostport##*:}
```

What worked when I tried it, with Maven 3.9.9 and Gradle 9.2.1 on Java 25:

- **Gradle:** pass `-Dhttp.proxyHost`, `-Dhttp.proxyPort`, `-Dhttp.proxyUser`,
  and `-Dhttp.proxyPassword` (the same four with `https`) from those variables,
  and run with `--no-daemon`. A Gradle too old for your JDK fails before it
  gets that far.
- **Maven:** use a `settings.xml` with a `<proxy>` for `http` and one for
  `https`, whose `<username>` and `<password>` are `${env.JVM_PROXY_USER}` and
  `${env.JVM_PROXY_PASS}`. Run `mvn -s settings.xml -Dmaven.resolver.transport=wagon`
  with `MAVEN_OPTS` set to `-Djava.io.tmpdir=$TMPDIR` plus the same `-Dhttps.proxy*`
  flags. The temp folder matters because Maven's console library writes a lock
  file to `/tmp`, which is read-only in the sandbox.

Put this in your task prompt, or in a script the task runs. Remember that a
command that sets a variable inline (`VAR=value cmd`) can be refused, so
`export` it first.

### Rules for every sandbox file

milhouse sets four keys in the sandbox block, whatever the file says:

- `sandbox.enabled`: `true`. The sandbox is on.
- `sandbox.allowUnsandboxedCommands`: `false`. A session can't ask to run
  outside it.
- `sandbox.failIfUnavailable`: `true`. The run stops instead of continuing
  unsandboxed.
- `sandbox.autoAllowBashIfSandboxed`: `true`. A command that runs inside the
  sandbox needs no approval. Nobody is there to answer a prompt in a run, and
  since Claude Code 2.1.326 a sandboxed command waits for one unless this is on.
  A command that leaves the sandbox still goes through `permissions.allow`.

Everything else in the file goes to Claude as is, passed as `--settings` with
`--permission-mode acceptEdits`. A hand edit can't weaken the four keys.

The file has to be a JSON object, and its `sandbox` key, if it has one, has to
be an object too. milhouse won't run with a file that's unreadable or breaks that
rule. It stops with `invalid-sandbox-settings`, exit 3, and names the flag and
the file:

```text
error: refused: invalid-sandbox-settings: --sandbox my_sandbox: <path>: must be a JSON object
```

## Your own settings file: `--sandbox-settings`

For a settings file kept anywhere else, pass its path. milhouse reads it as it is
and never writes to it. The same rules apply, and a refusal reads:

```text
error: refused: invalid-sandbox-settings: --sandbox-settings <path>: must be a JSON object
```

Here's a small example file:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]}}}
```

With that file, each session gets this argument after `--settings`:

```json
{"sandbox":{"filesystem":{"denyRead":["~/"]},"enabled":true,"allowUnsandboxedCommands":false,"failIfUnavailable":true}}
```

## No sandbox: `--yolo`

`--yolo` runs each session with `claude --print --dangerously-skip-permissions`.
Claude can then run any command and edit any file your user can, without
asking. Only use it in a folder you trust and can restore.

```sh
milhouse -d <folder> --yolo
```

## What the sandbox does not cover

The sandbox applies to Claude's sessions only. milhouse runs the actions (through
`sh -c`) itself, outside the sandbox and with the same access you have. A commit
action also runs the repository's git hooks. Check the task file's actions
before you run it. See [Actions](Actions).

## Where the choice comes from

`--sandbox`, `--sandbox-settings`, and `--yolo` are each a complete answer, so
any two together are a usage error, exit 2. Otherwise milhouse takes the first of
these that applies:

1. One of the three flags: that answer.
2. The config default. `~/.local/milhouse/config.yaml` can name a sandbox, or
   `yolo`, under `defaults.sandbox.permissiveness.default`. It applies with or
   without `--dir`. A name with no file is refused as `invalid-config`.
   `custom` and `sandbox_file` are refused too: move the file into
   `~/.local/milhouse/sandboxes/` and use its name as `default`.
3. None of these: in plain mode the run stops with an error, exit 2. In the
   full-screen view a dialog asks.

A `sandbox.json` in the run folder doesn't count. milhouse doesn't read it and
doesn't write it. A run folder with only that file, and no flag or default,
stops with the error below. With `--dir`, milhouse also prints
`<folder>/sandbox.json is no longer read; pick a sandbox with --sandbox <name>`
and leaves the file alone. To keep using it, move it into
`~/.local/milhouse/sandboxes/` under a name you'll pick.

A dry run needs no choice and starts no session. If you do pass a sandbox, it
checks the file and prints its path. See
[Plain mode and the run log](Plain-mode-and-the-run-log#dry-run).

Plain mode records the choice in the first line of `run.jsonl`, as
`"permissions":"sandbox"` or `"permissions":"skip"`, and the path of the file
that was read as `sandbox_settings`. See
[Plain mode and the run log](Plain-mode-and-the-run-log).

Here's what those errors look like:

```text
error: pass --sandbox <name>, --sandbox-settings <path>, or --yolo to run without a sandbox; the sandboxes are: large, tight
```

When the folder has no sandboxes, the list reads `(none)`.

```text
error: --sandbox-settings and --yolo cannot be used together
```

```text
error: --sandbox cannot be used with --sandbox-settings or --yolo
```

## The full-screen view

If nothing's been chosen, the view opens the permissions dialog before a run
can start. You can press `p` to open it any time before Start. One list of
choices, in order:

- **Use the settings file `<path>`.** Only shown when you gave
  `--sandbox-settings`. Nothing is written.
- Every sandbox, by name.
- **Skip permissions (no sandbox).** Same as `--yolo`.

Whatever answered the question at launch starts selected. With nothing
given, `tight` does, or the first name if there's no `tight`.

Next to the list, a preview shows the selected file exactly as it is on disk,
under its path. The list is read when the dialog opens, so a file you add while
milhouse is running shows up the next time you open it.

A file the run would refuse is still listed, with the problem in parentheses
after its name: `not valid JSON`, `sandbox is not an object`, or
`cannot be read`. The preview shows the problem, and OK stays off while that
file is selected.

![The permissions dialog with a sandbox chosen](images/view-permissions-presets-dialog.png)

*The permissions dialog.*

![The permissions dialog with the Large sandbox chosen](images/view-permissions-large-preset.png)

*The dialog with Large chosen. The preview shows the file.*

OK keeps the choice. Cancel, or Esc, leaves the choice as it was. Start stays
off until a choice is made. Nothing is written when you press Start. The strip
shows the choice as `Permissions: sandbox (<name>)`, `sandbox (<path>)` for a
`--sandbox-settings` file, `skip`, or `not chosen`.

## Related

- [Your first run](Your-first-run) uses `--yolo` in a short example.
- [Reading the screen](Reading-the-screen) shows where the permissions setting
  appears.
- [Command-line reference](Command-line-reference) lists the three flags.
- [Write a task file](Write-a-task-file#prompts-and-the-sandbox) says how to
  word a prompt that runs a command outside the sandbox.
- The design is in
  [ADR-032](https://github.com/twistingmercury/milhouse/blob/develop/docs/design/02_architectural_decisions.md#adr-032-sandboxes-are-files-in-the-config-folder-picked-by-name).
