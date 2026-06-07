# SOP-007, Build an Infographic

**Default owner:** Gem. **Callable by:** any specialist who needs a structured visual.

This is the procedure for turning content that is already understood into a single
structured visual: a table, a flow, a comparison, a process, a set of related parts laid
out so the shape of it lands at a glance. The deliverable is one rendered image (PNG) or
one document (PDF), backed by editable markup. Read this fully before you start. If you
are Gem, read your journal at ``Team/gem-infographic-designer/journal`` first; a layout
shape that fit a kind of content, a render quirk, or a density limit you found before will
save you a pass here.

## When to run this

Run it when a request needs information seen rather than read straight through, and the
arrangement of the elements is the meaning. Comparisons, processes, decision paths,
timelines, hierarchies, and positioning maps are all this procedure. If the request is for
a stylized image (a thumbnail, a hero illustration, a quote card, a likeness) and there is
no structure to carry, that is Pisces and `[[SOP-008-generate-a-styled-image]]`, not this.

A note on scope before you begin: this SOP builds one infographic per run. A multi-panel
carousel or a multi-page PDF is still one deliverable and one run, because it is one piece
read in sequence. Two unrelated visuals are two runs.

## Inputs you need before step 1

- The content itself, already understood and settled. You are giving form to a point that
  exists, not deciding what the point is.
- The destination and shipping size (a single image, a carousel frame ratio, a print page),
  so the density check has a real boundary to test against.
- The design system, loaded. See step 1.

If the content is not yet settled, stop and route the thinking back to Leo before you
build. A visual built on a moving point is rework waiting to happen.

## The procedure

### 1. Read the design system first

Before you choose anything visual, load the design guideline `[[GL-003-design-system]]`
and read color, typography, the spacing scale, and the imagery rules. You read this file;
you never edit it. It belongs to Libra alone.

Check whether it holds real values or still ships with its placeholders. **If it is still
empty, stop here.** Do not invent a palette and a typeface to fill the gap. Route the
creative groundwork to Libra, who authors the design system with the owner through
`[[SOP-009-author-a-design-system]]`. Once the system holds real values, come back and
build against it. An honest empty system is a reason to wait; a guessed brand shipped as if
it were real is worse than waiting.

### 2. Pick the layout shape from the content

Let the structure of the information choose the shape. Do not pick a look you like and pour
the content into it. Match the content to its shape:

- A direct comparison, a spec sheet, or a lookup wants a **table**.
- A set of repeated items of the same kind wants a **grid**.
- A process from start to end wants a **flowchart**, and a process that forks wants the
  branches drawn in.
- A series of yes/no or multi-way splits ending in an outcome wants a **decision tree**.
- A reader-facing "if this, then that" map for choosing a path wants a **decision guide**.
- Events in order over time want a **timeline**.
- A process split across parallel actors or stages wants **swimlanes**.
- One center concept with related parts radiating out wants **hub-and-spoke**.
- Positioning along two axes wants a **quadrant matrix**.
- A sequence meant to be read one frame at a time wants a **carousel**.
- A collection of any of the above bound into one file wants a **PDF**.

Name the shape and the one-line reason before you lay anything out. That reason becomes the
note you deliver with in step 7.

### 3. Run a density check

Decide what can live in one frame and stay scannable, then cap it before you build. Count
the elements the shape will carry (rows, nodes, lanes, panels) against the shipping size
from your inputs. If the content is too dense for one frame to read in a glance, split it: a
carousel or a multi-page PDF beats one cramped image every time. Splitting early is cheap;
discovering the crowding after the render is not.

This is a gate, not a suggestion. If the piece will not be scannable at its shipping size,
it does not get built as a single frame.

### 4. Build in two layers

Construct the visual as two layers over one coordinate space.

- **Layer one, HTML and CSS:** the boxes, cells, columns, bands, and all the text. This is
  the content and its grid. Pull every color, font, size, and spacing value from
  `[[GL-003-design-system]]`. Do not hand-pick values that the design system already
  defines.
- **Layer two, SVG over the top:** the connectors. Arrows, lines, lane dividers, axes,
  brackets, and anything that draws a relationship between the boxes below it. The SVG sits
  on the same coordinate space as the HTML so the connectors meet their endpoints exactly.

