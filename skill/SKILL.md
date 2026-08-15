---
name: system-blueprint
description: Generate an interactive isometric "blueprint" diagram of a codebase — real routes/functions/models/tables extracted from source (never invented), rendered as cross-hatched isometric cubes with a stats header, grouped legend, and a two-tab explainer panel. Clicking a block drills into a sub-scene showing its actual internals with real topology — hub-and-spoke by file, or a genuine foreign-key relationship web where that data exists. Use when the user asks for an architecture diagram, system map, or codebase visualization, or shows a reference image of an isometric/technical-blueprint diagram and asks for "something like this" for their project.
---

# System Blueprint

Produces a single self-contained HTML file: an isometric cube diagram of a
codebase's real architecture (khaki/parchment, black ink, cross-hatched
cube faces — a technical-blueprint aesthetic), with a stats header, a
grouped legend, a two-tab "What it does / How it's built" panel, and
click-to-drill-down sub-scenes showing each block's actual internals with
real topology drawn between them, not a decorative flowchart.

Built and hardened against a real production codebase (FastAPI + Postgres
backend, Next.js frontend) across several iterations — `template.html` in
this skill's directory is the tested, working result. Reuse it; don't
rebuild the engine from scratch.

## The one rule that matters

**Every number and every struct entry comes from actually reading the
target codebase — grep and Read, not memory or plausible-sounding
guesses.** The whole point of this artifact is that it's trustworthy detail,
not decoration. If you can't verify a fact about the codebase, cut it
rather than approximate it.

## Process

