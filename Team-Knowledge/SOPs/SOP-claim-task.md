# SOP, Claim, Block, and Unblock a Task

Default owner: any specialist. A task is claimed by whoever is about to work it, so this
procedure has no single home. Leo runs it when he picks up work directly, and each
specialist runs it when Leo hands them a task to carry.

A task file is a resumption point. Claiming one is how a specialist says, out loud and on
disk, "I have this now." The signal has to be unambiguous, because a task that two
specialists both think they own is worse than a task nobody has touched. This procedure
keeps the ownership signal clean, handles the case where work stalls on something outside
the specialist's control, and brings a stalled task back to life when the wait is over.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. Read the matching create-task
procedure if you are unsure how the task file is shaped.

## When this runs

- A specialist is about to begin work that an open task already describes.
- Work on an in-progress task hits a dependency it cannot clear itself (waiting on the
  owner, on an external service, on another task to finish) and needs to be parked
  without losing its place.
- A parked task's blocker clears and the work can resume.
- A task needs to change hands from one specialist to another.

If there is no task file yet, this is the wrong procedure. Create the task first, then
come back here to claim it.

## The folders

Tasks live in `tasks/` under a small set of state folders:

- `tasks/open/` claimed by nobody, ready to be picked up.
- `tasks/in-progress/` claimed and being worked.
- `tasks/done/YYYY/MM/` finished.
- `tasks/cancelled/YYYY/MM/` abandoned.

There is no blocked folder, and you never make one. A blocked task is still in progress,
it is just waiting. It stays in `tasks/in-progress/` and carries its blocker in the front
matter. The folder a task sits in is the truth about its state; the `status` field
mirrors the folder, never the other way around.

## Claim a task

### 1. Pre-flight read of the cross-references

Before you move anything, open the task file and read it in full. Then walk its six
`linked_*` arrays and open what they point at:

- `linked_sops` the procedures this task runs under.
- `linked_workstreams` the larger flows it sits inside.
- `linked_guidelines` the standing rules that bind it.
- `linked_personal` the owner's notes, projects, areas, or resources it touches.
- `linked_session_logs` the sessions that shaped it.
- `linked_journal_entries` the lessons earned on work like this.

This read is not optional and it is not a skim. A task is a resumption point precisely
because the context lives in these links, not in the task body. Specialists who skip the
pre-flight redo decisions that were already made and settled. Read your own journal here
too; the absence of a relevant lesson is itself worth noting.

If the read changes your understanding of the work (the task is already covered, the
scope is wrong, a linked guideline forbids the approach), stop and raise it before
claiming. Claiming a task you should not work is its own kind of mess.

### 2. Move the file open to in-progress

Move the task file from `tasks/open/` to `tasks/in-progress/`. Use a tracked move so the
relocation is a single atomic act:

```
git mv tasks/open/tsk-2026-06-07-014.md tasks/in-progress/tsk-2026-06-07-014.md
```

The move is the ownership signal. The instant the file lands in `tasks/in-progress/`, the
task is yours and no other specialist will claim it. This is why the move is one
operation and not a copy-then-delete: there is never a window where the task exists in two
places or in none.

### 3. Stamp the front matter

Set `status: in-progress` so the field agrees with the folder. Set `owner` to your
specialist name. Leave the rest of the front matter as it is. You are recording who holds
the task and what state it is in, nothing more.

### 4. Rebuild the index

Regenerate `tasks/INDEX.md` so the index reflects the move. Follow
`[[SOP-rebuild-task-index]]`: the index is a cache, the folders are the source, and the
folder wins on any disagreement.

## Block a task

A block is for work that cannot proceed until something outside your control changes.
Waiting on the owner to answer a question, on an external service to come back, on another
task to land first. A block is not "this is hard" and it is not "I will get to it later."
Those are still in-progress work. A block names a concrete, external condition.

### 1. Edit the front matter in place

The task does not move. It stays in `tasks/in-progress/`, because a blocked task is still
a claimed, live piece of work that is simply waiting. Edit the front matter where it sits:

