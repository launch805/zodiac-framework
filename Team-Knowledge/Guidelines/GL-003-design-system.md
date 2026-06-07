# GL-003, Design System

The design system is the single source of truth for what the owner's work looks like and
sounds like. It holds the identity, the colors, the type, the spacing, the imagery, and
the voice in one place, so every visual deliverable the team makes is built against the
same agreed look instead of someone's guess in the moment.

This guideline has one editor, Libra, and two readers, Gem and Pisces. Libra writes it
through a guided session with the owner. Gem reads it before building an infographic.
Pisces reads it before generating an image. No one else writes it, and the two readers
never edit it. When a value here needs to change, the change goes through Libra.

## This file ships empty on purpose

Every section below ships with placeholder values and nothing pretending to be real. That
is the design, not an oversight. An empty slot is honest: it says plainly that no decision
has been made yet. A fake default is dangerous, because the team treats whatever sits here
as the owner's choice and builds on it. A guessed primary color becomes the brand by
accident, and three deliverables later no one remembers it was a guess.

So nothing here gets a value until the owner decides it. The placeholders are written as
`TBD` or as bracketed prompts like `[primary color hex]`. They mark the shape of the
answer without pretending to be the answer. Libra fills them in through the authoring
procedure, `[[SOP-009-author-a-design-system]]`, one section at a time, and every filled
value carries a one-line intent note saying why it was chosen.

If you are reading this file to check or build a deliverable and a section is still all
placeholders, that section has no standard yet. Do not invent one. Route the work to Libra
through Leo so the section gets filled with the owner in the room. An audit against an
empty section produces false confidence, which is worse than no audit at all (see
`[[SOP-010-audit-design-compliance]]`).

## How to read this file

- A value in plain text with an intent note beneath it is **settled**. Treat it as the
  agreed rule and build to it.
- A `TBD` or a `[bracketed prompt]` is **empty**. No decision exists. Do not build against
  it; route to authoring instead.
- Colors are named by their **job**, not their hue, so the team asks for `primary` and
  never has to guess which blue. The same holds for type roles and spacing steps.
- The six sections are filled in order, because each later choice leans on the ones before
  it. Identity frames color and type. Color and type frame imagery. Voice reads back
  against the whole.

---

## 1. Identity

Who the work is for and the feeling it should carry. This section frames every choice that
follows, so it settles first.

- **Audience.** `TBD`, the person this work is made for, described so a stranger could
  picture them.
  - Intent: `[why this audience shapes the look]`
- **Core feeling.** `TBD`, the one feeling a piece should leave behind.
  - Intent: `[why this feeling and not a neighboring one]`
- **Character.** `TBD`, one line on the brand's character (steady or bold, plain or
  ornate, warm or cool).
  - Intent: `[why this character fits the audience and feeling]`
- **Never feels like.** `TBD`, what the work should never come across as.
  - Intent: `[the trap this rule keeps the team out of]`

---

## 2. Color palette

A token table. Each color is named by the job it does, given one exact value, and tied to
a short note on its job. Nothing outside this table is an approved brand color once the
table is filled. Until then, every row is empty and there is no approved color yet.

| Token | Value | Job | Intent note |
|---|---|---|---|
| `primary` | `[primary hex]` | The color that carries the brand. | `TBD` |
| `accent` | `[accent hex]` | Emphasis and action, set against the primary. | `TBD` |
| `surface` | `[surface hex]` | Backgrounds and panels the content sits on. | `TBD` |
| `text` | `[text hex]` | Default body-text color. | `TBD` |
| `success` | `[success hex]` | Status: a good or completed state. | `TBD` |
| `warning` | `[warning hex]` | Status: caution or a pending state. | `TBD` |
| `danger` | `[danger hex]` | Status: an error or a destructive action. | `TBD` |

Rules for this table once it is filled:

- Every color used in a deliverable must resolve to a token here. A near-miss value
  (close but not exact) counts as drift, not a match.
- Add a status color only if the work actually needs it. An empty status row stays empty
  rather than getting a guessed hue.
- Never put dark text on a dark surface. When the `text` and `surface` values are settled,
  Libra records the safe pairings so the contrast rule is concrete and not left to feel.

---

## 3. Typography

The typefaces and the size scale. Each step in the scale is tied to a use, so the team
picks a step by what it is for rather than by eyeballing a pixel size.

- **Display and heading face.** `TBD`, the typeface that carries headings and display.
  - Intent: `[why this face for headings]`