1. **Gather real data first, before touching the template.** Depending on
   the stack, this typically means:
   - Backend routes: `grep -oE '@router\.(get|post|patch|put|delete)\("[^"]*"'` per router file (adapt the decorator pattern to the framework).
   - Function signatures: `grep -E "^(async )?def "` per service/module file (or the language's equivalent).
   - Models + foreign keys: `grep -n "^class \|ForeignKey"` (or the ORM's equivalent) — this is what powers the one block that gets a *real* relationship web (see below).
   - Frontend components: `Glob`/`ls` the components directory, note what each one actually does by opening a few, don't guess from filenames alone.
   - Counts: total files, LOC (`find ... | xargs wc -l`), test count, commit count (`git log --oneline | wc -l`).
   Prefer a research subagent or your own Grep/Read calls; either way, land on a table of real facts before writing a single line of the diagram's data.

2. **Copy `template.html`** to a scratch location. Do not edit the bundled
   copy in place — treat it as the reference implementation.

3. **Fill in the DATA section** (marked with `DATA` / `END DATA` comments
   in the file) with the target codebase's real content:
   - `GROUPS` — the legend's section headers (e.g. "The Request Cycle", "Supporting the Cycle"). Design these around the target codebase's actual shape, not DesignOps's — a data pipeline, a mobile app, a monorepo all cluster differently.
   - `BLOCKS` — one entry per subsystem. Each needs `code` (short, ALLCAPS), `label`, `group`, isometric `col`/`row`, `size` (`sm`/`md`/`lg`/`xl`/`xxl`, controls cube height), `desc` (one sentence, shown on hover), `detail` (3-6 key/value pairs, shown in the side panel), `tech` (1-2 paragraphs of real implementation narrative — a specific bug you hit and fixed, a real design decision and why, not generic description), and `struct` (the drill-down content — see below).
   - `struct` entries: `{ kind, text, note?, group? }`. `kind` is a short tag shown on the mini cube face (`GET`, `fn`, `table`, `class`, `file`...). `text` is the exact real signature/route/name. `group` clusters entries under a sub-heading in both the side panel and the drill-down scene (omit `group` only for single-item blocks).
   - `rel` (optional, put this on at most one or two blocks — the ones with real inter-entity relationships, e.g. a database or a type/module dependency graph): an array of `[textA, textB]` pairs matching `struct` entries' exact `text` values. This draws a genuine relationship web instead of the default hub-and-spoke. Only add this where the relationship is real and verified (e.g. actual foreign keys) — don't invent connections for visual effect.
   - `CONNECTIONS` — top-level lines between blocks. Mark the primary request/data-flow path's edges with `true` (third array element) so `CYCLE_PATH` + the flow animation can trace them.
   - `CYCLE_PATH` — the ordered list of block `code`s that "Resume the Flow" / "Trace One Step" animate through. Pick the single most representative end-to-end path through the system.
   - `STATS` (in the header-building section) — 5-6 real numbers, same spirit as the reference image's header (repository name, a size metric, a count, a test/quality metric, an "engines/integrations" honesty check if relevant).
   - `PANEL_WHAT` / `PANEL_HOW` — the two tabs' prose. Write these last, once you've actually built the diagram and know what's true. Mirror the voice: plain, confident, specific — name real files and real numbers, use `<span class="hl">` for 2-3 genuinely load-bearing facts per section, not decoration.

4. **Palette**: the bundled template's khaki/parchment/black-ink palette
   was chosen to match a specific reference image the user provided. If
   the user hasn't shown a reference or asked for that exact look, it's
   still a reasonable, distinctive default — but if they want something
   different, only the CSS custom properties in `:root` need to change
   (`--ground`, `--ink`, `--face-top/left/right`, `--accent`, etc.); the
   geometry and interaction code reads everything through those tokens.

5. **Embed a real font as a data URI** — the CSP blocks live font CDN
   requests, and local files have no CDN access either. Fetch a variable
   webfont and splice it into the `__FONT_BASE64__` placeholder:
   ```bash
   curl -s "https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&display=swap" \
     -A "Mozilla/5.0" -o font.css
   # extract the single "latin" woff2 URL (same file serves all requested weights
   # as a variable font — download just that one), then:
   curl -s -o font.woff2 "<that url>"
   base64 -w0 font.woff2 > font.b64
   node -e "
     const fs = require('fs');
     const html = fs.readFileSync('template.html', 'utf8');
     const b64 = fs.readFileSync('font.b64', 'utf8').trim();
     fs.writeFileSync('output.html', html.replace('__FONT_BASE64__', b64));
   "
   ```
   Any real monospace or paired display/body face works — pick one that
   fits the subject, don't default to the same one every time without
   thinking about it.

6. **Verify with Playwright before showing the user anything** — render
   the file (`file://` is fine for local iteration), screenshot it, and
   at minimum:
   - Click every block once; confirm no console/page errors and the panel
     content isn't `undefined` or suspiciously short.
   - For any block with `struct`, click it, confirm the sub-scene renders
     cubes (not overlapping/off-canvas), hover a cube for the tooltip,
     click a cube and confirm the panel shows that specific item, click
     the generated "back to `<CODE>`" link, then Esc to confirm a full
     exit to the system view.
   - Click "Trace One Step" and "Resume the Flow"; confirm they animate
     across the *system* view and do **not** trigger a drill-down.
   A visual-only check is not enough — several real bugs in the reference
   build only showed up under actual click/keyboard interaction (see below).

7. **Host it the way the user actually wants.** Don't assume a Claude
   Artifact is wanted — ask or infer from context. For a local file:
   `python -m http.server <port> --bind 127.0.0.1` from the file's
   directory is enough; report the URL. `<meta charset="utf-8">` must be
   the literal first line of the file for local hosting (see pitfalls).

## Known pitfalls (each one cost a real debugging pass — don't repeat them)

- **Cube-height collisions.** Two adjacent blocks (by `col`/`row`) with a
  big `size` gap between them (e.g. `sm` next to `xxl`) can visually
  swallow the shorter one — the taller cube's silhouette extends up and
  over it. Give blocks with a big height difference extra `col`/`row`
  separation, or narrow the size gap. Verify by clicking every block, not
  by eyeballing the screenshot — occlusion can look fine as a static image
  and still make the smaller block unclickable.
- **The pan-drag handler swallows clicks on new interactive elements.**
  The canvas's `pointerdown` listener starts a drag-to-pan on anything
  that isn't explicitly excluded. Every new clickable class you add
  (a back button, the drill-down cubes, anything else) **must** be added
  to that exclusion guard, or `setPointerCapture` will silently redirect
  its pointer events to the canvas and the element's own click handler
  will never fire. The insidious part: a synthetic `dispatchEvent(new
  MouseEvent('click'))` bypasses pointer capture and will make the
  handler look correct in a quick test — only a real `page.click()` /
  real pointer sequence exposes the bug. Test with real clicks.
- **Missing charset declaration → mojibake.** A Claude Artifact's publish
  wrapper injects a charset automatically; a raw local HTML file does not.
  Any real em-dash, curly quote, middot, or arrow character in the source
  renders as garbled bytes (`â€"` etc.) without an explicit
  `<meta charset="utf-8">` as the literal first line of the file. Always
  include it, always put it first.
- **Don't invent `rel` (relationship) data.** It's tempting to draw lines
  between struct entries for visual density. Only do it where you've
  actually verified the relationship (e.g. grepped the real foreign
  keys) — a fabricated dependency graph undermines the one thing this
  artifact is supposed to be: trustworthy.

## Files in this skill

- `template.html` — the full engine + a worked DesignOps example. Copy,
  don't edit in place.
