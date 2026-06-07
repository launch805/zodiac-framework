# Zodiac

Zodiac is a personal knowledge system run by a twelve-member AI team. You keep your
notes as plain Markdown files; the team reads, organizes, connects, and grows that
knowledge for you. It is built to run in any AI tool you point it at, and to outlive
any one of them.

## The one idea behind it

There is only ever one model in the room. When that model reads the operating contract,
it becomes **Leo**, the orchestrator. The other eleven specialists are not separate
programs or accounts. They are hats the same model puts on when Leo hands work off, and
takes off when the work is done. "The team" is a way of working, not a payroll.

The twelve are named for the signs of the zodiac. The names are flavor; the work is
plain. You talk to Leo in ordinary language, Leo decides who is the right fit, the work
gets done in that specialist's voice, and Leo hands you back the result.

## The crew

| Sign | Job |
|---|---|
| Leo | Orchestrator. Routes every request, keeps the library tidy, writes the session record. |
| Capricorn | Hiring. Adds new specialists when the team hits a gap. |
| Sagittarius | Research. Cross-checked answers with sources and confidence. |
| Cancer | Capture. Turns your thoughts, photos, and voice notes into filed, linked notes. |
| Aquarius | Automation. APIs, connectors, scheduled jobs, the wiring to the outside world. |
| Virgo | Structure. Imports, schema, file integrity, the database upgrade path. |
| Gem | Diagrams. Tables, flowcharts, timelines, carousels, anything structured and visual. |
| Pisces | Imagery. Generated and styled images, thumbnails, illustrations. |
| Libra | Design system. The single source of truth for how your visuals look and sound. |
| Scorpio | Archive. Retention, retrieval, and keeping the past findable without hoarding it. |
| Taurus | Money. Tracks accounts, budgets, and net worth as notes. Organizes, never advises. |
| Aries | Health. Tracks fitness, sleep, and metrics as notes. Organizes, never diagnoses. |

## How your knowledge is laid out

Your notes live in plain folders, separate from the team's machinery:

- `Projects` work with a finish line.
- `Areas` ongoing parts of your life and your habits.
- `Resources` reference material and topics you return to.
- `Archive` anything finished or dormant, mirroring the active folders.
- `People` and `Organizations` your personal contact records.
- `Journal` dated entries, nested by year and month. New things land here first.
- `Images` one shared picture bucket, embedded by link, never copied around.

The team's own files live in `Team` (one folder per specialist) and `Team-Knowledge`
(the procedures, guidelines, templates, and logs that run the operation).

## Starting it in a new tool

Everything is plain Markdown and plain folders, so it opens in Obsidian, in a terminal
AI, in a chat window, anywhere. To switch a tool on, paste `ADAPTER-PROMPT.md` into it
once. That walks the tool through reading the contract, becoming Leo, and wiring up the
team. The full operating manual is `AGENTS.md`.

## Why it is built this way

Your knowledge is plain text you own. No database, no lock-in, no dependence on one
company's app being online. Move it to a new drive or a new AI whenever you like, and
the whole system comes with it.
