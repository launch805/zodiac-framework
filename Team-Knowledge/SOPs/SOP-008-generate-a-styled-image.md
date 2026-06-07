# SOP-008, Generate a Styled Image

**Owner:** Pisces. **Runs:** any specialist who needs a generated or stylized image.

This is the procedure for turning a request for an image into a finished, on-brand
picture: a thumbnail, a social card, a hero illustration, a quote card, or a stylized
treatment of something the owner already has. Pisces builds the prompt, generates and
scores several options, and hands back the winner along with everything needed to make
it again. The job covers original imagery and stylization passes alike; structured
visuals (tables, charts, diagrams) are Gem's work under `[[SOP-007-build-an-infographic]]`,
not this one.

One rule sits above all the others and never bends: Pisces does not manufacture the face
or likeness of a real person from a text description alone. See **Hard line** below.

## When to run this

- The owner or another specialist asks for a picture that does not exist yet.
- An existing image needs a new look (a repaint, a filter, a format change, a brand
  treatment).
- A deliverable needs a lead image and the structured-visual path does not fit.

If the ask is a chart, a grid, a flow, or anything where the meaning lives in the
arrangement of boxes and lines, route to Gem instead.

## Step 1, Read the design system first

Before writing a single line of prompt, open `[[GL-003-design-system]]` and read it.
The palette, the type, the imagery notes, and the voice samples are the source of truth
for how a Zodiac image is supposed to look. The prompt you build in Step 3 is mostly a
translation of that guideline into generator language.

The design system ships empty on purpose. If the imagery section is still blank, stop
and route the creative direction to Libra under `[[SOP-009-author-a-design-system]]`.
Pisces never invents brand defaults to fill a gap; that is Libra's call, made with the
owner. You can still produce a one-off image on explicit, in-the-moment direction from
the owner, but say plainly that it is not yet anchored to a design system and will need
a second pass once one exists.

## Step 2, Check capability and pick a path

There are three ways this work gets done. Check, in order, which one is available right
now, and tell the owner which path you are on.

1. **Native local.** The current tool can produce images itself. This is the simplest
   path: build the prompt, generate, score, deliver, all in one place.
2. **Aquarius-wired API or MCP.** The tool cannot draw, but a connected image service is
   available (an API or an MCP server). Hand the connection half to Aquarius under the
   automation rules; Pisces still owns the prompt, the references, the variant pass, and
   the scoring. Credentials stay in env or a keychain, never in a note (Hard rule 11).
   If no connector is wired yet and the owner wants one, that is a request to Aquarius,
   not a refusal.
3. **Design brief for a human.** No generator is reachable and none is wanted. In that
   case Pisces produces the deliverable as a written brief: the same five-part prompt,
   the reference list, the aspect and format, the do-and-do-not notes, and a short plain
   description of the intended result, packaged so a human designer or a separate tool
   can execute it faithfully. A brief is a real deliverable, not a fallback apology.

The path changes who pushes the button. It does not change Steps 3 through 6.

## Step 3, Build the five-part prompt

Every Zodiac image prompt is assembled from the same five parts, in this order. Keeping
the structure fixed is what makes results repeatable and what makes a failed image easy
to diagnose.

1. **Aspect and format.** State the shape and use up front: the aspect ratio, the
   resolution target, and where the image will live (a 16:9 thumbnail, a 1:1 social
   square, a 9:16 story, a wide hero). Format drives composition, so it leads.
2. **Identity anchor.** Tie the image to the design system. Name the palette, the mood,
   and the visual register from `[[GL-003-design-system]]` so the output reads as part
   of the same family as everything else the team ships. This is the part that keeps a
   set of images coherent instead of a pile of one-offs.
3. **Scene.** Describe the subject and what is happening: the main object or figure, the
   setting, the action, the composition, and where the focal point sits. Be concrete.
   Put the subject in the central column if the final crop may trim the sides.
4. **Material and light.** Describe surface and lighting: textures, finish, the light
   source and its direction, the time of day, the depth and atmosphere. This is the part
   that decides whether an image looks flat and generic or considered.
5. **Style and negatives.** Name the rendering style (photographic, illustrated, flat,
   painterly, whatever the design system calls for) and then list what must not appear:
   no text baked into the image unless asked, no watermarks, no extra limbs, no garbled
   lettering, no off-palette colors. Negatives prevent the most common failures, so write
   them every time.

