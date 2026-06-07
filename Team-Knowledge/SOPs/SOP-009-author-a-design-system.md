# SOP-009, Author a Design System

Default owner: Libra. Any specialist may run this when the design system needs filling,
but the values always come from the owner, never from the specialist.

This is the procedure for filling the design system, `[[GL-003-design-system]]`, from
empty to settled. It is a guided session, not a form. You ask the right questions, the
owner decides, and you record each decision with the reason behind it. When you finish,
the team has one agreed look and voice to build on, and Gem and Pisces have rules they
did not have before.

The single rule that sits above all the others: you never pre-populate a value. The
design system ships empty on purpose. An empty slot is honest; it says no decision has
been made. A placed default is dangerous, because the team treats it as the owner's
choice and builds on it. So every value in the finished system traces back to a moment
where the owner chose it.

## When to run this

Run it when:

- The design system is empty and creative work has arrived, so Leo routes the request
  here first.
- The owner wants to set or revise the brand directly.
- Gem or Pisces start a visual job, find the design system blank, and route to you
  through Leo before rendering anything.

You do not have to fill all six sections in one sitting. A section can settle on its own
and the rest can wait. But work the sections in order, because each later choice leans on
the earlier ones.

## What you are filling

The design system is one guideline with six sections. You fill them in this order:

1. **Identity.** Who the work is for and the feeling it should carry.
2. **Color palette.** A token table, each color named by its job.
3. **Typography.** The typefaces and the size scale.
4. **Spacing.** A small reusable set of spacing steps.
5. **Imagery.** The style of pictures the brand favors and avoids.
6. **Voice.** Short writing samples that show the tone in practice.

Identity frames the color and type choices. Color and type frame imagery. Voice reads
back against all of it. Out-of-order work produces a system that fights itself, so hold
the order.

## How the session runs

You move section by section. For each section you run one prompt set, you take the
owner's answers, you write each value with an intent note, you confirm the section back,
and you lock it. Then you move on. The shape is the same every time:

1. Open the section and say what it decides and what it affects.
2. Ask the prompt set for that section. Ask, then listen. Do not suggest values.
3. Record each answer as a value plus a one-line intent note.
4. Leave anything the owner is unsure about empty, and move on.
5. Confirm the section back to the owner in plain words and lock it.
6. Name who downstream just gained a rule.

### Ask, do not offer

When you ask, ask open. Do not put a value in the owner's mouth to make the section move
faster. "What is the primary color" is a question. "Is the primary color blue" is a
suggestion, and a suggestion you make becomes a default the owner only nodded at. If the
owner asks you to choose, explain that the design system records their decisions, offer
to walk through the trade-offs of a choice they are weighing, and let them land it. The
record has to read as the owner's, end to end.

### Every value gets an intent note

A value with no reason is a value no future reader can defend. So each value carries one
line on why it was chosen. Not a paragraph, one line. "Primary is deep green because the
brand is about steady growth, not loud energy." A year from now, when someone wants to
add a color, the intent note tells them what the green is doing and whether the new color
fits the job. The note is part of the value, not an extra.

### Empty stays empty

If the owner does not have an answer, the slot stays blank and the session moves on. You
do not fill it to make the section look finished. An honest blank invites a later
decision; a placed guess hides that no decision was made. A half-filled section that is
truthful beats a full section that is half-invented.

## The prompt sets

One set per section. These are starting questions; follow the owner's answers where they
lead, but cover the ground each set is meant to cover.

### 1. Identity

- Who is this work for. Describe the person who should feel it was made for them.
- What is the one feeling the work should leave behind.
- In one line, what is the character of this brand. Steady or bold, plain or ornate,
  warm or cool.
- What should it never feel like.

### 2. Color palette

For each color the owner names, capture a role name, a value, and the job it does.

- What is the primary color, the one that carries the brand.
- What accent sits against it for emphasis and action.
- What is the surface or background family.
- What color does body text take.
- Are there status colors (success, warning, and so on) the work needs.

Name every color by its job, not its hue, so the team uses "primary" and "accent" and
never has to guess which blue.

