# WS-002 - Import Knowledge

- **Type:** Workstream. Several specialists compose to deliver one outcome. Workstreams usually emerge when a pattern repeats across session logs; this one ships ready-made because the import flow needs the connection half (Aquarius) and the shaping half (Virgo) wired correctly from day one.
- **Owners:** **Virgo** is the primary executor. Virgo runs the detection, the clarifying questions, the inventory, the plan, entity creation, wikilink normalization, and the session log. **Aquarius** runs the connection layer when the source is reachable only through a token, an API, or a running connector. Aquarius fetches the bytes, lands them at a path, and hands the shaping back to Virgo. **Sagittarius** is pulled in when the source format is unfamiliar and needs a research pass before a plan can be drafted.
- **References:** [[GL-001-naming]], [[GL-002-frontmatter]], [[SOP-002-database-mirror]], [[WS-001-daily-journaling]], [[Team-Knowledge/Templates/INDEX]]
- **Trigger:** any request that means "bring my notes from another tool into the vault." Examples: "import my export," "convert my old notes," "migrate my knowledge base," or a pasted export path. A bare path is a soft trigger: Leo offers to run this workstream and waits for a yes. An unrecognized tool is a clarifying question, never a refusal.

## Purpose

Take a knowledge base that lives somewhere else, in any shape, and land it inside the vault as properly formed notes. Each note ends up in the correct folder (one of the seven buckets: Projects, Areas, Resources, People, Organizations, Journal, plus the Archive mirrors), with front matter that obeys [[GL-002-frontmatter]], a slug that obeys [[GL-001-naming]], wikilinks normalized to slug form, attachments routed into the shared `Images/YYYY/MM/` bucket, and a session log that records exactly what came in.

This workstream is procedure only. It performs no import on its own. The specialist running it is the executor. The owner is the source of truth on intent: what counts as a person versus a passing mention, what is a project versus a resource, which timestamp is canonical. When intent is unclear, ask. Do not guess.

## What this workstream does not do

- It does not migrate the vault's own format between plain Markdown and a database mirror. That is [[SOP-002-database-mirror]]. This workstream invokes that procedure when the source itself is a database (see the database branch below).
- It does not invent new templates or new front-matter keys. If a source carries a concept that maps to none of the seven entity types, the specialist raises it during the plan step and either stores it in the body, drops it, or proposes a guideline edit. No stray YAML keys.
- It does not modify or delete the source. The source is read-only for the whole run.
- It does not write unattended. Every plan passes through owner approval before a single file is created.

## The four source shapes

The specialist accepts any of four shapes. Detection (step 1) decides which.

| Source shape | Examples | How it is read |
|---|---|---|
| **File export** | a folder of Markdown plus an attachments folder, a zip of exported pages and assets, a vault folder, a JSON or structured dump, a folder of exported HTML or plain text | Filesystem reads. Walk the folder, parse the files. |
| **Live API** | a hosted note tool reachable with a token and a workspace id, a read-later service, any service that lists then fetches over authenticated HTTP | Authenticated HTTP. Token comes from an environment variable or a one-time prompt, never a note. List, then fetch, then transform. |
| **Running connector** | a tool already exposed to the model as a live connector with its own list, search, and fetch actions | Call the connector's actions directly. No re-authentication. Plan around what is queryable. |
| **Database** | a single-file database that a tool keeps its content in | Read-only queries. See the database branch below for the special path. |

## Step 1 - Detect the source

Walk this decision tree from whatever the owner provides.

1. **Did the owner paste a path?**
   - Ends in `.zip` or `.tar.gz`: an archive. Ask whether to extract in place or to a temporary folder. Treat as a file export after extraction.
   - A directory: a file export. Sniff for a known signature (table below).
   - Ends in `.db` or `.sqlite`: a database source. Go to the database branch.
   - Ends in `.json` or a similar structured-dump extension: a structured dump. Treat as a file export.
2. **Did the owner mention a token or an endpoint?** A live API. Confirm scope (the whole workspace, or one page tree). Mask the token in any echo.
3. **Did the owner say a tool's connector is already running, or did the model detect connector actions for that tool?** A running connector. List the available actions, then plan around what they expose.
4. **Did the owner just name a tool with no path?** Ask: "Do you have an export I should read, a token, or is the connector already running?" Do not assume one over the others.

Signatures that help confirm a folder's origin: a config folder or marker file at the root, a recognizable folder layout (pages and journals and assets as siblings), a per-card or per-page file pattern, a top-level array of page objects, or in-body link schemes unique to one tool. If the signature is ambiguous, ask. Do not over-fit. When a format looks close to a tool but not an exact match, pause and hand a short research brief to Sagittarius before drafting the plan. A five-minute pause beats a wrong import.

