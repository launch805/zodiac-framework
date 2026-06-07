# SOP, Rebuild the Task Index

Default owner: Leo. Any specialist may run this, and most will, because it is the last step
of every procedure that touches a task.

This is how `tasks/INDEX.md` gets rebuilt from scratch in one fast pass over the task
folders. The index is never edited by hand and never patched in place. It is a rendered
cache: throw the old one away, read the folders, and write a fresh one. That way the index
can never drift away from what the folders actually hold, because the folders are the truth
and the index is only a picture of them.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. The drift rules near the end are
the part that matters most. They decide what wins when a task file and its folder disagree.

## When this runs

This procedure is the closing step of every task-touching procedure. It runs at the end of:

- create-task, after the new resumption file lands in `tasks/open/`.
- claim-task, after a task moves from `open/` into `in-progress/`.
- the block and unblock sub-procedures, after a `blocked_reason` is set or cleared.
- close-task, after a task moves into `done/YYYY/MM/` or `cancelled/YYYY/MM/`.

It can also be run on its own at any time to repair an index that looks stale, for example
when Leo's boot task-walk finds counts that do not match the folders. Running it twice in a
row is safe and changes nothing the second time, because the output depends only on folder
state.

## What the index is built from

The task folders are the only input. The shape is fixed:

- `tasks/open/` tasks waiting to be started.
- `tasks/in-progress/` tasks being worked, including blocked ones. There is no blocked
  folder. A blocked task stays in `in-progress/` and carries a `blocked_reason` in its front
  matter.
- `tasks/done/YYYY/MM/` completed tasks, nested by the month they closed.
- `tasks/cancelled/YYYY/MM/` cancelled tasks, nested by the month they were cancelled.

Each task file carries front matter with at least an `id` (the slug `tsk-YYYY-MM-DD-NNN`), a
`title`, a `status`, a `priority`, an `assignee`, and the six `linked_*` arrays. The folder a
file sits in is its real status. The `status` field is a label that should agree with the
folder but sometimes will not. The drift rules below settle that.

## The procedure

### 1. Read the folders in one pass

Walk all four task folders once and load every task file's front matter into memory. Do not
write anything yet. Read open, in-progress, done, and cancelled in a single sweep so the
whole picture is in hand before any grouping starts. A fast pass means metadata only: you do
not need the body of each task, just its front matter and which folder it came from.

### 2. Settle drift while you read

For every file, reconcile two things before you trust it. These are the drift rules, and the
folder is the authority on status while the `id` is the authority on identity.

- **The folder wins over the `status` field.** If a file sits in `in-progress/` but its
  front matter still says `status: open`, the task is in progress. Correct the `status` field
  in the file to match the folder, then use the corrected value. The folder is physical fact;
  the field is a label that fell behind. Never move the file to match a stale label. Move the
  label to match the file.
- **The `id` is authoritative for identity.** Group, sort, and de-duplicate by `id`, not by
  filename or title. If two files claim the same `id`, that is a collision the procedure
  cannot resolve on its own. Stop, leave both files in place, and flag it to the owner. Never
  silently drop one. A duplicate `id` is a real problem upstream, not something to paper over
  in the index.
- A file with no `id`, or an `id` that does not match the `tsk-YYYY-MM-DD-NNN` pattern, is
  also flagged rather than guessed at. Build the index from the files that are clean and list
  the broken ones in a small notice at the bottom so nothing is hidden.

Hold the corrected records in memory. The fixes to individual task files are written back as
you go; the index itself is written once, at the end.

### 3. Group by status

Sort the in-memory records into their groups from the folder each came from: open,
in-progress (split into plain in-progress and blocked, by whether a `blocked_reason` is
present), done, and cancelled. This grouping drives every section below.

### 4. Render the sections

Build the index body as these sections, in this order. Each is a quick scan, not a dump.

- **Summary.** A short count line at the top: how many open, how many in progress, how many
  of those are blocked, how many closed this month. This is what Leo reads first on boot, so
  it goes first.
- **Open by priority.** The open tasks, highest priority first, then by `id` within a
  priority so the order is stable run to run. Each row links the task by its `id` slug and
  shows its title and assignee.
- **In progress, blocked called out.** The in-progress tasks, with blocked ones marked and
  their `blocked_reason` shown inline so a reader sees at a glance what is stuck and why.
  Blocked tasks are not hidden in a separate place; they live here with a flag.
- **By assignee.** The active tasks (open and in-progress) regrouped under each specialist,
  so any specialist can find their own work in one look. A task with no assignee lands under
  an unassigned heading rather than being dropped.
- **Recently closed.** The most recent done and cancelled tasks, newest first, drawn from the
  current and prior month folders. This is a short tail, not the whole archive. Older closed
  tasks live in their month folders and are reached through them, not relisted here.

Sort every list by a fixed key (priority then `id`, or date then `id`) so two runs over the
same folders produce byte-for-byte the same file. A stable sort is what makes this safe to
run on every task touch without churning the index.

### 5. Write atomically and validate

Write the whole index to a temporary file first, then move it over `tasks/INDEX.md` in one
step. Never write the index in place line by line. A half-written index is worse than a stale
one, and the atomic move means a reader either sees the old complete index or the new
complete index, never a torn one.

After the move, validate the result before you call it done:

- Every group count in the summary matches the number of rows rendered in that group.
- Every task link points at an `id` that was actually read from a folder, with no dangling
  links and no real task left off.
- The file parses as clean Markdown and the wikilinks are well formed.

If validation fails, the rebuild did not happen. Keep the previous index, report what failed,
and do not leave a broken index behind.

## Hard points

- **The folder wins over the status field.** Physical location is the real status. A stale
  `status` field is corrected in the file to match the folder, never the other way around.
- **The `id` is authoritative.** Group and de-duplicate by `id`. Two files with one `id` is a
  collision that stops the run and goes to the owner. Never silently drop a task.
- **Never edit the index by hand.** It is a rendered cache. Rebuild it from folder state,
  write it atomically, and validate. A hand-patched index is a drift waiting to happen.
- **Run it every time.** This is the last step of create, claim, block, unblock, and close.
  An index that is not rebuilt after a task moves is already wrong.

## Where to go next

- The task system's place in the catalog: `[[Team-Knowledge/INDEX]]`.
- Naming and the `tsk-YYYY-MM-DD-NNN` slug pattern: `[[GL-001-naming]]`.
- Front-matter rules and the six `linked_*` arrays: `[[GL-002-frontmatter]]`.
- Leo's boot task-walk, the main reader of this index: `[[AGENTS]]`.
