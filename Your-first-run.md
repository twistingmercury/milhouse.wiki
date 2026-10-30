# Your first run

This page takes you from an empty folder to a finished two-task run. It uses
the full-screen view, which opens in a terminal.

## Before you start

- alr is installed. See [Install](Install).
- The `claude` CLI is on your PATH.
- You have a project folder for Claude to work in. Sessions and actions run in
  the folder you start `alr` from, not in the run folder.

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
         Hello from alr

         Check: `cat hello.txt` prints exactly that line.
     - id: 2
       name: Add a second line to hello.txt
       prompt: |
         Append the line Second line to hello.txt, after the first line.

         Check: `cat hello.txt` prints two lines: Hello from alr, then Second line.
   ```

   The rules for this file are on [Write a task file](Write-a-task-file).

3. Validate the file. A dry run starts no session and writes nothing:

   ```sh
   alr -d my-run --dry-run
   ```

   ```text
      ID  STATE      NAME
      --  ---------  ----
       1  PENDING    Create hello.txt
       2  PENDING    Add a second line to hello.txt
   after_task: test -s hello.txt: 1m (action)
   my-run/tasks.yaml is valid
   ```

4. Choose how sessions run. There is no default, so a run needs one of these:

   - A sandbox preset. Add `--sandbox tight` to the command in step 5. alr
     writes `my-run/sandbox.json` for you when the run starts.
   - A sandbox with your own settings file. Put a `sandbox.json` in `my-run`,
     or pass `--sandbox-settings <file>`.
   - No sandbox, with no permission checks. Add `--yolo` to the command in
     step 5. Claude can run any command you can run.

   See [Permissions and the sandbox](Permissions-and-the-sandbox). This example
   uses `--yolo`. If you skip this step, the view asks you in a dialog.

5. Change to the project folder and start the view. Use the path to `my-run`
   from there:

   ```sh
   cd <project-folder>
   alr -d <path-to-my-run> --yolo
   ```

   The view opens with the run folder already set. The Permissions setting
   reads "skip" because of `--yolo`. The task file has no commit action, so this
   run makes no git commits. See [Actions](Actions).

   ![The view before Start, with the run folder loaded](images/view-full-ready.png)

   *The view before Start. The Tasks pane lists the pending tasks and the Task
   pane shows the one under the cursor. This capture is from a four-task run
   with a sandbox, so its strip reads `sandbox` where yours reads `skip`.*

6. Press `s` to start the run. The view runs both tasks in order: each task
   gets a session, then its action. The status line above the Task pane shows
   the step that is running and how long it has taken.

   ![The view during a run](images/view-full-running.png)

   *The view during the first task. The Tasks pane marks the running task with
   an arrow and counts its time, the status line says which step is running,
   and the Task pane shows Claude's output as it arrives.*

   [Reading the screen](Reading-the-screen) describes each part of the view.

7. When both tasks have finished, a "Run finished" pop-up appears. Press
   `Close`, or Esc, to dismiss it. The view stays open so you can read the
   result. Press `q` to quit.

   ![The Run finished pop-up after a completed run](images/view-run-done.png)

   *The pop-up after a completed run. This capture is from a six-task loop; your
   run has two tasks. The bottom line of the view then reads `done in <time>`.
   A failed run says "Run failed" and names the failed task.*

   ![The full view after a completed loop](images/view-full-finished.png)

   *The view after a completed six-task loop. Every task is checked, and each
   task run in this session has its time. This capture predates v0.1.1: its
   strip shows a Commit setting, and its right pane is the old Gates & commits
   pane, now called Actions.*

8. Find the logs. Each run writes a folder under `my-run/logs/`, named by the
   time the run started:

   ```text
   my-run/logs/<timestamp>/run.jsonl
   my-run/logs/<timestamp>/task-1.log
   my-run/logs/<timestamp>/task-2.log
   ```

   `task-N.log` holds what Claude and the action printed. `run.jsonl` holds the
   events. See [Plain mode and the run log](Plain-mode-and-the-run-log).

After the run, `my-run/tasks.yaml` records each task as `state: completed`.
Running the same folder again skips completed tasks.

If a task fails, see [When a task fails](When-a-task-fails).
