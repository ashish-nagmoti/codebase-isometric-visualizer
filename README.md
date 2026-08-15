# System Map

An interactive isometric "blueprint" diagram of a codebase — real routes,
functions, models, and tables extracted straight from source (never
invented), rendered as cross-hatched isometric cubes on a khaki-and-ink
technical-drawing canvas. Click any block to drill into its actual
internals; the sub-scenes carry real topology, not decoration — a
hub-and-spoke by file, or a genuine foreign-key relationship web where
that data exists.

Built as a [Claude Code](https://claude.com/claude-code) skill. Point it
at a codebase and it produces a single self-contained HTML file — no
server, no build step, no dependencies at runtime.

Visual direction inspired by [this post](https://x.com/fleetingbits/status/2088016749849682120?s=20)
from [@fleetingbits](https://x.com/fleetingbits) on X.

![System view](screenshots/01-system-view.png)

## What makes this different from a generated architecture diagram

Every number on the page is real, pulled from the source with `grep`/file
reads, not summarized from memory:

- The header stats (routes, tables, tests, lines of code) are computed
  from the actual repository.
- Every block's "Structure" panel lists real function signatures, real
  endpoint paths, real table columns — grepped, not guessed.
- Clicking into a block opens a sub-scene of that block's actual
  contents. For a database layer, that means every table becomes its own
  cube and the lines between them are **real foreign keys**, extracted
  from the ORM models — not a stylized flowchart standing in for "these
  things are probably related."

![PostgreSQL relationship web — 30 tables, 40 real foreign keys](screenshots/02-relationship-web.png)

Clicking an individual item inside a sub-scene pins its full detail —
code, kind, and which block it belongs to — in the side panel:

![Sub-item detail on click](screenshots/03-subitem-detail.png)

The right-hand panel also carries a two-tab written explainer — what the
system does, and how it's actually built — written in plain, specific
prose, not marketing copy:

![What it does panel](screenshots/04-panel-what-it-does.png)

## Features

- **Isometric cube diagram** — stats header, grouped legend, pan/zoom, a
  "Resume the Flow" animation that traces one request through the
  system's real primary path.
- **Click to go inside** — every block with real internal structure opens
  a sub-scene of its own, rendered with the same cube engine, not a
  different visual language.
- **Real topology inside sub-scenes** — hub-and-spoke by file/group by
  default; a genuine relationship graph (e.g. actual foreign keys) where
  that data exists and has been verified.
- **Click an item for full detail** — kind, exact signature/path, and
  parent block, pinned in the side panel.
- **Self-contained output** — one HTML file, font embedded as a data URI,
  no external requests, works from a plain `file://` URL or any static
  host.

## Using it as a Claude Code skill

Copy `skill/` into your project's `.claude/skills/system-blueprint/`
(or your user-level skills directory):

```
your-project/
  .claude/
    skills/
      system-blueprint/
        SKILL.md
        template.html
```

Then ask Claude Code to build one — e.g. *"give me a system blueprint of
this codebase"* — or invoke it directly if your setup supports slash
commands: `/system-blueprint`.

`SKILL.md` is the full methodology: how to gather real data before
touching the template, how to fill in each data section, how to embed a
font, a verification checklist, and a list of specific bugs (pointer
capture swallowing clicks, cube-height collisions, missing charset →
mojibake) worth checking for before calling it done.

`template.html` is a working, tested engine with the original DesignOps
example still in place as a reference for the exact data shapes expected
— copy it and replace the marked `DATA` section with your own codebase's
real content. The rendering/interaction engine below that marker is
codebase-agnostic and shouldn't need to change.

## Using it standalone

`index.html` at the repo root is the live example — the actual DesignOps
backend + frontend, mapped. Open it directly in a browser, or serve it:

```bash
python -m http.server 4173
# → http://localhost:4173
```

## Design notes

The palette (khaki ground, black ink linework, cross-hatched cube faces)
was built to match the isometric-diagram style in
[@fleetingbits's original post](https://x.com/fleetingbits/status/2088016749849682120?s=20) —
deep Prussian blueprint blue was the first pass, later revised to match
that reference exactly once that became the explicit ask. The engine
reads every color through CSS custom properties, so a different visual
direction is a token swap, not a rewrite — see `SKILL.md` for what's
safe to change vs. what to leave alone.

## License

MIT — see [LICENSE](LICENSE).
