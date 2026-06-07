# SOP, Close a Task

Default owner: Leo. Any specialist may run this, but Leo keeps the record and the task index,
so closing usually lands with him.

A task is a resumption point. It exists so that work spanning more than one turn or one
session can be picked up exactly where it stopped. Closing a task is the moment that
resumption point stops being live. It is terminal. A closed task is a record of what
happened, not a thing you reopen and keep editing. This procedure files the task in its final
home, forces an honest account of how it ended, lifts anything worth keeping into lasting
memory, and rebuilds the index so the team's view of open work stays true.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. The Outcome section below is
mandatory, not optional. A task closed without it is not closed, it is abandoned.

## When this runs

- The work the task tracked is finished and its success criteria are met. The task closes as
  **done**.
- The work is no longer wanted, no longer relevant, or has been folded into something else,
  and nobody will pick it up. The task closes as **cancelled**.
- The owner says the task is over in either direction ("that one's done," "drop that, we're
  not doing it").

If the work is merely paused or waiting on something, do not close it. A task stuck on an
external dependency stays in `in-progress` with a `blocked_reason`, not in a closed folder.
Closing is for tasks that have actually ended.

## The procedure

### 1. Decide the ending: done or cancel

There are exactly two ways a task closes. **Done** means the work was carried out and its
success criteria are satisfied. **Cancelled** means the work will not be carried out, for any
reason. There is no third outcome. Half-finished is not an ending; it is either still
in-progress or it is cancelled with the partial work described honestly in the Outcome.

Pick one before you touch anything else. The choice decides which folder the task moves to and
what the Outcome has to account for.

### 2. Verify the success criteria

Open the task and read the success criteria it was created with. For a **done** close, check
each one against what actually happened. If every criterion is met, the done close is honest.
If one is not met, you have two clean choices: finish that piece first, or close as cancelled
and say in the Outcome which criteria went unmet and why. Do not close as done over a
criterion that was never satisfied. A done that papers over a gap poisons the record for
whoever reads it later.

For a **cancelled** close, you still read the criteria, but the test is different: the Outcome
explains why they will not be met rather than confirming that they were.

### 3. Handle open sub-tasks

A task may have spawned sub-tasks or carry unfinished sub-steps. None of these can be left
dangling at close. Walk every open sub-task and resolve it one of three ways:

- **Finish it** if it is small and belongs to this close.
- **Lift it into its own task** if it is real work that outlives this one. Create the new task
  through the create-task procedure and link it back to this one as its parent, so the thread
  is not lost.
- **Cancel it explicitly** in the Outcome if it is no longer wanted, naming what is being
  dropped.

The rule is simple: nothing open survives the close silently. Every open sub-task is finished,
promoted to its own task, or named as dropped. A closed parent with quietly orphaned children
is a broken record.

### 4. Write the Outcome section (mandatory)

Add an `## Outcome` section to the task body. This is the heart of the close and it is never
skipped. It is a plain account of how the task actually ended, written for someone who was not
there. Cover, in your own words:

- What was done, or what was decided not to do.
- Whether the success criteria were met, and for any that were not, why.
- What changed as a result: notes written, deliverables produced, entities created or updated,
  links to each.
- For a cancellation, the reason it was cancelled and the state of any partial work.
- Any open sub-tasks that were promoted to new tasks or dropped (from step 3).

The Outcome is the difference between a task that taught the team something and one that just
vanished. Write it before you move the file.

### 5. Move the task to its final folder

A task's status mirrors its folder; the folder is the truth. Move the file to its terminal
home, nesting by year and month the way dated material always nests:

- A **done** task moves to `tasks/done/YYYY/MM/`.
- A **cancelled** task moves to `tasks/cancelled/YYYY/MM/`.

Use the year and month of the close. Create the month folder if it is missing, the same way
any writer creates a missing date folder. Update the task's `status` field to match the folder
it now sits in. The filename and id stay exactly as they were; closing never renames a task.

### 6. Lift durable lessons into a journal entry

Closing a task is one of the best moments to catch a lesson, because the work is fresh and its
result is known. If the task taught the running specialist something that will still matter
three months from now (a trap to avoid, a faster path, a rule that should have existed), write
it into that specialist's journal under `Team/<specialist>/journal/` through the write-journal
procedure. Link the journal entry to this task.

Keep the bar real. Not every close earns a journal entry. A routine task that went exactly to
plan teaches nothing durable, and a journal full of trivia is a journal nobody reads. Lift the
lessons that would change how the next task is run, and leave the rest in the Outcome.

### 7. Sync the session log

Record the close in the current session log under `session-logs/YYYY/MM/`, linked to the task
in its new folder and to any journal entry written in step 6. This is what keeps the
cross-reference web whole: tasks, session logs, and journal entries all point at each other, so
any later session can trace why a task ended the way it did. If a journal lesson graduated, the
session log is also where you note that it did.

### 8. Rebuild the task index

The close changed what is open, so the index is now stale. Rebuild `tasks/INDEX.md` from the
actual folder state through the rebuild-task-index procedure. The folder wins over any status
field that drifted, and the task id is authoritative. After the rebuild, the closed task no
longer shows among open work, and the index once again reflects reality. Leo's next session
boot reads this index, so leaving it stale hands the next session a false picture.

## Reopening

There is no reopen. Closing is terminal by design, so that a closed task is a stable record
that can be trusted not to change underneath whoever reads it. If closed work needs to start
again, that is new work: create a fresh task through the create-task procedure and link it to
the closed one as its parent. The history stays intact, the new task carries the new effort,
and the chain from old to new is explicit in the links rather than hidden in an edited file.

## Hard points

- **The Outcome is mandatory.** A task moved to a closed folder without an `## Outcome` section
  is not closed. Write the account first, move the file second.
- **Never close done over an unmet criterion.** If a success criterion was not satisfied, the
  honest endings are finish-then-done or cancel-with-reason, never done.
- **Nothing open survives silently.** Every open sub-task is finished, promoted to its own task
  with a parent link, or named as dropped in the Outcome.
- **The folder is the status.** Move the file to `done/YYYY/MM` or `cancelled/YYYY/MM` and set
  the `status` field to match. The folder wins on any disagreement.
- **Closing is terminal.** No reopen. A new task with a parent link is the only way back in.

## Where to go next

- Creating the resumption point in the first place: the create-task procedure in
  `[[Team-Knowledge/INDEX]]`.
- Taking ownership of a task before closing it: the claim-task procedure.
- Regenerating the index from folder state: the rebuild-task-index procedure.
- Writing the durable lesson: the write-journal procedure, owner of each
  `Team/<specialist>/journal/`.
- Recording the close in the record: the write-session-log procedure.
- Naming, slugs, and the `YYYY/MM` date-folder rule: `[[GL-001-naming]]`.