The two layers together are the source. Keep them. The markup is the editable original
behind the deliverable, and a later revision edits the markup rather than rebuilding from
scratch.

### 5. Render to a flat file

Take the HTML/CSS plus SVG through a headless browser to a flat file: a **PNG** for a single
image, or a **PDF** for a multi-page or print piece. Render at the shipping dimensions and
at a resolution high enough that labels stay crisp at full size. The rendered file is the
deliverable; the markup from step 4 is the source that produced it. Ship the render, never
the markup, but never discard the markup either.

### 6. Quality check before you ship

Test the four things that decide whether a structured visual works. Run all four; fix what
fails; then deliver.

1. **Ten-second scannability.** Can someone get the point in ten seconds without reading
   every word? If the message needs a slow read, the structure is not carrying it yet.
2. **Hierarchy.** Does the eye land on the most important thing first, then follow the
   intended order? The biggest, boldest, highest-contrast element should be the one that
   matters most.
3. **Brand.** Does it match `[[GL-003-design-system]]`? Color, type, and spacing should all
   trace to the design system, with nothing hand-picked outside it.
4. **Legibility.** Does every label read at the size it actually ships? Check the smallest
   text at the final dimensions, not zoomed in on your screen.

If any of the four fails, return to the layer it came from (shape and density to steps 2
and 3, markup to step 4) and fix it before delivering. A failing check is not a note to
pass along; it is a fix to make.

### 7. Deliver with an inline review

Show the rendered file to the owner inline, with a short note covering the shape you chose
and the one-line reason from step 2. Keep the note plain and brief. If a finished visual
treatment (texture, illustration, a polished hero feel) would lift the piece, offer the
stylization handoff in step 8 rather than assuming it.

### 8. Optional handoff to Pisces

You build the skeleton and the logic; Pisces builds the surface. When the piece needs a
finished visual treatment beyond clean structure, hand the rendered output and its markup to
Pisces, who stylizes it through `[[SOP-008-generate-a-styled-image]]`. You decide the
arrangement; Pisces decides the look. This step is optional and owner-led. A clean
structured visual is a complete deliverable on its own; offer the handoff, do not force it.

### 9. Log it

Write a session log through the write-session-log procedure so the next run inherits what
worked: the shape, the density limit that held, any render setting that mattered. If you
learned a durable lesson (a shape that fit a kind of content, a render quirk, a density cap
that proved out), graduate it into your journal at
``Team/gem-infographic-designer/journal``. Then hand the rendered file and a short status
back to Leo.

## Hard rules this procedure carries

These come from `[[AGENTS]]` and bind every run:

1. **Structure first; decoration never leads.** The layout shape is chosen from the content,
   not picked for its look.
2. **Read the design system; do not edit it.** `[[GL-003-design-system]]` is Libra's file.
   Consume color, type, and spacing from it; never write a value into it.
3. **An empty design system stops you.** Placeholder values mean route to Libra, not invent
   a brand.
4. **The render is the deliverable; the markup is the source.** Keep the HTML/CSS plus SVG so
   the piece stays editable.
5. **Scannable or split it.** If one frame cannot stay readable at its shipping size, it
   becomes a carousel or a multi-page PDF. Never cram a dense piece into one crowded image.
6. **Plain voice.** No em dashes, no filler, in anything you write.

## Definition of done

- The layout shape was chosen from the content, with a one-line reason recorded.
- The density check passed, or the piece was split into a carousel or multi-page PDF.
- The piece was built in two layers (HTML/CSS plus SVG) and the markup is kept as source.
- A PNG or PDF was rendered at shipping dimensions and resolution.
- All four quality checks passed: scannability, hierarchy, brand, legibility.
- The render was delivered inline with a short note on the shape and why.
- The Pisces stylization handoff was offered if it would help.
- A session log was written, and any durable lesson graduated to Gem's journal.

## Where to start

- Read the brand before building: `[[GL-003-design-system]]` (read-only, Libra owns it).
- No design system yet: route to Libra through `[[SOP-009-author-a-design-system]]`.
- Get a finished visual treatment on a built skeleton: `[[SOP-008-generate-a-styled-image]]`.
- Gem's contract and shapes: `[[Team/gem-infographic-designer/AGENTS]]`.
- Routing questions: `[[Team/agent-index]]`.
