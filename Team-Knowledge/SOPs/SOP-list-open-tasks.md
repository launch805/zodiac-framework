# SOP, List Open Tasks

Default owner: Leo. Any specialist may run this. Leo runs it at the start of every session,
which is why it lives close to him, but a specialist who wants to see only their own open
work runs the same procedure with a narrower lens.

This is how the team answers one question fast and correctly: what work is still open, and
what should be picked up first. It reads the tasks system described in `[[AGENTS]]` and
turns a folder full of resumption points into a short, ordered picture of where things
stand. There are two ways to run it. A fast path that trusts the index, and an authoritative
path that trusts the folders. Both are below, and the rule for when to use each is below
too.

Read `[[GL-001-naming]]` before you lean on task ids and slugs, since the triage logic
depends on them being well formed.

## What this reads

The tasks system lives at `Team-Knowledge/tasks/` and is laid out as folders, not a
database:

- `tasks/open/` work that exists but has not been claimed.
- `tasks/in-progress/` work a specialist has claimed. Blocked tasks stay here too, marked
  with a `blocked_reason`. There is no separate blocked folder.
- `tasks/done/YYYY/MM/` and `tasks/cancelled/YYYY/MM/` closed work, kept for the record.
- `tasks/INDEX.md` a rendered cache of the open and in-progress state, rebuilt by the
  rebuild-task-index procedure.

Every task file carries front matter: an `id` of the form `tsk-YYYY-MM-DD-NNN`, a `status`,
a `priority`, a `created` date, an `updated` date, an optional `blocked_reason`, and the six
`linked_*` arrays that tie it to procedures, workstreams, guidelines, personal notes,
session logs, and journal entries. Listing open work means reading those fields and
presenting them in priority order.

## The two paths

### Fast path: read the index

When `tasks/INDEX.md` exists and looks current, read it and present from it. This is the
default for a normal session boot. The index is already an ordered cache of the open and
in-progress tasks, so reading it once gives the whole picture without walking the tree. Use
this path when you trust that the last person to touch tasks rebuilt the index, which the
close-task and create-task procedures both do.

The index can be wrong in exactly one way that matters: it is a cache, and a cache can fall
behind the folders. If anything below is true, do not trust it, and switch to the
authoritative path:

- The `updated` stamp at the top of `INDEX.md` is older than the newest task file's
  `updated` field.
- A task is referenced in the index but its file is not where the index says it is.
- You just moved task files by hand, or a sync client may have moved them.
- The counts in the index do not match what a quick folder glance suggests.

### Authoritative path: grep the folders

When the index is stale, missing, or suspect, ignore it and read the folders directly. The
folders are the source of truth. The status in a task's front matter is only a hint. Where
the file physically sits wins. A file in `tasks/in-progress/` is in progress even if its
front matter still says `open`, and the rebuild-task-index procedure exists to reconcile
exactly that kind of drift.

To run the authoritative path:

1. List every `.md` file under `tasks/open/` and `tasks/in-progress/`, ignoring
   `_template.md`.
2. Read the front matter of each: `id`, `status`, `priority`, `created`, `updated`,
   `blocked_reason`.
3. Derive the true status from the folder, not the field. Open folder means open.
   In-progress folder means in progress, and a present `blocked_reason` means blocked.
4. Sort by priority, then by `updated` oldest first so the most neglected work rises.
5. Present the same shape the fast path would have presented.

The authoritative path is slower because it opens every file, but it cannot lie. When the
two paths disagree, the authoritative path is right, and the next step is to run
rebuild-task-index so the cache matches reality again.

## Leo's boot routine

At the start of a session Leo runs this procedure and opens with a short, calm note on where
things stand. The greeting is not a data dump. It is three callouts and two triage flags,
and nothing the owner does not need.

The three callouts, in this order:

1. **Top priority.** The highest-priority open task or two. This is what the owner would
   most likely want picked up first if they say "let's get going."
2. **Active in progress.** Anything currently in `tasks/in-progress/` that is not blocked.
   This is work already claimed and mid-flight, so the owner knows what is live.
3. **Blocked.** Any in-progress task carrying a `blocked_reason`. State the task and the
   reason in one line each. Blocked work is invisible unless it is named, and named blockers
   are the ones that get cleared.

Then two triage flags, surfaced only when they apply:

- **Stale.** An open task whose `updated` date is more than 7 days ago. Stale open work is
  usually a task that was created and then forgotten. Flag it so the owner can decide to
  pick it up, reprioritize it, or cancel it. Do not cancel it automatically. Leo surfaces,
  the owner decides.
- **Long blocked.** An in-progress task that has carried its `blocked_reason` for more than
  3 days. A blocker that has sat for three days is usually a blocker nobody is actually
  working to clear. Flag it by name so the owner can unblock it, hand it off, or drop it.

Compute the windows against today's date, not against the session's start guess. The
thresholds are deliberately different: open work gets a week of grace because it was never
claimed, but a claimed-and-blocked task gets only three days because someone already
committed to it and a stalled commitment costs more.

Keep the whole greeting short. If nothing is stale and nothing is long blocked, say so in a
few words and move on. The point of the routine is to start the session oriented, not to
read the owner a ledger.

## Other specialist: find my tasks

Any specialist other than Leo can run this procedure to see only their own open work, which
is the normal thing to do before starting a shift. The shape is the same, with one filter
added.

1. Run the fast path or the authoritative path as above to get the open and in-progress
   set.
2. Filter to tasks owned by or assigned to the running specialist. The owning specialist is
   carried in the task front matter, so match on that field.
3. Within that filtered set, apply the same priority sort and the same stale and long-blocked
   triage. A specialist's own stale and blocked work is exactly what they should see first.
4. Present only that specialist's slice. The rest of the team's open work is not this
   specialist's concern for this view, so leave it out.

A specialist reads its own journal before working anyway, and this find-my-tasks view sits
right next to that habit: read what I learned last time, then read what I left open last
time, then start.

## Hard points

- **Folder beats field.** On the authoritative path, the folder a task sits in is its real
  status. Never trust a `status` field over the file's location.
- **The index is a cache, not the truth.** Use it for speed when it is fresh, but the moment
  it disagrees with the folders, the folders win, and rebuild-task-index is the fix.
- **Surface, never auto-resolve.** Stale and long-blocked items are flagged for the owner,
  not cancelled or reassigned on their own. Leo triages and reports. The owner decides.
- **Different clocks on purpose.** Stale open is 7 days, long blocked is 3 days. Do not
  collapse them into one threshold.

## Where to go next

- Rebuild the cache after a disagreement: the rebuild-task-index procedure.
- Claim a task you found open: the claim-task procedure, which does the open-to-in-progress
  move.
- Close something that is finished or no longer needed: the close-task procedure.
- The wider catalog: `[[Team-Knowledge/INDEX]]`.
- Naming rules for task ids and slugs: `[[GL-001-naming]]`.
