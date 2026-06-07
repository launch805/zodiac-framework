# GL-001 Naming

A standing rule everyone on the team reads. Names are how a plain-Markdown vault stays
navigable without a database. If every file, folder, and link follows the same shape,
wikilinks resolve, indexes stay tidy, and nothing collides by accident. This
guideline is the single home for those rules. When in doubt about what to call something,
this file decides.

## The slug is the unit

Every file and concept folder is identified by a **slug**: a short, lowercase, hyphenated
handle that doubles as the filename and the wikilink target.

Slug rules, all required:

- Lowercase only. No capitals anywhere in a slug.
- Words joined by single hyphens. One hyphen between words, never two in a row.
- ASCII letters and digits only. Strip accents (cafe, not the accented form), drop
  punctuation, and transliterate anything non-ASCII down to plain letters.
- No spaces, ever. A space in a working title becomes a hyphen in the slug.
- No leading or trailing hyphen, and no leading "untitled" filler. If a source has no
  real title, derive one from its content instead of leaving a placeholder.

So `Quarterly Budget Review` becomes `quarterly-budget-review`, and a note dropped in as
`Untitled - meeting notes` becomes something descriptive like `weekly-team-sync-notes`.

## Deriving a slug from a title

1. Read the real subject of the note, not whatever the source tool auto-named it.
2. Lowercase the whole thing.
3. Replace every run of spaces or punctuation with a single hyphen.
4. Transliterate non-ASCII characters to their closest plain-letter form, then drop
   anything that does not survive.
5. Trim hyphens off both ends.
6. Keep it short. Aim for the few words that actually identify the thing. A slug is a
   handle, not a sentence.

Lead with the descriptive part. The words that tell you what the file is come first, so
the file sorts and reads usefully on its own.

## Dated files carry an ISO prefix

Anything that belongs to a moment in time (journal entries, session logs, audit reports,
deliverables, dated snapshots) starts with an ISO date prefix in `YYYY-MM-DD` form,
followed by a hyphen, then the descriptive slug:

```
2026-06-07-quarterly-budget-review.md
2026-06-07-design-compliance-audit.md
```

The ISO order is deliberate: it sorts chronologically by plain alphabetical sort, so a
folder of dated files lines up in time order on its own. Put the date at the **front** for
time-series files like journal and logs. For a knowledge note that simply happens to
mention a date, keep the descriptive slug first and leave the date out of the name. Dates
in the name are for things that are fundamentally about when they happened.

Concept notes (a Project, an Area, a Resource, a Person, an Organization) are not dated
files. They get a bare descriptive slug with no date prefix.

## Date and image folders nest by month

Journal, Images, and session logs nest under `YYYY/MM/`. The writing specialist creates
the month folder if it is missing. Everything else (concept folders) stays flat: one file
per concept, no nesting of ideas inside other ideas. See [[AGENTS]] for the folder map.

```
Journal/2026/06/2026-06-07-morning-pages.md
Images/2026/06/2026-06-07-budget-chart-01.png
Team-Knowledge/session-logs/2026/06/2026-06-07-close-session.md
```

## The specialist folder pattern

Each specialist lives in `Team/<sign>-<role>/`. The folder name is the lowercase sign
name, a hyphen, then a short role slug:

```
Team/leo-orchestrator/
Team/capricorn-hiring/
Team/sagittarius-research/
Team/virgo-structure/
```

Specialists hired beyond the core twelve are named for other celestial bodies (a star, a
constellation, a moon), and follow the same `<name>-<role>` shape. The cosmic flavor is
cosmetic; the slug rules are not.

## INDEX is always capitalized

Hub files are named `INDEX.md`, in full uppercase, everywhere they appear. This is the one
deliberate exception to lowercase filenames. The capitalization makes the index files jump
out in any file list and signals that they are generated or curated hubs, not ordinary
notes. Never write `index.md` or `Index.md`.

## Numbered artifacts: SOP, WS, GL

Three families of operations files carry a type code and a three-digit number:

- `SOP-NNN` single-specialist procedures.
- `WS-NNN` multi-specialist workstreams.
- `GL-NNN` standing guidelines.

The full filename is the code, the number, then a descriptive slug, all hyphen-joined:

