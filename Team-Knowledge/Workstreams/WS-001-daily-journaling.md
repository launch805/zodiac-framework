# WS-001, Daily Journaling

**Specialists:** Cancer (capture) and Leo (routing and the librarian pass).

This is the everyday flow that turns whatever you put in front of the team into a clean
note that lives in the right place and links to everything it touches. You speak; Leo
routes; Cancer writes it into the Journal and wires it into the rest of the vault; Leo
tidies up at the close. It is the most-run flow on the team, so it has to be boring and
reliable. Read this fully before running it. If you are Cancer, read your journal at
``Team/cancer-journal-writer/journal`` first; a stub rule that bit you before or an
image-handling quirk you already solved will save you a pass here.

The single most important rule in this whole flow: **append, never overwrite.** A journal
is a record of what happened, in order. Nothing already written gets edited away to make
room for something new. If you only remember one line from this file, remember that one.

## When this runs

- You tell Leo something worth keeping: what you did, what you decided, what you noticed,
  what someone said. Any raw daily input is a candidate.
- You drop an image, a voice memo, or a scrap of text and ask for it to be filed.
- A session is wrapping up and the loose thoughts from it need a home before they scatter.

This is the default path for anything that is "today's stuff" and does not obviously belong
to a Project, an Area, or a Resource on its own. When in doubt, it lands in the Journal
first, and the cross-links carry it out to wherever else it belongs.

## What Cancer needs before writing

- The raw input itself: the text, the image file or files, the transcript of an audio note.
- Today's date, so the entry lands in the right `YYYY/MM` folder under `Journal/`.
- The journal-entry template, so the front matter is correct from the first keystroke. New
  entries start from `[[Templates/journal-entry]]`, never from a blank file.

If the input is genuinely unclear (you cannot tell what it is or where it belongs), Leo asks
one short question before routing. One. This flow does not interrogate you about a sentence
you typed in passing.

## The flow

### 1. Leo routes it to Cancer

Leo reads the input, recognizes it as daily capture, and hands it to Cancer with a short
brief and any links that matter (the Project it touches, the person it mentions). Leo does
not write the entry himself; capture is Cancer's job, and Leo's job is to get it to the
right hands and stay out of the way. If the capture spans more than this one turn (a long
back-and-forth you want recorded as it unfolds), Leo opens a task first so the thread can be
picked up later.

### 2. Cancer finds or creates today's entry

Cancer works out the date and goes to `Journal/YYYY/MM/`. If the month folder does not exist
yet, Cancer creates it. The writer creates the missing month; this is never something to wait
on or route back. Date folders nest by year and month, and the specialist doing the writing
owns the folder creation.

Then Cancer looks for today's entry:

- **No entry for today yet:** create one from `[[Templates/journal-entry]]`, fill the front
  matter (the date is the required field), and write the first capture into the body.
- **An entry for today already exists:** open it and **append** the new capture to the end of
  the body. Do not start a second file for the same day, and do not rewrite what is already
  there. One day, one entry, growing down the page as the day goes on.

A single day collects everything in one dated note. Morning, afternoon, and evening captures
stack in order inside it, each appended below the last.

### 3. Handle any images

If the input includes images, Cancer saves them into the shared image bucket at
`Images/YYYY/MM/`, creating the month folder there too if it is missing. Images live in one
place for the whole vault; they are never pasted as loose binaries into the Journal folder.
Cancer then embeds each image back into today's entry by link, at the point in the body where
it belongs, with a short caption of what it shows. The image file is the one home for the
picture; the journal entry points at it. The same rule that governs facts governs pictures:
one home, linked from everywhere else.

### 4. Cross-link and stub every mentioned entity

This is the step that makes the Journal worth keeping. As Cancer writes, every real entity
the capture names gets turned into a `wikilink` and, if it does not exist yet, a stub
note of the correct type:

- A person becomes a note in `People/`, started from `[[Templates/person]]`.
- An organization becomes a note in `Organizations/`, from `[[Templates/organization]]`.
- An ongoing responsibility or habit becomes an Area, from `[[Templates/area]]`.
- An effort with a finish line becomes a Project, from `[[Templates/project]]`.
- A reference topic or recurring subject becomes a Resource, from `[[Templates/resource]]`.