## Step 2 - Ask the mandatory clarifying questions

Before any inventory, before any write, ask this set. None of them is optional. The answers shape the plan.

1. **Location.** Where is the source? An absolute path, an endpoint plus token, or the connector name.
2. **Entity intent.** Should real entities (projects, areas, resources, people, organizations, journal entries) be extracted into the matching top-level folders, or should everything land as plain notes in `Resources/` with `resource_type: note`? Most owners want extraction. Confirm it explicitly rather than assuming.
3. **Front-matter handling.** Does the source already carry front matter? If yes, choose one of three:
   - **Preserve.** Keep every key the owner already wrote.
   - **Normalize.** Map known keys to the canonical schema in [[GL-002-frontmatter]] and move unknown keys into the body under a clearly labeled raw section so nothing vanishes.
   - **Override.** Replace the source front matter with template-derived front matter and keep only the body.
   Default when the owner is unsure: normalize, with the dropped keys surfaced so nothing disappears silently.
4. **Date mapping.** Most sources carry several timestamps (created, last edited, and so on). Which one becomes the canonical `date` field per [[GL-002-frontmatter]]? Default: the creation timestamp. Offer to also keep a modified timestamp when the source has a meaningful one.
5. **Database branch.** If the source is database-backed, ask whether to upgrade the vault to a database mirror first via [[SOP-002-database-mirror]] and move structured rows across directly, or to transcribe everything to Markdown into the existing folders. See the database branch below for the full dialogue.
6. **Conflict policy.** If a target file already exists in the vault, what is the rule?
   - **Skip.** Leave the existing file alone and log the skip.
   - **Overwrite.** Replace existing content with imported content. Destructive, so require an explicit confirmation.
   - **Rename.** Write the new note as `<slug>-from-<source>.md` and let the owner reconcile by hand.
   Default: rename. Never overwrite silently.
7. **Attachments.** Two parts. Should images be copied into `Images/YYYY/MM/` (default) or referenced in place by absolute path (faster, but breaks if the source moves)? And which date nests them: the parent note's creation date, or today?
8. **Tag policy.** If the source has tags, either flatten them into the YAML `tags` array per [[GL-002-frontmatter]] (default), or reshape recurring tags into resource notes typed as topics under `Resources/`. The second is heavier but produces a more connected web.
9. **Archive policy.** For items the owner treats as inactive (finished projects, dormant areas, old contracts kept for reference, lost-touch contacts), either import straight into the `Archive/<type>/` mirror, or import to the active folder with `status: archived` so the owner can sort later. Default: active folder with `status: archived`, since it is easier to triage in one place.

## Step 3 - Inventory with no writes

Once the step 2 answers are in, scan the source and produce an inventory. **Write nothing to the vault yet.** The output is a count summary the owner can sanity-check.

- File export: walk the folder, count by extension and by detected entity type.
- Live API: page through the list, count by object type.
- Running connector: call the list and search actions, count by returned type.
- Database: run a count per source table. If the owner picked the mirror path, hand off to [[SOP-002-database-mirror]] now and stop.

The inventory reports: total file or object count, count per detected entity type, count of attachments and images, count of unresolved internal links, and a short list of outliers the specialist could not classify ("did not recognize this, what is it?").

## Step 4 - Plan and the owner-approval gate

The specialist proposes a migration plan. The plan is text, not action. **No write happens until the owner approves.** This gate is hard.

The plan contains:

1. **Entity-count table.** "We see N projects, A areas, R resources (broken down by `resource_type`: topics, documents, references, notes), P people, O organizations, J journal entries, X images. Of those, Z are flagged for Archive per your archive policy."
2. **A sample mapping per type.** For each non-zero type, one before-and-after pair: source file to target path, source front matter to mapped front matter, source body to cleaned body. This lets the owner catch a mis-map early.
3. **Wikilink normalization plan.** "We will rewrite `[[Source Title]]` to `[[source-title]]` where the slug resolves, and log the links that do not resolve as orphans."
4. **Conflict report.** "F target paths already exist in the vault. Per your conflict policy, here is what happens to each."
5. **Anomaly list.** Files that did not parse, oversize attachments, locked blocks, encoding issues, anything odd.
6. **Estimated write count.** "We will create A new Markdown files and B new image files, and modify C index files."

Owner approves: go to step 5. Owner asks for changes: loop back to step 2 or step 4 as needed. Owner says no: stop. No writes happened. Log the abort to the session log.

## Step 5 - Create entities from templates

For each entity discovered, the specialist:

