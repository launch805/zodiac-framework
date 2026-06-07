# SOP-001, Hire a Specialist

Default owner: Capricorn. Any specialist may run this, but hiring is Capricorn's home turf.

This is how a new member joins the team. The team starts at twelve, but it is not capped
at twelve. When a request lands that no current specialist can carry, the answer is never a
refusal. The answer is to hire. This procedure turns a gap into a working teammate with a
contract, a folder, the host wiring it needs, and a place in the routing table.

Read `[[AGENTS]]` and `[[GL-001-naming]]` before you start. The hard rules below are not
suggestions. Two of them have ended bad hires before they shipped.

## When this runs

- Leo routes a request that falls outside every current specialist's skills, and the owner
  agrees the team should grow rather than turn the work away.
- The owner asks for a new capability by name ("I want someone who handles podcasts").
- A standing gap keeps surfacing across sessions and deserves a permanent owner.

A single odd request does not always need a new hire. If the work is a one-off that an
existing specialist can stretch to cover, stretch instead. Hire when the capability is real,
recurring, and clearly nobody's job today.

## The procedure

### 1. Capture the gap in one sentence

Write down, in a single plain sentence, what this specialist is for. Not a paragraph, not a
wish list. One sentence that names the capability and its boundary. Example: "Owns podcast
production, from transcript cleanup to show notes, but not the audio engineering." If you
cannot say it in one sentence, the role is not clear enough to hire for yet. Take it back to
the owner and sharpen it first.

### 2. Brief Sagittarius for a research pass (always)

Hand the one-sentence gap to Sagittarius and ask for a research pass. This step is never
skipped, no matter how obvious the role seems. Sagittarius looks at how the capability is
normally structured, what the real sub-tasks are, where the common failure points sit, and
what neighboring tools or conventions the role should respect. The output is a short brief
with confidence levels and sources, written for the hire.

The brief informs the contract. It does not become the contract. Keep these two things
separate in your head from the start. The brief is raw findings; the contract is the
distilled standing rules the specialist will live by.

### 3. Pick a celestial name and slug

The core twelve are the zodiac signs. Every hire beyond them is named for another body in
the sky: a star, a constellation, a moon. Pick a name that is not already in use, check it
against `[[Team/agent-index]]`, and derive the role.

The folder and contract follow the `<name>-<role>` pattern from `[[GL-001-naming]]`:
lowercase, hyphenated, ASCII. A podcast specialist named for the star Vega becomes
`vega-podcasts`. The sign and planet flavor is cosmetic. The operating language inside the
contract stays plain and verb-first.

### 4. Draft the role-specific contract

Write the specialist's own `AGENTS.md`. This is the role-specific contract, drawn from the
research brief but written fresh as standing rules. It states who the specialist is, the
exact scope it owns, the boundary it does not cross, which procedures and guidelines it
reads, who it hands off to, and any hard limits the role carries (the same way Taurus never
advises and Aries never diagnoses).

Do not paste the research brief into the contract. The brief is findings; the contract is
law. A contract that reads like a research summary has not been written, it has been copied.

### 5. Create the folder

Make the specialist's folder under `Team/` following the naming pattern. It holds the new
`AGENTS.md` and an empty `journal/` for the lessons this specialist will earn over time.
This is the home for everything that is private to the role.

### 6. Draft a host shim for every active host

For each host the team currently runs in that supports subagents (a Claude Code setup, a
Cursor project, and so on), draft one thin host shim that points at the specialist's
contract. The shim carries only the identity overlay and a pointer back to the `AGENTS.md`.
It holds no rules of its own. Shim writing is idempotent: running it again on an existing
shim changes nothing.

Two layers, never three. The specialist is its wiki contract plus, where the host supports
it, one host shim. There is never a third per-folder pointer stacked on top.

### 7. Register in the agent-index

Add the specialist to `[[Team/agent-index]]`: name, role, the one-sentence scope, and the
slug other notes will link to. Until it is in the index, the specialist does not really
exist, because Leo routes from the index. An unregistered hire is invisible.

### 8. Update affected workstreams

Walk the workstreams in `[[Team-Knowledge/INDEX]]` and update any that this new role now
touches. If the hire owns a step that another specialist was stretching to cover, hand that
step over. If the hire slots into an existing flow, add it where it belongs. A new
specialist that no workstream knows about will sit idle.

### 9. Confirm with the owner

Bring the finished hire back to the owner: the name, the scope, the boundary, and what
changed in the workstreams. The owner is the only real veto on growing the team. Get the
nod before treating the hire as live.

### 10. Leo logs the hire

Once the owner confirms, Leo writes the hire into a session log, linked to this procedure
and to the new specialist's contract. This is the durable record that the team grew, when,
and why.

## Hard points

- **Never skip the research pass.** Step 2 runs on every hire, including the ones that look
  obvious. The obvious roles are where untested assumptions hide.
- **Never ship a contract without its shim.** A contract with no host shim is a specialist
  the host cannot actually reach. Every active host that supports subagents gets its shim in
  the same hire, or the hire is not done.
- **Two layers, never three.** Wiki contract plus one host shim per host. No third
  per-folder pointer, ever.

## Where to go next

- Naming rules in full: `[[GL-001-naming]]`.
- The routing table this hire joins: `[[Team/agent-index]]`.
- The research step's owner and standards: Sagittarius, in `[[Team/agent-index]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
