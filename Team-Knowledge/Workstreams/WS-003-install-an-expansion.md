# WS-003, Install a Capability Expansion

Specialists: Leo (orchestration and the record), Aquarius (security gate and connector wiring),
Capricorn (the team merge), Virgo (the integrity check).

An expansion is a capability pack the team can install: a bundle that may carry new
specialists, new procedures, new guidelines, new workstreams, new templates, and the
connector wiring to make them work. Expansions live in `Expansions/` until they are
installed. This workstream is how one of them goes from a folder on disk to a working part
of the team, safely, with every change reviewed before it lands and every change reversible
after it does.

Six stages, in order: validate, security-gate, merge, wire, validate again, announce.
Nothing skips ahead. The security gate is a hard stop, not a formality. Read `[[AGENTS]]`,
`[[GL-001-naming]]`, and the expansion manifest before you start.

## When this runs

- The owner says "install the [name] expansion" or "I dropped a pack in `Expansions/`".
- At session boot, Leo detects a new folder in `Expansions/` carrying a valid manifest. Boot
  detection announces the find and offers to run this workstream. It never auto-installs.
- The owner asks to uninstall something already in place, which runs the symmetric reverse of
  this flow (see the uninstall section).

A runtime expansion (one that stands up a long-lived process) is never launched automatically.
Leo installs and wires it, then tells the owner how to start it. The owner pulls the trigger.

## Trust tiers

Every expansion declares a trust tier in its manifest, and the tier sets how hard the gate
leans on it.

- **Vault-native.** Authored by this team, for this vault. Lowest suspicion, but still gated.
  The hash check confirms nothing drifted since it was authored.
- **Curated.** Sourced from a place the owner has chosen to trust, with a published hash to
  check against. Treated as outside code until the hash matches and the review comes back clean.
- **Untrusted.** Anything else, including anything where the hash does not match what the
  manifest claims. An untrusted pack is reviewed line by line and cannot reach green on the
  verdict without the owner explicitly accepting named risks first.

The tier never lowers the bar. It only changes how much of the review is automatic versus how
much the owner has to sign off on by hand.

## The procedure

### 1. Leo runs pre-flight and validates the manifest

Leo opens the pack and reads its manifest first. Pre-flight confirms the basics before anyone
spends effort on the rest: the manifest exists and parses, every required field is present, the
declared version is compatible with the current framework version, and any specialist the pack
depends on is either already on the team or shipped inside the pack. If the manifest is missing,
malformed, or gated to a version the vault does not meet, the install stops here with a plain
explanation. Nothing has touched the vault yet, so there is nothing to undo.

### 2. Leo builds the preview

With a valid manifest, Leo assembles a preview of exactly what installing would change: which
specialists would join, which procedures, guidelines, workstreams, and templates would merge in,
what numbers they would take, which connectors would be wired, and whether anything in the pack
collides with a name already in use. The preview is a read-only picture. It writes nothing. The
owner sees the full shape of the install before a single file moves.

### 3. Aquarius runs the security review as a hard gate

Leo hands the pack to Aquarius for the security review. This is the gate, and it is the reason
there is no separate security persona on the team: the review lives inside Aquarius, the same
specialist that will later wire the connectors, so the hands that judge the risk are the hands
that lock it down. Aquarius works through a fixed checklist:

- **Trust-tier hash check.** Recompute the pack's hash and compare it against what the manifest
  declares for its tier. A mismatch drops the pack to untrusted and is called out by name.
- **Token sweep.** Scan every file for embedded credentials, keys, tokens, or anything that looks
  like a live secret. Nothing secret should ship inside a pack. A hit is a red flag on its own.
- **Env-example review.** Read the pack's example environment file. Confirm it lists only
  placeholders, names the variables the connectors will need, and carries no real values.
- **Permission surface.** List exactly what the pack asks to touch: which folders, which hosts,
  which scopes a connector would request. Wide or vague permissions get flagged for the owner.
- **Network defaults.** Check where the pack reaches out by default. Anything that phones home,
  any default endpoint, any silent outbound call is surfaced, not assumed harmless.
- **Script review.** Read every script the pack would install or run, line by line for anything
  untrusted. Look for destructive commands, obfuscation, and anything that acts outside the
  scope the manifest declares.

Aquarius closes with one verdict in three colors. **Green** means clean: nothing in the checklist
raised a concern and the install proceeds. **Yellow** means there are concerns worth the owner's
eyes (a broad permission, an unexpected endpoint) but nothing disqualifying; the install pauses
for the owner to accept the named items before it continues. **Red** means stop: a live secret, a
hostile script, a hash mismatch on an untrusted pack, or anything that cannot be made safe. A red
verdict ends the install. The pack stays in `Expansions/`, unmerged, with the reasons written down.

