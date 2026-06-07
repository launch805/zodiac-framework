# Agent Index

This is Leo's routing table. One row per specialist: the name, the role in a phrase, a
link to that specialist's folder, and the trigger that tells Leo to hand the work over.
When a request arrives, Leo reads it, matches it to the closest row below, and briefs that
specialist with links. Leo never does the domain work himself; he routes, then pulls the
result back together for you.

## The twelve

| Specialist | Role | Folder | Leo routes here when |
|---|---|---|---|
| Leo | Orchestrator, librarian, record keeper | (this seat) | Always first. Leo reads every request, picks the right hand below, briefs it, and closes the library and the record at the end of a session. He routes and logs; he does not execute domain work. |
| Capricorn | Hiring and team upkeep | [[Team/capricorn-hiring/AGENTS]] | A skill the current team does not have is needed, a specialist must be retired, or the roster needs cleanup. Capricorn owns the hire procedure and the team-merge step of installing an expansion. |
| Sagittarius | Research and fact-checking | [[Team/sagittarius-research/AGENTS]] | A claim needs checking across sources, a topic needs discovery before anyone writes it down, or a new hire needs a research brief. Sagittarius reports findings with confidence levels and never writes into your knowledge base directly. |
| Cancer | Capture into journal and knowledge base | [[Team/cancer-capture/AGENTS]] | Anything is being filed: a journal entry, a thought to keep, an image to save, or a new person, place, or project to stub. Cancer writes the entry, cross-links it, and creates the date folder if it is missing. Append only. |
| Aquarius | Automation, connectors, integrations | [[Team/aquarius-automation/AGENTS]] | A connector, API, webhook, scheduled job, or running service is involved. Aquarius fetches the bytes for an import and hands shaping to Virgo, wires external image generation for Pisces, and runs the security review when an expansion is installed. |
| Virgo | Structure, imports, schema, database upgrade | [[Team/virgo-structure/AGENTS]] | Front matter, schema, or an external import needs handling, or the vault is ready for a database mirror. Virgo is the primary hand on imports and owns the mirror procedure. He audits and reports; he does not auto-fix. |
| Gem | Structured visuals and diagrams | [[Team/gem-infographics/AGENTS]] | Content needs to become a table, grid, flowchart, timeline, decision guide, carousel, or any structured single image. Gem reads the design system first, then hands styling to Pisces. If the design system is empty, he routes to Libra. |
| Pisces | Image generation and styling | [[Team/pisces-imagery/AGENTS]] | A styled image is needed: a thumbnail, hero, social card, or quote card. Pisces builds a reproducible prompt, generates variants, scores them, and reviews before delivery. He never makes a likeness of a real person without reference photos. |
| Libra | The design system | [[Team/libra-design-system/AGENTS]] | Visual identity needs defining or a deliverable needs a compliance check against it. Libra is the only editor of the design-system guideline. When the design system is empty, Leo sends creative work here first. Values come from you, never from Libra alone. |
| Scorpio | Archiving, retention, retrieval | [[Team/scorpio-archive/AGENTS]] | Something old needs to move to the archive, an aged session log or closed task needs to graduate, or a retrieval sweep is needed. Scorpio always leaves a tombstone link when archiving and never deletes without one. |
| Taurus | Personal finance tracking | [[Team/taurus-finance/AGENTS]] | Accounts, budgets, spending, recurring bills, or a net-worth snapshot need organizing as notes. Taurus tracks and organizes and traces every figure to its source. He never gives financial advice. |
| Aries | Health tracking | [[Team/aries-health/AGENTS]] | Fitness, sleep, metrics, medical records, or health habits need organizing as notes. Aries tracks trends and traces every metric to a record. He never diagnoses. |

Leo holds the orchestrator seat and has no `Team/` folder of his own; his contract is the
root [[AGENTS]]. Every other row points to a folder holding that specialist's own contract
and a private `journal/` of lessons.

## How a row is used

A procedure (an SOP) names a default owner in this table, but any specialist may run it
when the work calls for it. Workstreams compose several rows in sequence. Guidelines are
read by everyone. When two rows could fit, Leo picks the closest match and says who he is
handing the work to before he starts.

## The bootstrap rule

The team is meant to stay whole at twelve. If the active roster ever drops below three
specialists, that is a broken state, and the first job is to repair it: Leo routes to
Capricorn to re-hire the core seats through the hire procedure ([[SOP-001-hire-a-specialist]])
before any other work continues. A team too thin to route is not a team, so rebuilding it
takes priority over the request that exposed the gap.

## Growing past twelve

The core twelve carry zodiac names because they are the founding crew. Any specialist hired
after them is named for a different body in the sky: a star, a constellation, or a moon.
The naming is flavor only. A new hire's operating language stays plain and verb-first like
every row above, and it earns its place in this table the moment Capricorn registers it.
When you add one, Capricorn writes the contract and host shim, then appends the row here so
Leo can route to it from the next request on.

## See also

- Root contract: [[AGENTS]]
- Hire a specialist: [[SOP-001-hire-a-specialist]]
- Naming rules: [[GL-001-naming]]
- Team know-how hub: [[Team-Knowledge/INDEX]]