1. Loads the matching template from `Team-Knowledge/Templates/<type>.md`.
2. Fills front matter per [[GL-002-frontmatter]]. Source fields the schema does not accept go either into the body under a labeled import-notes section or are dropped, per the owner's front-matter answer in step 2. No invented keys.
3. Generates the slug per [[GL-001-naming]]: lowercase, hyphenated, ASCII, no forbidden characters.
4. Writes to the destination per the mapping table below. Creates `YYYY/MM/` folders as needed, the same rule [[WS-001-daily-journaling]] uses.
5. Updates the section's `INDEX.md` to list the new file.

The seven entity destinations are the only legal write targets for structured notes. If a source concept maps to none of them, file it as a resource with `resource_type: note` (the catch-all) and flag it in the session log for later review. Never invent an eighth top-level folder; that path runs through hiring, not import.

## Step 6 - Normalize wikilinks (idempotent)

After every file is on disk, walk each imported note and rewrite its cross-references.

- `[[Source Title]]` becomes `[[<kebab-case-slug>]]` when the slug resolves to a file just created or one already in the vault.
- A link with no resolve stays as-is and goes onto the orphans list. Do not auto-create empty stubs just to make a link resolve. Let the owner decide.
- Embeds (`![[...]]`) follow the same rule, pointed at the new `Images/YYYY/MM/` paths.

This step must be safe to run more than once. The specialist tracks which notes it has already normalized and does not rewrite an already-normalized link a second time. A link that is already in slug form is left untouched. Circular references (A links B links A) are fine and stay.

## Step 7 - Import session log

Write a session log entry of the proactive type at `Team-Knowledge/session-logs/YYYY/MM/YYYY-MM-DD-HH-MM_<agent>_import-knowledge.md`. The body captures, at minimum:

- **Source:** tool name, path or endpoint or connector name, and a size summary.
- **Decisions:** the owner's answers to all nine clarifying questions.
- **Counts:** entities created per type, images copied, wikilinks rewritten, conflicts handled, anomalies parked.
- **Orphan wikilinks:** the full list, so the owner can resolve them later.
- **What did not import:** files that failed to parse, locked blocks, oversize attachments, encoding errors. Each with a one-line reason.
- **Cross-links:** to the trigger entry, to any [[SOP-002-database-mirror]] invocation, and to the templates used.

This is the audit trail. Without it the owner has no way to confirm the import matches intent.

## Step 8 - Optional graduation pass

While reading the source, the specialist may have met procedures that look like SOP or workstream candidates: a weekly-review template the owner clearly used, a structured pipeline view, a repeated checklist. List those at the end of the session log under a graduation-candidates heading and ask whether to spin any up through hiring or as a new procedure. Do not create them automatically. Durable patterns graduate on the owner's say-so, not on import.

## Mapping table - source concept to vault destination

This is the canonical map. Every concrete source format collapses into the seven-bucket scheme defined in [[GL-002-frontmatter]]. A source concept that does not appear here goes to `Resources/` as a `resource_type: note` and is flagged for the graduation review in step 8.

| Source concept | Vault destination | Notes |
|---|---|---|
| daily note, journal entry, diary | `Journal/YYYY/MM/YYYY-MM-DD.md` (or `YYYY-MM-DD-<slug>.md` if the day has a theme) | Use the daily-note shape from [[WS-001-daily-journaling]]. Multiple entries for one date append as sections in chronological order. |
| event log, dated after-action note | the same Journal path | Anything tied fundamentally to a date goes in Journal, not Resources. |
| person, contact | `People/<slug>.md` | Use `Templates/person.md`. Required field: full name. |
| company, institution, clinic, venue | `Organizations/<slug>.md` | Use `Templates/organization.md`. Cross-link to People who work there. |
| project, time-bound effort with a finish line | `Projects/<slug>.md` | Use `Templates/project.md`. Required: name and status. Finished projects land in `Archive/Projects/` per the archive policy. |
| goal or objective with a deadline | `Projects/<slug>.md` | A time-bound goal is a project. Set status to planning or active. |
| open-ended aspiration with no deadline | `Areas/<slug>.md` | Open-ended responsibilities are areas, not projects. |
| habit or routine with a rhythm | `Areas/<slug>.md` with a `cadence` field | The cadence field separates habit-shaped areas from passive ones. |
| life dimension (health, family, money) | `Areas/<slug>.md` | Life dimensions are ongoing responsibilities, so they are areas. |
| topic, interest, recurring subject | `Resources/<slug>.md` with `resource_type: topic` | Use a parent-topic field for nesting if needed. |
| reference document, contract, passport, certificate, receipt | `Resources/<slug>.md` with `resource_type: document` | The document fields apply: type, physical location, expiry, renewal trigger. The scanned file goes under `Images/` and is embedded. |
| article, clipped page, saved reading, bookmark | `Resources/<slug>.md` with `resource_type: reference` | Reading-list material. |
| anything else that fits none of the above | `Resources/<slug>.md` with `resource_type: note` | The catch-all. Flag it to the owner during planning. |
| backlinks and cross-references in any scheme | normalize to `[[<kebab-case-slug>]]` | Slug rules per [[GL-001-naming]]. Block-level references lose their granularity and become a link to the parent note. Warn the owner about this lossy step. |
| tags in any scheme | the YAML `tags` array | Per [[GL-002-frontmatter]]. Hierarchical tags flatten unless the owner picked the tags-to-topics option in step 2. |
| attachments, images, inline files | `Images/YYYY/MM/<filename>` | The date subfolder uses the parent note's creation date, not today, per the step 2 answer. Keep the filename when sensible; collisions get a numeric suffix. Embed with `![[Images/YYYY/MM/<filename>]]` per the [[WS-001-daily-journaling]] rule. |

