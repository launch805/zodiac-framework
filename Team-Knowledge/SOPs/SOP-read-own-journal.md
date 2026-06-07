# SOP, Read Your Own Journal

Default owner: every specialist. There is no single owner here because every specialist runs
this on its own behalf, before it does any work. The journal you read is your own: the
durable lessons stored in `Team/<your-sign>-<role>/journal`. This procedure is how you load
those priors so you start a piece of work already knowing what past sessions learned the hard
way.

Read `[[AGENTS]]` before you start. The point of this SOP is simple: do not begin work cold.
The team's memory only pays off if you actually read it before you act, and the order you read
it in is what keeps the load fast and the relevant lessons on top.

## When this runs

- Leo hands you a piece of work, and before you touch it you load your priors.
- You are about to repeat a kind of task you have done before, and a past lesson might change
  how you do it.
- You hit a decision that feels familiar, and you want to check whether your journal already
  settled it.

Run it at the front of the work, not after. A lesson read once the work is done is a lesson
that came too late to help.

## The procedure

You load priors in a fixed order, from most certain to least certain. Each pass narrows on
what bears on the work in front of you. Stop reading deeper once you have what you need; this
is a load step, not a study session.

### 1. Read the task's pre-loaded journal links first

If you came to this work through a task, that task already names the journal entries that bear
on it in its `linked_journal_entries` array. Those links were chosen on purpose by whoever
opened the task, so they are the highest-signal priors you have. Read them first, before any
search of your own. They are the curated answer to "what did we already learn that applies
here," and they cost you nothing to find because the task did the finding.

### 2. Read your most recent entries

Next, read the newest entries in your journal, most recent first. Recency is a proxy for
relevance: your latest lessons reflect how you work now, and they often supersede older ones.
A handful of the most recent entries is usually enough to catch anything that changed lately.
If a recent entry supersedes an older one, the recent entry wins, and you do not need to chase
the older version down.

### 3. Tag-match against the work

Now match by tag. Look at the tags on the work in front of you, the task, the entity types
involved, the kind of operation, and pull the journal entries that carry the same tags. This
catches lessons that are not recent but are squarely on-topic. Tag-matching is cheap and
precise when your entries are tagged well, which is the reason the write side of this loop
insists on tags.

### 4. Topic-match as the last pass

Last, match by topic. Search the body text of your entries for the subject of the work, the
names, the concepts, the tool, whatever the task is actually about. This is the widest and
least certain pass, so it comes last and you lean on it only when the earlier passes did not
surface enough. It catches the lesson that was filed before you had a clean tag for it.

### 5. Treat an absence of priors as a signal

If all four passes come back empty, that absence is itself information. It means this is new
ground for you, and new ground is exactly where a fresh lesson is most likely to be worth
writing afterward. Do not paper over the gap or assume a missing lesson means there is nothing
to know. Note that you found no priors, work with more care because you are without a net, and
plan to write down whatever you learn so the next session is not in the same blind spot. An
empty read is the cue to make a good write.

### 6. Record which priors you carried into the task updates

When the work runs through a task, write into that task which journal entries you actually
loaded and used. This does two things. It tells the next session what was already considered,
so they do not re-derive a lesson you already applied. And it tightens the cross-reference web:
the entries that genuinely bore on this work get named in the task's `linked_journal_entries`,
so the next person who opens the task inherits the same curated priors you wished you had.
Recording the carry is what turns a one-time read into a standing shortcut.

## The read-everything anti-pattern

The naive version of this procedure is to read the whole journal, every entry, every time,
before every piece of work. That works fine while the journal is small. It stops working once
it grows. Past roughly fifty entries, reading everything on every task is slow, it buries the
few relevant lessons under many irrelevant ones, and it trains you to skim, which defeats the
point of having read at all.

The ordered passes above exist precisely to avoid this. Pre-loaded links, then recency, then
tags, then topic: each pass is a filter that puts the lessons most likely to matter on top and
lets you stop early. The discipline is to read in that order and stop when you have enough, not
to read exhaustively. If you find yourself reaching for the whole journal on a routine task,
that is the signal the ordered passes are being skipped.

When the journal does grow large, the fix is not to read more, it is to keep the journal lean
on the write side: supersede stale entries instead of stacking new ones beside them, and let
settled lessons graduate up into a procedure or guideline so they leave the journal entirely.
A well-kept journal stays readable in the four passes; a hoarded one forces the anti-pattern
back on you.

## Hard points

- **Read before you work, in order.** Pre-loaded task links, then recent entries, then
  tag-match, then topic-match. The order is the whole value; it puts the relevant lessons on
  top and lets you stop early.
- **An empty read is a signal, not a non-event.** No priors means new ground. Note the
  absence, work with more care, and plan to write the lesson you are about to learn.
- **Record the carry.** Name the priors you actually used in the task's
  `linked_journal_entries` and updates, so the next session inherits them instead of
  re-deriving them.
- **Do not read everything every time.** Past about fifty entries the read-everything habit
  buries the signal. Trust the ordered passes and stop when you have enough.

## Where to go next

- Writing the lesson after the work: `[[SOP-write-journal-entry]]`.
- How the three memory layers fit together: `[[AGENTS]]`.
- The task arrays that carry the pre-loaded links: `[[SOP-create-task]]`.
- Closing a task and lifting lessons into the journal: `[[SOP-close-task]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