```
SOP-001-hire-a-specialist.md
WS-002-import-knowledge.md
GL-001-naming.md
```

Rules for the numbers:

- Always three digits, zero-padded. `001`, not `1`.
- Numbers are assigned in sequence and **never skipped** when filling the next slot.
  Capricorn (or whoever is numbering) takes the next free number in the family.
- A reserved gap is allowed only when it is recorded on purpose. Numbers `SOP-003`
  through `SOP-006` are intentional gaps held for future specialists. An intentional,
  documented reservation is not the same as an accidental skip.
- The number, once assigned, is permanent. It is the stable wikilink target even if the
  descriptive slug is later reworded.

Reference a numbered file by its code in a wikilink: `[[SOP-001-hire-a-specialist]]` or,
where the team has agreed on short forms, `[[GL-001-naming]]`.

## Image filenames

Images live in `Images/YYYY/MM/` and follow a dated, descriptive, numbered pattern:

```
YYYY-MM-DD-<descriptive-slug>-NN.<ext>
2026-06-07-budget-chart-01.png
2026-06-07-team-offsite-photo-03.jpg
```

The two-digit sequence at the end (`-01`, `-02`) keeps a set of related images from the
same day in order and prevents collisions. Extensions are lowercase (`png`, `jpg`, `svg`,
`pdf`). Images are embedded by link from the note that uses them, never duplicated into
multiple folders.

## Collision qualifiers

Two notes can legitimately resolve to the same slug (two different people both named Sam
Lee, two budget reviews on the same day). The local file always wins and nothing is
silently overwritten, so on a collision you **add a qualifier** rather than replace:

- Add the smallest distinguishing word that tells the two apart, joined by a hyphen:
  `sam-lee-design` and `sam-lee-finance`.
- For two dated files on one day, add a sequence or a topic word:
  `2026-06-07-budget-review-am` and `2026-06-07-budget-review-pm`.
- Never resolve a collision with a bare number tacked on for its own sake (`-2`) when a
  meaningful word is available. A qualifier should mean something.

Imports rename on collision rather than overwrite, and merges stop on a collision for a
human to settle. That is the no-silent-overwrites rule from [[AGENTS]] applied to names.

## Forbidden characters

Filenames and slugs use lowercase ASCII letters, digits, and hyphens. The following are
forbidden in any name:

- The em dash and the en dash. Anywhere in the system the team writes, these are out.
  Use a plain hyphen in slugs, and periods or parentheses in prose.
- The forward slash and backslash. A slash means a folder boundary to the filesystem, so
  it can never sit inside a single name.
- The colon. It breaks paths on some systems and reads as a drive separator on others.
- Other shell- and path-hostile punctuation: `* ? " < > |` and leading dots.
- Spaces. Covered above, repeated here because it matters: a space becomes a hyphen.

If a working title contains any of these, transliterate or drop them during slug
derivation. The slug that lands on disk is always clean.

## Wikilink conventions

Cross-references are `wikilinks` that point at a slug, never at a file path and never
at a copy of the content. One home per fact; everything else links to it.

- Link by slug, not by path. `[[quarterly-budget-review]]`, not a folder route to the
  file. The vault resolves the slug wherever it lives.
- Link numbered artifacts by their code-and-slug name: `[[WS-001-daily-journaling]]`.
  The permanent number makes the link survive a later rewording of the descriptive part.
- A foreign-key reference in front matter stores the **slug**, not the human title (see
  [[GL-002-frontmatter]]). Prose in the body links with `[[ ]]`; structured fields hold
  the bare slug.
- Use display text when the slug reads awkwardly in a sentence:
  `[[quarterly-budget-review|the Q2 review]]`.
- Do not invent a link to a file that does not exist as a way of naming it. A stub note is
  created deliberately by the capturing specialist, then linked.

## In short

Lowercase hyphenated ASCII slugs. ISO date prefix on things that are about a time. Flat
concept folders, month-nested date folders. `<sign>-<role>` for specialists. `INDEX.md`
in capitals. Three-digit `SOP`/`WS`/`GL` numbers with no accidental skips. Dated, numbered
image names. Meaningful qualifiers on collisions. No em dashes, slashes, or colons in any
name. Wikilink by slug, store slugs in front matter. Naming questions that this file does
not answer go to Leo.