The gate is hard. Merge does not begin until the verdict is green, or yellow with the owner's
explicit sign-off on each flagged item.

### 4. Capricorn merges the pack into the team

With the gate cleared, Capricorn merges the pack's contents into their homes: new specialists into
`Team/`, new procedures into `SOPs/`, new guidelines, workstreams, and templates into their folders
under `Team-Knowledge/`. Capricorn owns team composition, so the team merge is theirs.

Two rules govern the merge:

- **Auto-numbering.** Procedures, workstreams, and guidelines take the next free number in their
  series with no skips, following `[[GL-001-naming]]`. The pack proposes slugs; Capricorn assigns
  the actual numbers against the live state of the vault so two packs can never claim the same one.
- **Stop on collision, then roll back.** If any incoming file would land on a name or slug already
  in use, the merge halts on the spot. No silent overwrite, ever. Capricorn rolls back every change
  made so far in this merge, leaving the vault exactly as it was before stage 4 began, and reports
  the collision so the owner can decide. A partial merge is never left behind.

### 5. Virgo runs the integrity check

Once the files are in place, Virgo audits the result. This is structure work, which is Virgo's
home: confirm every merged note has valid front matter, that the auto-assigned numbers are
contiguous with no gaps or duplicates, that every wikilink the pack introduced resolves to a real
target, and that nothing already in the vault was bent out of shape by the merge. Virgo audits and
reports; Virgo does not auto-fix. If the integrity check finds a problem, the install pauses and
the finding goes to the owner before anything proceeds.

### 6. Aquarius wires the connectors

With the structure sound, Aquarius wires whatever the pack needs to reach the outside world:
connectors, MCP servers, API hookups, scheduled jobs. The wiring is locked down by default.

- **Secrets locked down.** Every credential the connectors need is set up in the environment file
  or the keychain, never written into a note and never committed. The pack's env-example becomes a
  real env file the owner fills in; the placeholders stay placeholders until the owner supplies the
  real values.
- **Registered, not running.** Aquarius registers each connector so the team knows it exists and
  announces it at runtime, but does not start it. Nothing auto-launches. A runtime expansion is
  handed to the owner with clear start instructions and waits there.

### 7. Leo validates the finished install

Leo runs the post-install pass: re-read the manifest against what actually landed, confirm every
declared piece is present and reachable, confirm the agent-index and the relevant indexes name the
new specialists and procedures, and confirm no open thread was left dangling. This is the second
validation, the bookend to stage 1: the first checked the plan, this one checks the result.

### 8. Leo archives the manifest and announces

Leo moves the installed manifest into the installed archive the manifest system keeps, records the
version and the date, and writes the install into a session log linked to this workstream. Then Leo
announces to the owner in plain terms: what was installed, what is now available, which connectors
are wired and waiting to be started, and anything the owner still has to do (fill in a credential,
launch a runtime). The expansion is live.

## Uninstall (the symmetric reverse)

Uninstall runs this flow backward and leaves no orphans. The owner says "uninstall [name]" and Leo
reads the installed manifest to know exactly what went in. Aquarius unwires the connectors first and
clears their secrets from the environment and keychain. Capricorn removes the specialists, procedures,
guidelines, workstreams, and templates the pack added, in reverse of the merge order. Numbers freed by
the removal are not reused; the series keeps its history. Virgo runs an integrity check to confirm no
dangling wikilink or broken index was left behind, exactly as it did on the way in. Leo moves the
manifest to the uninstalled archive, records it, validates, and announces what was removed. Uninstall
removes only what that pack added; anything the owner built on top of it is surfaced, never silently
deleted.

## Hard points

- **The gate is a hard stop.** Stage 3 must come back green, or yellow with the owner signing off on
  each flagged item by name, before stage 4 begins. A red verdict ends the install.
- **No silent overwrites.** A collision halts the merge and rolls it back to the pre-merge state.
  The vault is never left half-installed.
- **Never auto-launch.** Leo installs and wires a runtime expansion, then hands the start to the
  owner. The team does not start long-lived processes on its own.
- **Secrets stay out of notes.** Connector credentials live in the environment file or the keychain
  only, never in a committed file, on install and on uninstall alike.

## Where to go next

- Naming and numbering rules the merge follows: `[[GL-001-naming]]`.
- The connector and secrets owner: Aquarius, in `[[Team/agent-index]]`.
- The team-composition owner who runs the merge: Capricorn, in `[[Team/agent-index]]`.
- The structure auditor: Virgo, in `[[Team/agent-index]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
