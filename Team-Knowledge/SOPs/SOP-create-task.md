# SOP, Create a Task

Default owner: Leo. Any specialist may run this, but tasks are how Leo keeps the record of
work that outlives a single turn, so it is his by default.

A task is a resumption point. When a piece of work will span more than one turn, or might be
picked up by a later session, you write it down as a task file before you start. The file
holds everything the next session needs to walk straight back in: what the work is, where it
stands, and every procedure, note, and log it touches. Tasks are the thread that lets any
session continue exactly where the last one stopped.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. Two of the hard points below
exist because skipping them quietly breaks the cross-reference web that the whole memory
system rests on.

## When this runs

- Leo briefs a specialist on work that will cross more than one turn, and opens a task first
  so the work survives the session boundary.
- The owner says to hold a piece of work for later, or to track something in flight.
- A session is closing with work still unfinished, and that work needs a clean handle for the
  next session to grab.

Not every request needs a task. Work that starts and finishes inside a single turn does not
get a file. Hold a task open only when there is genuinely something to resume.

## The procedure

### 1. Run a dedupe check first

Before you write anything, look for a task that already covers this work. Read
`[[tasks/INDEX]]` for a fast scan of the open and in-progress lists, and if there is any
doubt, grep the `tasks/open` and `tasks/in-progress` folders for the title words. If a live
task already owns this work, stop here and add to it instead of creating a second one. Two
tasks for one piece of work is the failure this step exists to prevent. A duplicate splits
the record and the next session will resume from the wrong half.

### 2. Generate the task id

The id has the form `tsk-YYYY-MM-DD-NNN`. The date is today, ISO format. `NNN` is a
three-digit sequence number for tasks created on that date, starting at `001` and counting
up, with no skips. To find the next number, look at the existing ids for today's date across
all the task folders and add one. The id is the task's permanent name. It does not change
when the task moves between folders or when its status changes. Everything else in the
cross-reference web points back to this id.

### 3. Slug the title

Take the task's plain-language title and turn it into a slug following `[[GL-001-naming]]`:
lowercase, hyphenated, ASCII, no forbidden characters. "Clean up the People folder tags"
becomes `clean-up-the-people-folder-tags`. The filename joins the id and the slug, so the
file lands as `tsk-YYYY-MM-DD-NNN-clean-up-the-people-folder-tags.md`. The id keeps the file
sortable and unique; the slug keeps it readable at a glance.

### 4. Place the file in tasks/open

Write the task file into `tasks/open`, started from `[[tasks/_template]]`. Fill the front
matter: the id, the title, the status (`open`), today's date, the owning specialist, and any
priority. A new task is always born in `open`. It only moves to `in-progress` later, when a
specialist claims it, and that is a separate procedure. Front matter holds the structured
fields; the body holds the prose.

### 5. Walk all six linked_* arrays

Every task carries six cross-reference arrays in its front matter:

- `linked_sops`
- `linked_workstreams`
- `linked_guidelines`
- `linked_personal`
- `linked_session_logs`
- `linked_journal_entries`

Walk all six, every time. For each array, ask what this task touches in that category and
list the slugs that belong there. `linked_sops` names the procedures the work follows.
`linked_workstreams` names any multi-specialist flow it sits inside. `linked_guidelines`
names the standing rules that govern it. `linked_personal` names the owner's own notes the
work concerns: the projects, areas, resources, people, or organizations involved.
`linked_session_logs` names the logs where this work was discussed or set in motion.
`linked_journal_entries` names the specialist lessons that bear on it.

An empty array is allowed. Not every task touches every category, and an honest empty list is
correct. What is never allowed is skipping the walk. Leaving an array out because you assumed
it was empty is how real links get dropped. Visit all six, decide each one on purpose, and
write the array even when the answer is none.

### 6. Mirror the links in the body

The arrays make the links machine-readable. The body makes them human-readable. In the task
body, write the same cross-references as `wikilinks` woven into the prose, so a person
reading the file sees what it connects to without parsing front matter. The body and the
arrays agree: anything in an array shows up as a wikilink in the body, and the body adds no
links the arrays do not also carry. This is what makes the cross-reference web bidirectional
and readable at the same time.

### 7. Rebuild the index

Regenerate `[[tasks/INDEX]]` from the current state of the task folders. The index is a
rendered cache of what lives in `open`, `in-progress`, `done`, and `cancelled`, and a new
task does not exist for routing until the index shows it. Rebuild from the folders, not from
memory: the folder a file sits in wins over any status field inside it, and the id is the
authority on identity.

### 8. Report

Tell the owner the task is created. Give the id, the title, the folder it landed in, and the
links it carries. A task that nobody knows was opened is a task that will be opened a second
time. The report closes the loop and feeds the next session's boot task-walk.

## Hard points

- **Dedupe before you create.** Step 1 runs every time, before any file is written. One piece
  of work gets one task. A duplicate splits the record.
- **Walk all six arrays, never skip one.** An empty array is fine; an absent array is a
  dropped link. Decide each of the six on purpose.
- **The id is permanent.** `tsk-YYYY-MM-DD-NNN` never changes once assigned. The file can move
  folders and change status, but its id is its identity for the life of the cross-reference
  web.
- **The body mirrors the arrays.** Front-matter links and body wikilinks say the same thing.
  Neither carries a link the other lacks.

## Where to go next

- Naming and slug rules in full: `[[GL-001-naming]]`.
- The front-matter field rules: `[[GL-002-frontmatter]]`.
- Claiming a task once it exists: `[[SOP-claim-task]]`.
- Closing a task when the work is done: `[[SOP-close-task]]`.
- Rebuilding the index on its own: `[[SOP-rebuild-task-index]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
