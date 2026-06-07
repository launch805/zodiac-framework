# SOP, Write a Session Log

Default owner: Leo. Keeping the record is one of Leo's three standing jobs, so the session
log is his by default. Any specialist may write one when it is the one closing the work, but
the format and the cross-wiring below do not change with the author.

A session log is the play-by-play of a working session, written as the session closes. It is
not a distilled lesson (that is a journal entry) and it is not a resumption point (that is a
task). It is the chronological record of what happened, in order, so a later session can read
back exactly how the work moved and why. The session log is the bottom layer of how the team
remembers: raw events first, lessons graduate up from here later.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. The timestamp rule and the
cross-wiring rule below are where most logs go wrong, so give them a careful pass.

## When this runs

Session logs come in four kinds, and the trigger that opens one tells you which kind it is.

- **Close-session.** The owner says they are done, wrapping up, or finished for today. This is
  the full record of the whole session, written once at the end.
- **Mid-session-insight.** Something worth keeping surfaces in the middle of the work, before
  the session closes. You capture it now rather than risk losing it at the end.
- **Realignment.** The direction changes. The owner says to scratch that, change plans, or go
  a different way. You log the turn so the next session understands why the work bends where
  it does.
- **Proactive.** The owner says to remember this, keep it in mind, or save it. You write it
  down on the spot.

When in doubt, over-capture. A short log that turns out to be redundant costs little. A lost
turn of context costs the next session a re-derivation. The four kinds share one format; only
the entry type and the depth differ.

## The procedure

### 1. Place the file under session-logs/YYYY/MM

Session logs nest by month, not flat. The file goes in `session-logs/YYYY/MM/`, where the
year and month are the current date in the owner's local terms for foldering. If the month
folder does not exist yet, create it. The writing specialist creates the missing month, the
same rule that governs the journal and the image bucket. Never flatten a log into the year
folder or the `session-logs` root.

### 2. Build the filename with an END timestamp in UTC

The filename leads with the moment the session closed, not the moment it opened. Use the END
timestamp, recorded in UTC so logs from any device or timezone sort into one true order. The
pattern is:

```
YYYY-MM-DDTHHMMSSZ-<agent>-<slug>.md
```

- `YYYY-MM-DDTHHMMSSZ` is the UTC end time. The trailing `Z` marks it as UTC and is not
  optional. Use it literally so anyone reading the name knows the time is zoned, not local.
- `<agent>` is the lowercase name of the specialist who wrote the log. For a normal close that
  is `leo`. When a specialist closes its own piece of work, use that specialist's name.
- `<slug>` is a short lowercase hyphenated slug naming what the session was about, derived per
  `[[GL-001-naming]]`.

A finished name reads like `2026-06-07T204113Z-leo-people-folder-tag-cleanup.md`. The UTC end
time first is what makes the whole `session-logs` tree sort chronologically by close time,
which is the order a later session wants to read it in.

### 3. Write the front matter

Start the file with a YAML front-matter block, snake_case keys, typed, following
`[[GL-002-frontmatter]]`. A session log carries:

- `type` set to `session-log`.
- `entry_type`: one of `close-session`, `mid-session-insight`, `realignment`, or `proactive`,
  matching the trigger from the "When this runs" section.
- `date`: the session's close date in ISO `YYYY-MM-DD`.
- `ended_utc`: the full UTC end timestamp, the same instant the filename carries.
- `agent`: the slug of the specialist who wrote the log.
- `linked_tasks`: the slugs of every task this session touched, opened, advanced, or closed.
- `linked_journal_entries`: the slugs of any journal entries written during the session or
  that the session's work bears on.

Keep the keys minimal and typed. Foreign-key fields store the slug, not the title. Do not
invent stray keys. The two link arrays are the front-matter half of the cross-wiring; step 6
makes them whole.

### 4. Write the body as a chronological record

The body is the session in order, top to bottom. The recommended sections, in this sequence:

- **Summary.** Two or three plain sentences on what the session was and where it ended. A
  future reader decides from this whether to read further, so lead with the outcome.