- **Body face.** `TBD`, the typeface that carries running text. It may be the same as the
  heading face.
  - Intent: `[why this face for body, or why one face does both]`
- **Weight and case rules.** `TBD`, any weight or letter-case rules that are part of the
  look (for example, headings in a single heavy weight, body in regular).
  - Intent: `[what these rules protect]`

### Type scale

Each step names a size and the job it does. Sizes are placeholders until the owner sets
them.

| Step | Size | Used for | Intent note |
|---|---|---|---|
| `display` | `[size]` | The largest text: hero lines and covers. | `TBD` |
| `heading` | `[size]` | Section titles and headings. | `TBD` |
| `body` | `[size]` | Running text and captions of normal length. | `TBD` |
| `caption` | `[size]` | The smallest text: labels, footnotes, fine print. | `TBD` |

A short scale the team reuses beats a long one nobody remembers. Add a step only when a
real use calls for it.

---

## 4. Spacing

A small set of spacing steps the team reuses for padding, gaps, and margins, so layouts
stay even instead of being measured by hand every time. Spacing builds from one base unit;
every step is a multiple of it.

- **Base unit.** `TBD`, the unit all spacing builds from.
  - Intent: `[why this base]`

| Step | Size | Used for | Intent note |
|---|---|---|---|
| `tight` | `[size]` | The smallest gap: inside a label, between paired items. | `TBD` |
| `default` | `[size]` | The everyday gap between elements. | `TBD` |
| `section` | `[size]` | The break between sections or major blocks. | `TBD` |

Keep the set small and reused. A layout that lands on these steps reads as deliberate; one
that invents a new gap each time reads as drift.

---

## 5. Imagery

The style of pictures the brand favors and the ones it avoids. These answers become the
brief Pisces builds from and the checklist Gem reads, so they are written as specifics, not
as "clean and modern."

- **Mood.** `TBD`, the feeling a picture should carry.
  - Intent: `[why this mood matches the identity]`
- **Treatment.** `TBD`, photographic or illustrated, bright or muted, close or wide.
  - Intent: `[why this treatment]`
- **Favor.** `TBD`, what to look for in a shot (subject framing, light, composition).
  - Intent: `[why these traits earn a place]`
- **Avoid.** `TBD`, what to keep out (styles, crops, clichés the brand rejects).
  - Intent: `[why these are out]`

Framing rules, once set, live here too: how a subject is placed in the frame, how much an
image may be cropped to fill a window, and where text may and may not sit over a picture.
These are what `[[SOP-010-audit-design-compliance]]` checks an image against.

---

## 6. Voice

Short writing samples that show the tone in practice. Samples teach the team more than
adjectives do, so this section is built from real sentences the owner approves, not from a
list of tone words.

- **Tone in a phrase.** `TBD`, the tone named in a few words (plain and direct, warm and
  brief, and so on).
  - Intent: `[what this tone is doing for the audience]`
- **Voice samples.** Two or three short passages, in the owner's words, that sound right.
  - Sample 1: `[approved sentence]`
  - Sample 2: `[approved sentence]`
  - Sample 3: `[approved sentence]`
- **Never says.** `TBD`, words or moves the brand never makes.
  - Intent: `[why these are off-limits]`

When this section is filled, copy across every deliverable should read as though one person
wrote it. Until it is filled, there is no approved voice to match, only the team's standing
plain-voice rule.

---

## Who touches this file

- **Libra** is the only editor. Libra fills and revises every section with the owner
  through `[[SOP-009-author-a-design-system]]`, and never pre-populates a value alone. See
  `[[Team/libra-design-system-architect/AGENTS]]`.
- **Gem** reads this file before building an infographic and pulls its tokens from the
  color, type, and spacing sections. If those sections are empty, Gem routes back to Libra
  rather than guessing. See `[[SOP-007-build-an-infographic]]`.
- **Pisces** reads this file before generating an image and builds from the imagery and
  voice sections. If those are empty, Pisces routes back to Libra. See
  `[[SOP-008-generate-a-styled-image]]`.

## Related

- Filling this file: `[[SOP-009-author-a-design-system]]` (Libra, guided session).
- Checking work against this file: `[[SOP-010-audit-design-compliance]]` (Libra, read-only
  report).
- Naming and numbering conventions: `[[GL-001-naming]]`.
- Front-matter and entity rules: `[[GL-002-frontmatter]]`.
- Routing table: `[[Team/agent-index]]`.
