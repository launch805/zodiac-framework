# SOP-010, Audit Design Compliance

**Owner:** Libra (the design system)
**Runs when:** A batch of visual deliverables needs to be checked against the design system, before they ship or after they are produced. Triggers include a pre-release review, a periodic sweep of `Deliverables/`, or the owner asking "do these match our look?"
**Output:** A dated audit report that lists every deliverable, its findings, and a severity for each. The report is a record, not a repair. This procedure never edits a deliverable.

This is the inspection counterpart to [[SOP-009-author-a-design-system]]. SOP-009 fills the design system in. SOP-010 measures the world against it. Both belong to Libra because both are about visual truth, but they pull in opposite directions: one writes the standard, the other holds work up to it.

## Why this is read-only

Auditing and fixing are different jobs, and mixing them hides problems. If the audit quietly corrected a wrong color, the owner would never learn that a deliverable drifted, why it drifted, or whether the source file that produced it is still drifting. So this procedure reports and stops. Remediation is a separate decision the owner makes after reading the findings, and it is handed back to whoever produced the artifact (Gem for infographics, Pisces for styled images, or the owner directly). This matches the standing rule that structure is audited, not auto-changed.

## Numbering note

Procedure numbers 003 through 006 are reserved gaps in the catalog. They are intentionally empty and are held for procedures not yet authored. Do not renumber SOP-007 and up to close the gap, and do not fill 003 to 006 as a side effect of this work. Numbers are never skipped silently and never reused; a gap that already exists stays as it is until something is deliberately slotted into it.

## Before you start

Read the design system first. Open [[GL-003-design-system]] and load all six sections:

1. **Identity.** The core of the brand: name treatment, logo usage, any rules about clear space and what may sit next to the mark.
2. **Color palette.** The token table. Each named token maps to one exact value. This is what "on-brand color" means; nothing outside the table is approved.
3. **Typography and scale.** Approved typefaces, weights, and the size steps that are allowed.
4. **Spacing scale.** The allowed spacing steps for padding, gaps, and margins.
5. **Imagery style.** How photos and generated images should look and be framed.
6. **Voice samples.** How words in a deliverable should sound.

If GL-003 still ships empty (its honest default state, see [[GL-003-design-system]]), there is nothing to audit against. Stop and tell the owner the design system has no values yet, then route the work to [[SOP-009-author-a-design-system]] so Libra can fill it in a guided session. An audit with no standard produces false confidence, which is worse than no audit. Do not invent a standard to measure against.

## Step 1, Inventory the deliverables

Decide the scope with the owner if it is not already fixed: a single folder, a named project's outputs, or everything new in `Deliverables/` since the last audit. Then build the inventory.

- List every visual artifact in scope. Capture for each: the file path, what it is (infographic, styled image, social graphic, document cover, and so on), who produced it, and the date.
- Do not open any file for editing. Read only.
- If a deliverable has versioned siblings, audit the current version and note which one that is, so a later reader knows exactly what was checked.

The inventory is the spine of the report. Every item on it gets a row in the findings, even the ones that pass clean.

## Step 2, Run the per-deliverable checklist

Take one deliverable at a time. For each, walk the same six checks, in this order, and write down what you see against what GL-003 requires. Check, do not correct.

1. **Identity.** Is the mark present where it should be, used at an approved size, with its required clear space, and not altered or recolored?
2. **Color.** Does every color in the piece resolve to a token in the palette table? Flag any value that is close-but-not-exact, since near-misses are the most common drift and the easiest to overlook.
3. **Typography.** Are the typefaces, weights, and sizes drawn from the approved set and scale? Flag substituted fonts and off-scale sizes.
4. **Spacing.** Do paddings, gaps, and margins land on the spacing scale? Flag cramped edges and ad-hoc spacing.
5. **Imagery.** Does any photo or generated image match the imagery style and framing rules? Flag letterboxing, wrong crop, off-style treatment, or a subject placed where the design system says it should not be.
6. **Voice.** Does the text in the piece match the voice samples in tone and length?

Record a short, specific note for each check. "Heading uses a font outside the approved set" is useful. "Looks off" is not. Cite the exact GL-003 token or rule the deliverable departs from, so the finding is traceable and the owner can act on it without guessing.

## Step 3, Classify severity

Every finding gets one severity. Keep the scale to three levels so the report stays decisive.

- **Blocker.** The piece misrepresents the brand or breaks a hard identity or legibility rule: wrong logo, an unapproved color used as a primary, text that cannot be read. A blocker means do not ship as is.
- **Should-fix.** A real departure that a careful viewer would notice but that does not break the brand: an off-scale heading, spacing that ignores the scale, a near-miss color in a secondary role.
- **Minor.** A small inconsistency worth noting for polish, with low impact on its own.

A deliverable with no findings is marked **clean**. When several findings stack on one deliverable, the deliverable carries the highest severity among them, and the individual findings keep their own levels underneath.

## Step 4, Write the dated audit report

Write one report per audit run. Name it with an ISO date prefix per [[GL-001-naming]] and save it as a deliverable so it is timestamped and findable. The report contains, in order:

- **Header.** Audit date, who ran it (Libra), the scope that was audited, and the version of GL-003 it was measured against.
- **Summary.** Counts by severity and a one-line verdict: how many deliverables are clean, how many carry blockers, how many are otherwise.
- **Findings table.** One row per deliverable from the inventory, with its path, its overall severity, and its individual findings each tagged with severity and the GL-003 rule it cites.
- **Notes.** Any pattern worth surfacing, such as a single wrong color value showing up across many pieces, which usually points at a shared source file or template that should be corrected at the root.

Do not include fixes you applied, because you applied none. The report may suggest a remediation path per finding, but it stops at suggestion.

## Step 5, Surface to the owner

Hand the report up. Leo brings it to the owner with the headline first: the verdict and the blocker count, then the link to the full report. Do not bury a blocker in a long list.

The owner decides what happens next. If they choose to remediate, that is new work routed back to the producer: infographics to Gem via [[SOP-007-build-an-infographic]], styled images to Pisces via [[SOP-008-generate-a-styled-image]], and a re-audit afterward to confirm the fix. If a pattern in the report points at the design system itself being unclear or incomplete, that routes back to Libra and [[SOP-009-author-a-design-system]]. Each remediation iteration produces a new version of the deliverable rather than overwriting the audited one, so the report keeps pointing at exactly what it checked.

## Step 6, Log it

Close with a session log per the write-session-log procedure: what was audited, the verdict, the report path, and any follow-up tasks opened for remediation. If a recurring drift taught a durable lesson (a particular color token that keeps getting mistyped, a layout template that keeps producing off-scale spacing), lift it into Libra's journal so the next audit starts already watching for it.

## Hard rules for this procedure

- **Never auto-fix.** This procedure reads and reports. It does not edit a deliverable, ever.
- **Measure against GL-003 only.** No personal taste, no invented standard. If the design system is empty, route to SOP-009 instead of guessing.
- **Every deliverable gets a row,** including the clean ones. Silence is not a result.
- **Cite the rule.** Each finding names the exact GL-003 token or section it departs from.
- **Reserved gaps stay reserved.** Procedure numbers 003 to 006 are intentionally empty; do not fill or renumber them as part of this work.

## See also

- [[GL-003-design-system]] the standard this audit measures against
- [[SOP-009-author-a-design-system]] how the standard gets filled in
- [[SOP-007-build-an-infographic]] producer of infographic deliverables (Gem)
- [[SOP-008-generate-a-styled-image]] producer of styled-image deliverables (Pisces)
- [[GL-001-naming]] naming and numbering conventions