- **What happened.** The chronological account. Walk the session in the order it occurred:
  what the owner asked, who Leo routed it to, what each specialist did, what they found, what
  was decided. This is the heart of the log. Keep it factual and in sequence; the lesson-making
  belongs in the journal, not here.
- **Decisions.** Any choice the session settled that a later session should not relitigate.
  State the decision and the reason in one line each.
- **Changes of direction.** If the session realigned, record the turn: what the plan was, what
  it became, and why. For a `realignment` entry this is the core of the log.
- **Open threads.** What is left unfinished, and the task that now carries each loose end. Every
  open thread should point at a task by slug, so the next session's boot task-walk picks it up.
- **Links.** The cross-references woven as `wikilinks`: the tasks, the journal entries, the
  prior session log this one continues from, and any owner notes the work concerned.

Not every section is needed in every log. A `proactive` capture might be three lines under
Summary and a single link. A full close-session log earns all six. Use the sections that carry
real content and drop the empty ones, but keep the order.

### 5. Chain to the previous log

A session log does not stand alone. Link it back to the session log that came before it, so the
record reads as one continuous thread rather than a pile of disconnected days. Point this log's
Links section, and a `related` link in front matter where you use one, at the prior log's slug.
The chain is what lets a later session walk backward through the team's history in order.

### 6. Cross-wire task, log, and journal symmetrically

This is the step that keeps the memory web bidirectional, and it is the one most often half-done.
Every link between a task, a session log, and a journal entry is written from both ends.

- If this log names a task in `linked_tasks`, that task's `linked_session_logs` array names this
  log back. Open the task and add this log's slug if it is missing.
- If this log names a journal entry in `linked_journal_entries`, that journal entry's `links`
  point back at this log.
- If the work advanced or closed a task, the task points here and this log points there. Neither
  side carries a link the other lacks.

A one-directional link is a half-built bridge. The next session that walks from the task will not
find the log, or the session that walks from the log will not find the task. Write both ends every
time, the same way the create-task procedure walks all six of its arrays on purpose. When you
finish, the task, the log, and any journal entry all reference each other, and a reader entering
from any one of the three can reach the other two.

### 7. Note any lessons for graduation

The session log is where durable lessons are born, but it is not where they live. If the session
produced a lesson worth carrying forward, write the session log now and flag the lesson for the
write-journal-entry procedure. Raw events stay in the log; the distilled rule graduates up into a
journal entry, and from there, if it becomes a team-wide rule, toward a guideline. Do not try to
make the log itself into a lesson store. Its job is the chronological record; graduation is a
separate, deliberate move.

## Plain voice, no em dashes

Write the log the way the whole team writes everything: plain and direct. No em dashes and no en
dashes anywhere. Use periods, commas, and parentheses to carry the structure. No filler, no
throat-clearing, no narrating the obvious. A session log is read fast by a future session that
wants the facts in order, so give it the facts in order and nothing else. This is the same plain
voice the operating contract requires of every file the team writes; the session log does not get
an exception for being informal.

## Hard points

- **The END timestamp is UTC.** The filename leads with the close time in UTC with a literal `Z`,
  so every log across every device sorts into one true chronological order. Local time in the
  filename breaks that order silently.
- **Logs nest by month.** The file lives in `session-logs/YYYY/MM/`, never flat, and the writer
  creates the month folder if it is missing.
- **Cross-wiring is symmetric.** Every link to a task or a journal entry is written from both
  ends. A one-way link is a dropped link the moment someone walks it backward.
- **The log is events, not lessons.** Chronological record here; distilled rules graduate to the
  journal. Keep the two jobs separate.

## Where to go next

- The task this log links to, and how its arrays are built: `[[SOP-create-task]]`.
- Closing a task, which often pairs with a close-session log: `[[SOP-close-task]]`.
- Turning a logged event into a durable lesson: `[[SOP-write-journal-entry]]`.
- Naming, dated-file, and UTC-timestamp rules in full: `[[GL-001-naming]]`.
- Front-matter keys and typing in full: `[[GL-002-frontmatter]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