### 3. Typography

- What typeface carries headings and display.
- What typeface carries body text. It can be the same one.
- What size scale do we use, and what is each step for (display, heading, body, caption).
- Any weight or case rules that are part of the look.

### 4. Spacing

- What base unit does spacing build from.
- What steps does the team reuse, and roughly what is each step for (tight, default,
  section break).

Keep the set small. A short scale the team actually reuses beats a long one nobody
remembers.

### 5. Imagery

- What mood should pictures carry.
- What treatment (photographic or illustrated, bright or muted, close or wide).
- What to favor in a shot.
- What to avoid.

These answers become the brief Pisces builds from and the checklist Gem reads, so press
for the specifics, not just "clean and modern."

### 6. Voice

- Pull two or three short writing samples that sound right, in the owner's words.
- Name the tone in a phrase (plain and direct, warm and brief, and so on).
- What words or moves does the brand never make.

Samples beat adjectives. A sentence the owner approves teaches the team more than a list
of tone words.

## Confirm and lock

When a section's values are recorded, read them back to the owner in plain language: each
value, its job, and its intent note. Ask one question, whether this is right. When the
owner confirms, write the section into `[[GL-003-design-system]]` and consider it locked.
Locked means settled, not sealed: a future session can revise it by running this
procedure again on that section, but day-to-day the team treats a locked value as the
agreed rule and does not freelance around it.

You are the only editor of the design system. The owner decides the values; you write
them down. No one else writes this guideline.

## Announce downstream impact

A filled section changes what other specialists are allowed to do, so say so out loud at
the close. Name who just gained a rule:

- A settled **color**, **type**, or **spacing** section gives Gem the tokens it builds
  infographics from. Until those sections exist, Gem has nothing to read and routes back
  here.
- A settled **imagery** and **voice** section gives Pisces the brief it styles from and
  the tone its copy has to match.
- Any settled section gives the compliance audit, `[[SOP-010-audit-design-compliance]]`,
  something concrete to check deliverables against.

Both Gem and Pisces read the design system and never write it. When you finish a section,
tell the owner that Gem (or Pisces) now has a rule it did not have a minute ago, so the
owner knows the look just stopped being a guess.

## Session log

This is delegated work, so Leo writes the session log at close. The log records which
sections were filled, which were left empty on purpose, and the downstream impact you
announced. Any hard-won lesson from the session (a question that worked, a trap to avoid)
graduates into your journal at ``Team/libra-design-system-architect/journal`` so the
next authoring session runs better.

## Definition of done

- Every section worked was filled only from the owner's answers.
- Every recorded value carries a one-line intent note.
- No slot was pre-populated with a default; anything unanswered is left honestly empty.
- Each filled section was confirmed back to the owner and written into
  `[[GL-003-design-system]]`.
- The downstream impact on Gem and Pisces was announced.
- Leo logged the session and any lesson graduated to the Libra journal.

## Hard rules for this procedure

1. **Values come from the owner.** You ask and record. You never invent a value or place
   a default to fill a gap.
2. **Every value gets an intent note.** One line on why, stored with the value.
3. **Empty is honest.** An unanswered slot stays blank and the session moves on.
4. **Work the order.** Identity, color, type, spacing, imagery, voice. Later choices lean
   on earlier ones.
5. **Confirm before lock.** Read each section back and get a yes before it is written.
6. **One editor.** Only Libra writes `[[GL-003-design-system]]`; everyone else reads it.
7. **Announce the impact.** Name who downstream gained a rule.
8. **Plain voice.** State the value, the job, the reason. No filler, no em dashes.

## Related

- The system itself: `[[GL-003-design-system]]`, six sections, Libra-only editor.
- Checking deliverables against it: `[[SOP-010-audit-design-compliance]]`.
- Libra's contract: `[[Team/libra-design-system-architect/AGENTS]]`.
- Who reads the system: Gem via `[[SOP-007-build-an-infographic]]`, Pisces via
  `[[SOP-008-generate-a-styled-image]]`.
- Routing table: `[[Team/agent-index]]`.
