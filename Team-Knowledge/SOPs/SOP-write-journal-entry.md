# SOP, Write a Journal Entry

Default owner: every specialist, for its own journal. There is no single owner here. Each
specialist writes the lessons it earns into its own `Team/<agent>/journal/`, and no
specialist writes into another's.

This is how a specialist turns one hard-won lesson into a durable entry that future
sessions will read before they work. A journal entry is not a diary of what happened that
day. The session log already holds the play-by-play. A journal entry is the distilled rule
the specialist pulled out of that work and wants its future self to follow. Write few, write
them well, and keep each one true over time.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. Journals are agent-scoped on
purpose, and that boundary is one of the hard points below.

## When this runs

- A specialist finishes a piece of work and notices a lesson worth carrying forward: a trap
  it fell into, a method that worked, a constraint it did not see coming.
- A task closes and its Outcome contains a lesson that belongs to the specialist who did the
  work, not just to that one task.
- The owner says something that hardens a specialist's standing practice ("always check the
  source date first").

Most sessions do not produce a journal entry. That is correct. The journal is for lessons
that survive, not for everything that occurs. If you are unsure whether something qualifies,
the test in the next section decides it.

## The three-months-from-now test

Before you write anything, ask one question: three months from now, starting a fresh
session with no memory of today, would the specialist do its job better for having read this
entry?

- If yes, it is worth keeping. Write it.
- If it is only true today, or only for this one file, or you already know it by heart, it
  is not a journal entry. Let it stay in the session log and move on.

This test is the whole gate. It keeps the journal short enough to actually read before work,
which is the only reason the journal exists. A journal nobody reads because it is bloated is
worse than no journal at all.

## The procedure

### 1. Confirm the lesson belongs in a journal

Run the three-months-from-now test. If it passes, confirm the lesson is agent-scoped: it is
a lesson for this one specialist's craft, not a standing rule for the whole team. A
team-wide rule does not go in a journal. It graduates toward a guideline instead (see the
note on scope below). The journal is the place for one specialist's private practice.

### 2. Check for an existing entry on the same topic

Read the specialist's own journal first (load priors before writing). If an entry already
covers this topic, you are probably looking at a supersede, not a new file. Decide now:
brand-new lesson means a new entry; a changed or corrected version of an existing lesson
means you supersede the old one in step 5. Never silently overwrite a prior entry.

### 3. Write the front matter

Start the file with a YAML front-matter block, snake_case keys, following `[[GL-002-frontmatter]]`.
A journal entry carries:

- `type` set to `journal-entry`.
- `topic`: a short slug naming what the lesson is about, so topic-match retrieval can find it.
- `status`: either `durable` (this lesson is current) or `superseded` (a newer entry has
  replaced it). New entries start `durable`.
- `links`: the cross-references that anchor the entry. Point back to the `session-logs`
  entry where the lesson surfaced, the `tasks` it came out of, and any `related` journal
  entries (including the one this supersedes, or the one that supersedes this).

Keep the keys minimal and typed. Do not invent stray keys. Foreign-key links store the
slug, not the title.

### 4. Write the body

The body is four headings, in this order. Keep it tight. A long entry is a sign the lesson
is not distilled yet.

- **What I learned.** The lesson in one or two plain sentences. Lead with the rule, not the
  story. "Check a source's publication date before quoting a figure" beats three paragraphs
  about the day you quoted a stale number.
- **When this applies.** The exact situation that should trigger this lesson next time. Be
  concrete about the conditions, so a future session knows when to reach for it.
- **When this does NOT apply.** The boundary. Every real lesson has an edge where it stops
  being true. Naming the edge keeps the specialist from over-applying the rule and is often
  the most useful line in the entry.
- **Evidence.** What makes this trustworthy: the task, the session, the moment it was proven.
  Link to the source. A lesson with no evidence is an opinion, and opinions do not earn a
  permanent place in the journal.

### 5. Supersede rather than edit

When a lesson changes, do not rewrite the old entry in place. Write a new entry with the
corrected lesson, set the old entry's `status` to `superseded`, and link the two together:
the old one points forward to its replacement, the new one points back to what it replaced.
This keeps the history readable. A future session can see not just the current rule but how
the specialist's thinking moved, which is itself a lesson. Editing erases that trail and
risks a silent overwrite, which the team does not do.

The only thing you change on the old file is its `status` and the forward link. Leave its
body intact as the record of what was once believed.

### 6. Name the file

Follow `[[GL-001-naming]]`: a lowercase, hyphenated slug, with the ISO `YYYY-MM-DD` date
prefix since journal entries are dated. The slug describes the lesson, not the day. Place
the file in the specialist's own `Team/<agent>/journal/`.

## Agent-scoped, not team-scoped

This is the line that keeps the system coherent. A journal entry is one specialist's lesson
about its own craft, kept in its own folder, read by that specialist before it works. A
guideline is a standing rule that everyone on the team reads and obeys. The two are not
interchangeable.

- If the lesson is "how I, this specialist, do this part of my job better," it is a journal
  entry.
- If the lesson is "this is now a rule the whole team follows," it does not stop at the
  journal. It graduates upward toward a guideline, the same way durable lessons climb from
  session log to journal to standing rule.

Do not put a team rule in a journal, where eleven other specialists will never see it. Do
not clutter a guideline with one specialist's private craft notes. Keep the boundary clean.

## Hard points

- **The three-months-from-now test is the gate.** If a fresh future session would not work
  better for reading it, it is not a journal entry. Most work produces none. That is correct.
- **Supersede, never edit.** A changed lesson means a new entry and a `superseded` flag on
  the old one, with the two linked. The journal keeps its history; nothing is overwritten in
  place.
- **Journals are agent-scoped.** A specialist writes only into its own journal, and only its
  own lessons. Team-wide rules belong in a guideline, never buried in one specialist's folder.

## Where to go next

- Loading priors before you work: read your own journal first (recent, tag-match, topic-match).
- The record a lesson is lifted from: the close-task and write-session-log procedures.
- Front-matter keys and typing in full: `[[GL-002-frontmatter]]`.
- Naming and dated-file rules: `[[GL-001-naming]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