## The database branch

When step 1 finds a database source, present this choice before anything else.

> I see a database at `<path>`. Two ways to bring it in.
>
> **Option A: upgrade the vault to a database mirror first.** I run [[SOP-002-database-mirror]] to generate a mirror of this vault, then port the source rows into that schema as a structured merge. Best when the source is large, already shaped like a database, and you plan to keep it that way. Markdown stays canonical for everything that does not fit the schema.
>
> **Option B: transcribe to Markdown.** I read the source row by row and write each row out as a Markdown note in the matching folder, exactly as I would handle a Markdown export. Best when the source is smaller, you want to read your knowledge as plain text in any editor, and you do not yet need database performance.
>
> Which do you want?

If A: hand off to [[SOP-002-database-mirror]]. This workstream stops there; the mirror procedure is the executor. Reference this workstream in that procedure's session log so the chain stays traceable.

If B: continue with step 2. Treat the source as a stream of structured objects, one row per entity, the same as a structured dump.

Default when the owner is unsure: B. Markdown stays accessible, and the mirror can always be generated later.

## Edge cases

- **Duplicate detection.** When the source lists the same person or organization more than once under slightly different titles, the specialist uses a content hash plus any email or phone match to flag the duplicates during the plan step. It never merges them automatically. The owner picks the canonical record.
- **Encoding.** UTF-8 is expected. If the source is UTF-16 or an older single-byte encoding (common with old exports), the specialist transcodes on read, never on write. Vault writes are always UTF-8 with newline endings.
- **Oversize attachments.** Very large files are flagged in the plan, not copied automatically. The owner chooses: copy anyway, leave by reference, or skip with a body note pointing at the original location.
- **Locked content.** Pages or notes the source has locked or encrypted cannot be read. Each gets a body note ("locked in source, not imported, source path: `<path>`") and an entry in the session log's did-not-import section.
- **Partial failure.** If a write fails mid-batch (disk full, permission denied, an interrupt), the specialist stops, reports the last good file, and writes a partial-import session log. Re-running is safe: already-written files are detected by slug and handled per the conflict policy.
- **Tags stored as folders.** Some tools encode tags as folder structure. The specialist detects this in step 1 (folder names that read like tag paths) and asks in step 2 whether to lift them into the `tags` array or keep them as topic notes.
- **Block references.** Tools with block-level addressing import the parent page as one note, with block references flattened to inline quotes carrying a short "(was a block reference in the source)" footnote. The session log records the block-id mapping for the audit.

## Definition of done

The workstream is complete when all of these are true.

1. The owner-approved entity counts from step 4 match the file counts on disk per destination, within the tolerance for skipped and anomaly items the owner explicitly approved.
2. Every new file in the seven entity destinations validates against [[GL-002-frontmatter]]: required fields present, no stray keys, types correct.
3. Every resource has `resource_type` set and every project has `status` set, the two required discriminator fields.
4. Slugs match [[GL-001-naming]]: lowercase, hyphenated, ASCII, no collisions in the same folder.
5. The wikilink pass produced zero broken links except the logged orphans. Orphans are surfaced to the owner, never silently turned into stubs.
6. Every relevant `INDEX.md` lists the new entries.
7. The import session log exists at `Team-Knowledge/session-logs/YYYY/MM/YYYY-MM-DD-HH-MM_<agent>_import-knowledge.md` and contains all nine answers and the full orphan and did-not-import lists.
8. Leo's librarian pass at session close finds no new single-home-per-fact violations and no broken links.
