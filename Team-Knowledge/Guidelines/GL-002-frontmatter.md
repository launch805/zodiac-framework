# GL-002, Front Matter

A standing rule everyone reads. Virgo owns front-matter integrity and runs the
compliance audits; every specialist who writes a note follows this guideline, and every
note that represents an entity starts from its template in `[[Team-Knowledge/Templates/INDEX]]`.

This file defines what goes in the YAML block at the top of a note, what stays in the
prose below it, the seven buckets that own a schema, the core rules that hold across all
of them, and the per-entity required fields. The field names here are the same names the
database mirror turns into columns, so the schema and the eventual database speak one
language. See `[[SOP-002-database-mirror]]`.

## Why front matter, and why not the body

A note in Zodiac carries two kinds of information, and they live in two places on purpose.

The **front matter** is the structured record: a small block of `key: value` pairs in a
YAML fence at the very top of the file. It is the part a machine reads. It answers flat,
factual questions ("what is this note's status," "which Organization does this Person sit
with," "when was this Journal entry written") without anything having to understand a
sentence. Because it is regular and typed, it is what the database mirror parses into
columns, what a compliance audit checks, and what a query filters on.

The **body** is the prose: everything below the closing fence. It is the part a person
reads. It holds the reasoning, the history, the open threads, the judgment that does not
fit in a field. It carries `wikilinks` that weave the note into the rest of the vault.

The split is not decoration. Anything you would want to filter, sort, count, or join on
belongs in front matter. Anything you would want to read, explain, or argue belongs in
the body. Putting structured facts in prose hides them from every tool that reads the
vault; padding the front matter with paragraphs makes it brittle and unreadable. Keep
each kind of information where it belongs and both layers stay clean.

## The seven-bucket frame

Structured notes live in seven knowledge buckets. Six of them carry an entity schema; the
seventh, the Journal, is the dated inbox. Each bucket owns one shape of front matter, and
every note in it starts from that bucket's template.

| Bucket | What it holds | Schema |
|---|---|---|
| Projects | Outcomes with a finish line | `[[Templates/project]]` |
| Areas | Ongoing responsibilities and standards | `[[Templates/area]]` |
| Resources | Reference material and recurring topics | `[[Templates/resource]]` |
| People | Flat contact records, one file each | `[[Templates/person]]` |
| Organizations | Flat company and group records, one file each | `[[Templates/organization]]` |
| Journal | Dated entries, the inbox of the system | `[[Templates/journal-entry]]` |

Plus a mirror layer. `Archive/<type>/` holds finished or dormant items, sorted by the
same type names (`Archive/Projects/`, `Archive/Areas/`, and so on). The Archive does not
add a schema. An archived Project is still a Project note with a Project's front matter;
it has only moved folders. More on that below.

People and Organizations are flat: one file per record, never nested in subfolders.
Projects and Areas may use a folder note where an item grows its own supporting files (see
"Folder note versus flat"). The Journal nests by `YYYY/MM/` because it is dated, and the
writing specialist creates the month folder if it is missing.

## Core rules

These hold for every bucket. The per-entity schemas below sit on top of them.

1. **Front matter goes at the very top.** The YAML fence (`---` on its own line, the keys,
   then a closing `---`) is the first thing in the file, before the H1 and before any
   prose. A note that opens with anything above the fence will not parse.

2. **Keys are `snake_case`.** Lowercase words joined by underscores: `full_name`,
   `resource_type`, `review_cadence`, `start_date`. Never spaces, hyphens, or camelCase in
   a key. The key becomes a database column verbatim, and a column name has to be stable.

3. **Values are typed and consistent.** A date is `YYYY-MM-DD`. A list is a YAML list
   (`people: [alice-chen, bob-ng]` or the block form), even when it holds one item or none
   (`people: []`). A status is one of its allowed words, not free text. A field's type does
   not change from note to note within a bucket.

4. **Foreign-key fields store a slug, not a title.** Any field that points at another note
   holds that note's filename slug (`home-renovation`), never its display name
   ("Home Renovation"). The slug is the stable identifier, the same one used in
   `wikilinks` and the same one the database mirror uses as a primary key. Display
   names drift; slugs do not. See `[[GL-001-naming]]` for how slugs are formed.

5. **Required fields are minimal.** Each bucket names only the one or two fields a note
   genuinely cannot exist without. Everything else is optional. Fill what you know now,
   leave the rest blank, and add to it later. A missing optional field is fine; the
   database reads it as `NULL`. A missing required field is a defect Virgo's audit flags.

6. **Never invent keys.** Use only the keys the template lists. If a note seems to need a
   key that does not exist, that is not a license to add one in a single note; it is a
   request to evolve the schema. Schema changes move the guideline, the template, and the
   database columns together, in lockstep, through Virgo. One note quietly carrying a
   stray key is invisible drift that breaks the mirror and the audit.

Every entity note also carries a `type` key (the bucket name) and a `slug` key (the
note's own identifier). These are constant plumbing, present in every schema below.

## Per-entity schemas

Each bucket's full field list lives in its template; this is the canonical summary. The
required column marks the field or fields a note in that bucket must have. Field names
match the database column names one to one (`[[SOP-002-database-mirror]]`).

### Required fields at a glance

| Bucket | Required field(s) | Name-of-record field |
|---|---|---|
| Project | `title`, `status` | `title` |
| Area | `title` | `title` |
| Resource | `title`, `resource_type` | `title` |
| Person | `full_name` | `full_name` |
| Organization | `name` | `name` |
| Journal | `date` | `date` |

The name-of-record column is the field that carries the note's primary label. It is
`title` for the three concept buckets (Project, Area, Resource), `name` for an
Organization, `full_name` for a Person, and `date` for a Journal entry. The database
mirror reads these as the human-readable label for each row.

### Project

Required: `title`, `status`. A Project is an outcome with a finish line, so it must say
what it is and where it stands.

- `title`, the Project's name.
- `status`, one of `active`, `on-hold`, `done`, or `cancelled`. A finished Project moves
  to `Archive/Projects/` with `completed_date` set; Scorpio leaves a tombstone behind it.
- Dates: `start_date`, `due_date`, `completed_date`.
- `priority`.
- Foreign-key lists (slugs): `areas`, `people`, `organizations`, `resources`.
- `tags`.

### Area

Required: `title`. An Area is an ongoing responsibility with no finish line, so it needs
only its name.

- `title`, the Area's name.
- `status`, `active` by default; an Area set down moves to `Archive/Areas/`.
- `review_cadence`, how often the Area is revisited.
- Foreign-key lists (slugs): `people`, `organizations`, `resources`, `projects`.
- `tags`.

### Resource

Required: `title`, `resource_type`. A Resource is reference material, so it must name
itself and say what kind of thing it is.

- `title`, the Resource's name.
- `resource_type`, what the Resource is (a book, an article, a tool, a recurring topic).
- `source`, `author`, `date_added`.
- Foreign-key lists (slugs): `areas`, `projects`, `people`, `organizations`.
- `tags`.

### Person

Required: `full_name`. A Person is a flat contact record, one file, and it must name who
it is about.

- `full_name`, the Person's full name.
- `role`, `email`, `phone`, `location`, `relationship`, `first_met`.
- `organization`, a single slug, the Organization this Person sits with. This is a scalar
  foreign key, not a list.
- Foreign-key lists (slugs): `projects`, `areas`.
- `tags`.

### Organization

Required: `name`. A flat record for a company or group, one file, named.

- `name`, the Organization's name.
- `org_type`, `industry`, `website`, `location`, `relationship`.
- Foreign-key lists (slugs): `people`, `projects`, `areas`.
- `tags`.

### Journal

Required: `date`. A Journal entry is dated above all else; the date is what files it under
`Journal/YYYY/MM/` and orders it on the time axis.

- `date`, the entry's date, `YYYY-MM-DD`.
- `mood`.
- Foreign-key lists (slugs): `people`, `organizations`, `projects`, `areas`, `resources`.
- `images`, links into `Images/YYYY/MM/` for any embedded image.
- `tags`.

## Folder note versus flat

Most notes are a single file: one `.md` with its front matter and body, sitting directly
in its bucket. People, Organizations, Resources, and Journal entries are always flat this
way. People and Organizations especially are never nested; one record, one file.

Projects and Areas may instead be a **folder note**, where the entity owns a folder named
for its slug and the note itself is the index file inside it (a file matching the folder
name, or `INDEX.md`). This earns its keep only when the entity grows its own supporting
material (sub-notes, attachments, working files) that belongs together. The schema does
not change. A folder-note Project carries the same Project front matter as a flat one; the
folder is a container, not a new entity type.

Choose flat by default. Promote a Project or Area to a folder note when, and only when, it
has accumulated enough of its own files that keeping them in one folder is clearer than
scattering them. Do not pre-build empty folders.

## Archive is a folder, not a schema

When an item finishes or goes dormant it moves to `Archive/<type>/`, mirroring the active
bucket it came from. This move is the whole of archiving as front matter is concerned.

The Archive adds no keys and changes no schema. An archived Project is a Project; an
archived Area is an Area; each keeps its own front matter exactly as written. The only
front-matter change archiving may make is setting a closing field the schema already owns,
such as a Project's `completed_date` or `status: done`. Scorpio leaves a tombstone
wikilink at the old location so links into the note never break, and the database mirror
still reads the note under its own type because the `type` key did not change. There is no
`archived: true` flag and no separate Archive schema to learn. The folder is the record of
the move; the note stays itself.

## Related

- `[[GL-001-naming]]`, how slugs are formed; slugs are what foreign-key fields store.
- `[[SOP-002-database-mirror]]`, the keys here become the database columns there.
- `[[Team-Knowledge/Templates/INDEX]]`, the template each bucket's notes start from.
