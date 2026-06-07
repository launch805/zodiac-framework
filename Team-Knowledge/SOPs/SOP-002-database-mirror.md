# SOP-002, Database Mirror

**Owner:** Virgo. Runnable by any specialist who needs it.

The vault is Markdown first, and it stays that way. This procedure builds a queryable
database as a derived layer beside the notes, never in place of them. The Markdown files
remain the original; the database is a snapshot you can rebuild any time and throw away
without losing a thing.

The deliverable here is not a database. It is a prompt. Virgo hands the owner a complete,
self-contained instruction block that they paste into a code-capable model (one that can
write and run a script). That model generates a migration script and runs it once to
produce a single database file. Zodiac itself stays Markdown-only; the code lives outside
the vault.

## When to run this (binary gate)

Do not build a mirror because it sounds useful. Build it only when the plain-text layer
is genuinely straining. Run the gate before anything else and record the answer.

Count how many of these are true right now:

1. The vault holds roughly five thousand files or more.
2. The owner repeatedly asks the same structured questions ("every Project linked to this
   Organization," "all Journal entries that mention this Person") and answering them by
   reading files is slow.
3. The owner wants aggregate analytics across the collection (counts, rollups, trends over
   time) that a folder of notes cannot answer cheaply.
4. The owner wants a single portable binary they can carry and query across devices
   without opening the whole vault.

If two or more are true, the mirror is justified. If fewer than two are true, stop and
tell the owner the vault does not need a database yet. Saying no here is the correct
outcome, not a failure.

## What the mirror is, and is not

- It is read-only on the vault. The migration script opens Markdown files, parses them,
  and writes only to the database file. It never edits, moves, or deletes a note.
- It is derived and disposable. You regenerate it on demand. If it drifts or breaks, you
  delete the file and run the prompt again.
- Markdown stays canonical. Any disagreement between a note and the database is resolved in
  favor of the note. The database is a view, not a source.
- Slugs are the primary keys. Every entity is identified by its filename slug, the same
  slug used in `wikilinks`. This keeps the database and the vault speaking the same
  language.
- A missing front-matter key becomes `NULL`. The script never invents a value, never
  guesses, and never fails because an optional field is absent.

## Table mapping

The script reads the seven knowledge buckets plus the image layer and lands them in these
tables. Front-matter key names match column names one to one (see `[[GL-002-frontmatter]]`),
so the schema follows the notes rather than the other way around.

| Source | Table | Primary key | Core columns |
|---|---|---|---|
| `Projects/` | `projects` | `slug` | name, status, plus any front-matter keys present |
| `Areas/` | `areas` | `slug` | name |
| `Resources/` | `resources` | `slug` | title, resource_type |
| `People/` | `people` | `slug` | full_name |
| `Organizations/` | `organizations` | `slug` | name |
| `Journal/YYYY/MM/` | `journal` | `slug` | date, body text |
| `Images/YYYY/MM/` (embedded) | `journal_media` | `id` | journal_slug (FK), image_path, alt text |
| full-text of every note | `content_index` | `slug` | entity_type, title, body, tags |

`content_index` is the one table that spans buckets. It carries one row per note across all
types, so a single query can search the whole vault by text or tag without joining every
table. Each row records which table the note really lives in via `entity_type`.

`journal_media` is a child table of `journal`. Each embedded image becomes one row tied
back to its entry through `journal_slug`. If an image is embedded in more than one entry,
it gets one row per appearance.

## Foreign keys from slugs

Every cross-reference field in the front matter stores a slug, not a title. The script
turns those slugs into foreign keys.

- A scalar reference (for example a Project whose `area` field is `home-renovation`)
  becomes a foreign key column pointing at the parent table's `slug`.
- A list reference (for example a Project whose `people` field lists three slugs) becomes
  rows in a join table (`project_people`, `project_organizations`, and so on), each row a
  pair of slugs.
- If a referenced slug has no matching file, the script still writes the row but leaves the
  link flagged as unresolved in the migration report rather than dropping it silently.

Because slugs are the primary keys everywhere, these links need no lookup table of
synthetic ids. A slug in a note is the same slug in the database.

## Wikilink to relation extraction

Front matter is not the only place relationships live. Body prose carries `wikilinks`
too, and those are real connections. The script scans the body of every note, pulls each
`[[slug]]` (and the `[[slug|display text]]` form, keeping the slug and discarding the
display text), and records it in a `links` table: source slug, target slug, and the table
each side belongs to.

This turns the implicit web of wikilinks into queryable edges. A question like "what links
into this Person" becomes a single lookup against `links` instead of a full-text crawl.
Unresolved targets (a `[[slug]]` with no file behind it) are written as edges with the
target flagged unresolved, and counted in the report.

## Idempotency

Running the prompt twice must not produce two databases or a doubled one. The script:

- Writes to a fixed database filename, and on rerun rebuilds the schema from scratch rather
  than appending to stale tables.
- Keys every row on the slug, so re-importing the same note replaces its row instead of
  adding a duplicate.
- Produces the same database from the same vault state every time. Nothing depends on run
  order or on rows left over from a previous pass.

The owner can run it once a week or once an hour and always land in the same place.

## Validation queries

After the load, the script runs a fixed set of checks and prints the results into the
report. At minimum:

- Row counts per table against the file counts per folder. A mismatch means notes were
  skipped or double-counted.
- Count of unresolved foreign keys and unresolved wikilink edges.
- Count of notes with no `content_index` row (should be zero; every note belongs in the
  index).
- Count of `journal_media` rows whose `journal_slug` has no parent in `journal` (should be
  zero).
- Spot count of primary-key collisions (two files claiming the same slug). This should be
  zero; if it is not, the vault has a naming problem to fix in the Markdown, not the
  database.

These queries are the trust layer. They tell the owner whether the snapshot faithfully
reflects the vault.

## Migration report

The script's last act is to write a plain-text report next to the database. It records:

- The run timestamp and the vault path it read.
- Row counts per table and the file counts they were checked against.
- Every unresolved foreign key and every unresolved wikilink, listed by source and target
  slug so the owner can fix the note.
- Every primary-key collision, by slug and the files involved.
- The result of each validation query, pass or fail.

A clean report means the mirror is trustworthy. A report with unresolved links or
collisions is a to-do list for the Markdown, since the fix always happens in the note and
the database is rebuilt afterward.

## The procedure, end to end

1. Run the binary gate above. If fewer than two conditions hold, stop and tell the owner
   the vault is not ready. Record the decision.
2. Confirm the canonical front-matter schema with `[[GL-002-frontmatter]]` so the column
   names in the prompt match the keys in the notes.
3. Assemble the prompt-as-deliverable: a single self-contained block instructing a
   code-capable model to read the vault read-only, build the tables above, derive foreign
   keys from slugs, extract wikilink edges, enforce idempotency, run the validation
   queries, and emit the migration report. State plainly that slugs are primary keys, that
   a missing key becomes `NULL`, and that the vault must never be written to.
4. Hand the prompt to the owner to paste into their code-capable model. The script and the
   database live outside the vault; Zodiac stays Markdown-only.
5. When the run finishes, read the migration report back with the owner. Resolve any
   flagged links or collisions in the Markdown, then rerun to confirm a clean report.
6. Leo logs the build in a session log and links it here.

## Related

- `[[GL-002-frontmatter]]`, the schemas whose keys become columns.
- `[[GL-001-naming]]`, why slugs are stable identifiers fit to be primary keys.
- `[[WS-002-import-knowledge]]`, the inbound counterpart, when data arrives from outside.