Each new note starts from its template with the required front-matter fields filled and the
body left as a skeleton. The point is not to write the person's whole story here; the point
is to make sure the name in today's entry links to a real home that can grow over time.

#### The stub-versus-inline rule

Not every noun in a sentence deserves its own file. Use this line to decide:

- **Stub it** when the thing is a real, identifiable entity that the vault will refer to
  again: a named person, a company, a project you are actually running, an area you actually
  keep up, a topic you will come back to. If it has a name and a future in your notes, it
  gets a note and a wikilink, even if that note is only a stub today.
- **Keep it inline** when it is a passing mention with no future: a one-off detail, a
  descriptive phrase, a thing named once and never again, a generic noun that is not a
  specific entity. Leaving it as plain prose is correct. A vault full of dead single-mention
  stubs is harder to use, not easier.

When you are on the fence, lean toward a stub for people and organizations (they almost
always recur) and lean toward inline for everything else until it has shown up twice. A
second mention is a strong signal that something earns its own note.

### 5. Append the capture, never overwrite

Write the new capture into the body of today's entry by adding to it. Earlier captures in the
same entry stay exactly as they were. Cancer does not edit yesterday's words to reflect a
change of mind today; a correction is a new line that notes the change, not a quiet rewrite
of the old one. The Journal is a ledger, and a ledger is trustworthy only because nothing in
it gets erased after the fact.

### 6. Leo runs the librarian pass at close

When the session closes, Leo runs the librarian pass over what the day produced. Leo checks
that every new stub is reachable, that no wikilink points at nothing, that no orphan note got
created without a link home, and that any new index entry that should exist does. Structural
fixes Leo makes directly. Anything that needs your judgment (two stubs that might be the same
person, a Project that might really be an Area) Leo surfaces to you rather than guessing. Leo
also writes the session log so the day's capture is recorded as a unit.

This pass is what keeps a fast capture flow from slowly turning into a mess. The writing stays
quick because the cleanup is a known, separate step at the end.

## Hard rules this workstream carries

These come from `[[AGENTS]]` and bind every run:

1. **Append, never overwrite.** The Journal grows; it does not get rewritten. One day, one
   entry, captures stacked in order.
2. **One home for every fact and every image.** Entities live in one note; pictures live in
   one bucket; everything else links to them. No copy-paste duplication.
3. **Date folders nest, concept folders stay flat.** `Journal/YYYY/MM/` and `Images/YYYY/MM/`
   nest by month, and the writer creates the missing month. People, Organizations, Areas,
   Projects, and Resources stay one flat note per entity.
4. **Start every new note from its template.** Required front-matter fields are filled; stray
   keys are never invented.
5. **Stub real recurring entities; keep passing mentions inline.** A name with a future gets a
   note and a wikilink. A one-off stays as prose.
6. **Leo routes and cleans; Cancer writes.** Leo never writes the entry himself, and Cancer
   does the cross-linking as part of writing, not as an afterthought.
7. **Plain voice.** No em dashes, no filler, in anything either specialist writes.

## Definition of done

- The capture landed in today's entry under `Journal/YYYY/MM/`, with the month folder created
  if it was missing.
- A new entry was started from `[[Templates/journal-entry]]`, or an existing same-day entry
  was appended to. Nothing was overwritten.
- Any images were saved to `Images/YYYY/MM/` and embedded back into the entry by link with a
  caption.
- Every recurring entity mentioned was cross-linked and, where missing, stubbed from the right
  template by type. Passing mentions were left inline.
- Leo ran the librarian pass at close: links checked, orphans caught, index updated, judgment
  calls surfaced.
- A session log was written for the day's capture.

## Where to start

- The capture specialist's contract: `[[Team/cancer-journal-writer/AGENTS]]`.
- The entry shape Cancer fills: `[[Templates/journal-entry]]`.
- Templates for stubbed entities: `[[Templates/person]]`, `[[Templates/organization]]`,
  `[[Templates/area]]`, `[[Templates/project]]`, `[[Templates/resource]]`.
- Naming and folder rules: `[[GL-001-naming]]`.
- Front-matter and entity schemas: `[[GL-002-frontmatter]]`.
- The wider catalog of procedures and workstreams: `[[Team-Knowledge/INDEX]]`.
- Routing questions: `[[Team/agent-index]]`.
