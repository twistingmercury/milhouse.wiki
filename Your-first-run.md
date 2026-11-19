# Your first run

This page walks you from an empty folder to a finished two-task run, using the
full-screen view that opens in your terminal.

## Before you start

- milhouse is installed. See [Install](Install).
- The `claude` CLI is on your PATH.
- You have a project folder for Claude to work in. Sessions and actions work in
  the folder you start `milhouse` from, not in the run folder.

## Steps

1. Make a run folder. It holds the task file and, after a run, the logs:

   ```sh
   mkdir my-run
   ```

2. Create `my-run/tasks.yaml` with this content:

   ```yaml
   shared:
     prompt: |
       You are working in the project folder. Do only the one task you are given.

       End your output with one JSON line on its own:
       {"state": "completed", "error": ""}
       If the task did not succeed, end with {"state": "failed", "error": "one-line reason"} instead.
     after_task:
       - action: test -s hello.txt
         timeout: 1m
   tasks:
     - id: 1
       name: Create hello.txt
       prompt: |
         Create a file named hello.txt in the project folder. Its only content is one line:
         Hello from milhouse

         Check: `cat hello.txt` prints exactly that line.
     - id: 2
       name: Add a second line to hello.txt
       prompt: |
         Append the line Second line to hello.txt, after the first line.

         Check: `cat hello.txt` prints two lines: Hello from milhouse, then Second line.
   ```

   [Write a task file](Write-a-task-file) explains the rules for this file.

3. Check the file first. A dry run doesn't start any sessions and doesn't
   write anything:

   ```sh
   milhouse -d my-run --dry-run
   ```

   ```text
      ID  STATE      NAME
      --  ---------  ----
       1  PENDING    Create hello.txt
       2  PENDING    Add a second line to hello.txt
   after_task: test -s hello.txt: 1m (action)
   my-run/tasks.yaml is valid
   ```

4. Pick how sessions should run. There's no default, so you need one of
   these:

   - A sandbox by name. Add `--sandbox tight` to the command in step 5. milhouse
     reads `~/.local/milhouse/sandboxes/tight.json`.
   - A sandbox with your own settings file. Put it in
     `~/.local/milhouse/sandboxes/` and pick it by name, or pass
     `--sandbox-settings <file>`.
   - No sandbox, with no permission checks. Add `--yolo` to the command in
     step 5. Claude can run any command you can run.

   [Permissions and the sandbox](Permissions-and-the-sandbox) has the details.
   This example uses `--yolo`. If you skip this step, the view asks you in a
   dialog.

5. Go to the project folder and start the view, using the path to `my-run`
   from there:

   ```sh
   cd <project-folder>
   milhouse -d <path-to-my-run> --yolo
   ```

   The view opens with the run folder already filled in. Permissions reads
   "skip" because of `--yolo`. The task file has no commit action, so this run
   doesn't make any git commits. See [Actions](Actions) if you want one.

   ![The view before Start, with the run folder loaded](images/view-full-ready.png)

   *The view before Start. The Tasks pane lists the pending tasks and the Task
   pane shows the one the cursor is on. This capture is from a four-task run
   with a sandbox, so its strip says `sandbox` where yours says `skip`.*

6. Press `s` to start the run. milhouse runs both tasks in order, giving each one a
   session and then running its action. The status line above the Task pane
   shows which step is running and how long it's been going.

   ![The view during a run](images/view-full-running.png)

   *The view during the first task. The Tasks pane marks the running task with
   an arrow and counts its time, the status line says which step is running,
   and the Task pane shows Claude's output as it arrives.*

   [Reading the screen](Reading-the-screen) walks through each part of the
   view.

7. When both tasks are done, a "Run finished" pop-up appears with
   its `Exit` button already focused. Press Enter and milhouse exits. (Esc dismisses
   the pop-up instead, and the view stays open so you can read the result; `q`
   quits.)

   ![The Run finished pop-up after a completed run](images/view-run-done.png)

   *The pop-up after a completed run. This capture is from an 18-task loop; your
   run has two tasks. After it, the bottom line of the view reads
   `done in <time>`. A failed run says "Run failed" and names the failed
   task.*

   ![The full view after a completed loop](images/view-full-finished.png)

   *The view after a completed six-task loop. Every task is checked, and each
   task that ran in this session shows its time. This capture is older than
   v0.1.1: its strip has a Commit setting, and its right pane is the old Gates &
   commits pane, now called Actions.*

8. Take a look at the logs. Each run gets its own folder under `my-run/logs/`,
   named for the time the run started:

   ```text
   my-run/logs/<timestamp>/run.jsonl
   my-run/logs/<timestamp>/task-1.log
   my-run/logs/<timestamp>/task-2.log
   ```

   `task-N.log` has everything Claude and the action printed, and `run.jsonl`
   has the events. See
   [Plain mode and the run log](Plain-mode-and-the-run-log).

When the run is over, `my-run/tasks.yaml` marks each task `state: completed`,
and running the same folder again skips them.

If a task fails, see [When a task fails](When-a-task-fails).