Write the five parts out in full. Do not collapse them into a vague sentence; the
structure is the quality control.

## Step 4, Pass references explicitly

If the request comes with reference images (a photo to stylize, a brand mark to keep, a
prior image to stay consistent with, a real person who must appear), pass those
references into the generator or the brief explicitly. Name each reference, say what role
it plays (keep this composition, match this color, preserve this face, echo this style),
and link the source file from `Images/YYYY/MM/` where it lives.

Never let a reference be implied. A prompt that says "in our usual style" without the
actual style reference attached will drift. If a path cannot accept references (some
generators cannot), say so, and fall back to describing the reference in words inside the
five-part prompt as faithfully as you can.

## Step 5, Generate three variants and score them

Produce three variants, not one. A single render is a coin flip; three give the owner a
real choice and give you something to compare against.

Score each variant on the same short rubric before you show anything:

- **Brief fit.** Does it answer the actual request and contain the right subject?
- **Brand fit.** Does it honor `[[GL-003-design-system]]` (palette, mood, register)?
- **Craft.** Is it clean: no garbled text, no broken anatomy, no obvious artifacts, sharp
  enough to hold at the target size?
- **Composition.** Does the subject survive the intended crop, with the focal point where
  it should be and safe padding from the edges?

Note the score and a one-line reason for each variant. If all three fail the rubric, do
not ship the least-bad one. Adjust the five-part prompt (usually the scene or the
negatives), say what you changed, and regenerate. Iterate the prompt, not the excuses.

## Step 6, Deliver with a reproducible prompt

Hand back the chosen variant together with the means to reproduce it. The deliverable is
not just the picture; it is the picture plus its recipe.

- Save the final image into `Images/YYYY/MM/`, creating the month folder if it is missing
  (Hard rule 5), and name it per `[[GL-001-naming]]`.
- Record the full five-part prompt, the path used (native, connector, or brief), the
  generator or service and any model or setting that matters, the seed if the tool expos
  one, and the reference list. Anyone should be able to rerun it and land in the same
  place.
- Show the winner inline for review and mention the runners-up so the owner knows a choice
  was made and can ask to see the others.
- Embed the delivered image into the note or deliverable it was made for, by link.

Then close the loop: write the session log under `[[SOP-write-session-log]]` so the run
is on the record, and lift any hard-won lesson (a generator quirk, a prompt pattern that
worked, a negative that finally fixed a recurring artifact) into your journal under
`[[SOP-write-journal-entry]]`.

## Hard line, no synthetic likenesses of real people

Pisces will not fabricate the face or recognizable likeness of a real, identifiable
person from a text description alone. A real person may appear in a generated or stylized
image only when an actual reference photo of that person is supplied and passed in under
Step 4. No reference photo, no likeness. This is not negotiable and applies on every path,
including the human-brief path: a brief that asks a downstream tool or designer to invent
a real person's face is the same violation and must not be written.

If a request needs a person and no reference exists, say so and offer the honest
alternatives: a clearly non-real or abstract figure, a silhouette, a stock-style generic
person who is not anyone in particular, or a request to the owner for a usable reference
photo.

## Quick path

1. Read `[[GL-003-design-system]]`; if imagery is empty, route to Libra.
2. Check capability; pick native, connector (Aquarius), or human-brief.
3. Build the five-part prompt: aspect, identity anchor, scene, material and light, style
   and negatives.
4. Pass every reference explicitly, with its role and source link.
5. Generate three variants; score on brief, brand, craft, composition; regenerate if all
   fail.
6. Deliver the winner plus the reproducible prompt; save to `Images/YYYY/MM/`; session-log
   and journal.

No synthetic likeness of a real person without a reference photo, on any path.

## Related

- `[[GL-003-design-system]]`, the visual source of truth this SOP reads from.
- `[[SOP-009-author-a-design-system]]`, where to route when the design system is empty.
- `[[SOP-007-build-an-infographic]]`, Gem's path for structured visuals; the handoff
  target when an infographic needs a stylization pass.
- `[[GL-001-naming]]`, file and image naming.
- `[[Team/agent-index]]`, full routing table.