- Set `blocked: true`.
- Write `blocked_reason` as one plain sentence naming the concrete condition that must
  change. Not "waiting." Name the thing: "waiting on the owner to confirm the target
  folder for the import" or "waiting on the API key in `WS-002` import to be provisioned."
- Set `blocked_unblock_when` to the specific event that lifts the block, so anyone reading
  later knows exactly what to watch for.

Leave `status: in-progress` and leave `owner` as it is. The task keeps its owner while it
waits; a block does not release the claim.

### 2. Note it where it will be seen

If the blocker is something the owner can clear, surface it so it is not buried in a file
nobody is looking at. Leo lifts blocked tasks in his session-boot task-walk, so a clean
`blocked_reason` is what makes the block visible at the next start. If the wait is on
another task, link that task in `linked_personal` or in the body so the dependency is
traceable from both ends.

### 3. Rebuild the index

Regenerate `tasks/INDEX.md` per `[[SOP-rebuild-task-index]]`. The index marks the task as
blocked from its front matter while it stays in the in-progress folder. There is no folder
move on a block, so the only thing that changes in the index is the blocked marker and the
reason.

## Unblock a task

### 1. Confirm the condition actually cleared

Reread `blocked_unblock_when` and check that the named event has happened. Do not unblock
on a guess. If the block was "waiting on the owner to confirm the target folder," the
owner has to have confirmed it. Unblocking a task whose blocker is still live just sends
the work straight back into the same wall.

### 2. Clear the front matter

Edit the front matter in place:

- Set `blocked: false`.
- Clear `blocked_reason` and `blocked_unblock_when`, or move them into the body as a short
  note of what the wait was, if the history is worth keeping.

The task was never anywhere but `tasks/in-progress/`, so there is nothing to move. It was
in progress the whole time; now it is in progress and unblocked.

### 3. Rebuild the index

Regenerate `tasks/INDEX.md` per `[[SOP-rebuild-task-index]]` so the blocked marker drops.

## Reassign a task

When a task needs to change hands:

1. If the task is in `tasks/open/`, it has no owner yet, so reassignment is just a normal
   claim by the new specialist. There is nothing to hand over.
2. If the task is in `tasks/in-progress/`, change the `owner` field to the new
   specialist. The file does not move between state folders; reassignment is a change of
   owner, not a change of state. A blocked task keeps its `blocked` fields through the
   handoff so the new owner inherits the wait intact.
3. Make sure the new owner runs the pre-flight read in their own right. Inherited context
   is not read context. The new owner walks the `linked_*` arrays and their own journal
   before touching the work, the same as any fresh claim.
4. Rebuild the index per `[[SOP-rebuild-task-index]]` so the owner change is reflected.

## Hard points

- **The move is the claim.** Use one tracked move to go open to in-progress. Never copy
  then delete, and never edit `status` to fake a claim while the file sits in `open/`. The
  folder is the truth.
- **There is no blocked folder.** A blocked task stays in `tasks/in-progress/` with its
  blocker in the front matter. If you ever feel the urge to make a `tasks/blocked/`
  folder, stop. The state lives in the field, not in a new directory.
- **A block names a concrete external condition.** "Hard" and "later" are not blocks.
  Every block carries a one-sentence reason and a specific unblock-when event, or it is
  not really blocked.
- **A block does not release the claim.** The owner stays the owner through the wait.
- **Never unblock on a guess.** Confirm the unblock-when event actually happened before
  clearing the block.
- **Rebuild the index after every state or ownership change.** Claim, block, unblock,
  reassign: each ends with an index rebuild so the cache never drifts from the folders.

## Where to go next

- Make a task before you can claim one: the create-task procedure in
  `[[Team-Knowledge/INDEX]]`.
- Regenerate the index: `[[SOP-rebuild-task-index]]`.
- Finish or abandon a task: the close-task procedure in `[[Team-Knowledge/INDEX]]`.
- See the open and blocked work at a glance: the list-open-tasks procedure in
  `[[Team-Knowledge/INDEX]]`.
- Naming and front-matter rules: `[[GL-001-naming]]` and the front-matter guideline in
  `[[Team-Knowledge/INDEX]]`.
