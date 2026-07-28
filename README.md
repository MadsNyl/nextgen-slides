# nextgen-slides

**Build polished, self-contained HTML slide decks — then iterate on them live in a browser editor where you point at an element, type a change, and an agent applies it.**

`nextgen-slides` is an [agent skill](https://github.com/vercel-labs/skills) for Claude Code (and other coding agents). It teaches the agent a disciplined, content-first workflow for making presentations as a single `.html` file: nail the words on a plain canvas, lock one styled reference slide, then roll that look across the deck — all previewed live in a local visualizer.

Every deck is one file, inline CSS/JS, zero runtime dependencies, and a self-scaling 1920×1080 stage that renders identically in a browser, an editor, or a projector.

---

## Install

```bash
npx skills add MadsNyl/nextgen-slides
```

That drops the skill into `.claude/skills/` (add `-g` for `~/.claude/skills/`, so it's available in every project). Then just ask your agent:

> _"Make me a slide deck about …"_ · _"Build an HTML presentation for …"_ · _"Open the slides so I can edit them."_

---

## The live editor

The skill ships a dependency-free **visualizer**: a local browser tool that serves your deck next to a side panel. Double-click any text to edit it in place, single-click an element to leave a comment for the agent, and batch your requests in the panel — each one tracks live from **Queued → Working → Done ✓** as the agent applies it, while the deck live-reloads as edits land.

![The nextgen-slides slides editor](docs/screenshots/slides-editor.png)

```bash
node .claude/skills/nextgen-slides/visualizer/bin/slides-viz.js launch deck.html
```

---

## …and HTML videos

The same skill also builds **videos** — self-contained motion-graphics as a single HTML file, driven by a deterministic timeline engine (one master clock over the Web Animations API), so they render live in the browser with no export step. Open one in the editor and the panel automatically switches to a **video UI**: a transport bar with play/pause, a frame-accurate **scrubber**, **speed** control, and a replay button. Comments capture the exact **timecode**, so you can tell the agent _"tighten this at 0:13."_

![The nextgen-slides video editor](docs/screenshots/video-editor.png)

Two video references ship with the skill — a motion-graphics explainer and a stat-driven hype reel — built the same self-scaling 1920×1080 way as the decks. The editor detects the deck type automatically: a deck exposing `window.videoDirector` opens the video editor; everything else opens the slides editor.

---

## Template gallery

Ten reference decks ship with the skill — each commits hard to a single visual **and** thematic direction, so there's a strong starting point for almost any talk. Below: the first three slides of each.

### 1 · Editorial Serif — _The Art of the Opening Line_
Literary keynote. Navy & gold, Fraunces + Newsreader, big italic pull-quotes.
<p>
<img src="docs/screenshots/editorial-serif-1.png" width="32%" /> <img src="docs/screenshots/editorial-serif-2.png" width="32%" /> <img src="docs/screenshots/editorial-serif-3.png" width="32%" />
</p>

### 2 · Bold Signal — _State of Remote Work 2026_
Brutalist, high-contrast. Black/white + electric red, giant numerals.
<p>
<img src="docs/screenshots/bold-signal-1.png" width="32%" /> <img src="docs/screenshots/bold-signal-2.png" width="32%" /> <img src="docs/screenshots/bold-signal-3.png" width="32%" />
</p>

### 3 · Warm Paper — _The Third Wave of Coffee_
Calm print feel. Cream paper, terracotta, Instrument Serif, hairline rules.
<p>
<img src="docs/screenshots/warm-paper-1.png" width="32%" /> <img src="docs/screenshots/warm-paper-2.png" width="32%" /> <img src="docs/screenshots/warm-paper-3.png" width="32%" />
</p>

### 4 · Electric Studio — _Halo, an Ambient AI Notetaker_
Neon product keynote. Near-black, mint/violet glows, gradient hero.
<p>
<img src="docs/screenshots/electric-studio-1.png" width="32%" /> <img src="docs/screenshots/electric-studio-2.png" width="32%" /> <img src="docs/screenshots/electric-studio-3.png" width="32%" />
</p>

### 5 · Swiss Grid — _Principles of Good Typography_
International Typographic. White, red accent, visible grid, Archivo.
<p>
<img src="docs/screenshots/swiss-grid-1.png" width="32%" /> <img src="docs/screenshots/swiss-grid-2.png" width="32%" /> <img src="docs/screenshots/swiss-grid-3.png" width="32%" />
</p>

### 6 · Retro Memphis — _The Golden Age of Arcades_
Playful 80s. Pastel shapes, squiggles, thick borders, tilted cards.
<p>
<img src="docs/screenshots/retro-memphis-1.png" width="32%" /> <img src="docs/screenshots/retro-memphis-2.png" width="32%" /> <img src="docs/screenshots/retro-memphis-3.png" width="32%" />
</p>

### 7 · Terminal Mono — _Anatomy of a Data Breach_
Hacker terminal. Phosphor green on black, window chrome, scanlines.
<p>
<img src="docs/screenshots/terminal-mono-1.png" width="32%" /> <img src="docs/screenshots/terminal-mono-2.png" width="32%" /> <img src="docs/screenshots/terminal-mono-3.png" width="32%" />
</p>

### 8 · Botanical — _Rewilding Your Backyard_
Nature editorial. Deep forest green, sage, botanical line art.
<p>
<img src="docs/screenshots/botanical-1.png" width="32%" /> <img src="docs/screenshots/botanical-2.png" width="32%" /> <img src="docs/screenshots/botanical-3.png" width="32%" />
</p>

### 9 · SaaS Pitch — _Ledgerly Series A_
Investor deck. Deep indigo, blue→violet gradient, generous whitespace.
<p>
<img src="docs/screenshots/saas-pitch-1.png" width="32%" /> <img src="docs/screenshots/saas-pitch-2.png" width="32%" /> <img src="docs/screenshots/saas-pitch-3.png" width="32%" />
</p>

### 10 · Vintage Press — _The Night the Lights Went Out_
Vintage broadsheet. Aged paper, masthead, drop caps, columns.
<p>
<img src="docs/screenshots/vintage-press-1.png" width="32%" /> <img src="docs/screenshots/vintage-press-2.png" width="32%" /> <img src="docs/screenshots/vintage-press-3.png" width="32%" />
</p>

---

## How it works

The skill drives a **content-first, style-later** workflow in gated stages:

1. **Interview** — a short round of questions: purpose, audience, angle, length.
2. **Outline** — the agent scaffolds a plain white content canvas and opens it in the editor; you refine the words together, live.
3. **Reference slide** — once the content is settled, the agent styles *one* slide and iterates on it until you confirm the look.
4. **Propagate** — the locked style rolls across every slide.
5. **Iterate** — propagate isn't the finish line. The agent stays in the live loop, refining the deck with you until you hit **Continue** to close the editor.

The visualizer, the outline canvas, and the finished deck all share the same contract (`.slide` / `.active` / `window.goToSlide` / a computed `#counter`), so live editing works identically at every stage. Videos follow the parallel `window.videoDirector` timeline contract.

## Repository layout

```
nextgen-slides/
├─ README.md
├─ docs/screenshots/            # gallery + editor images
└─ skills/
   └─ nextgen-slides/
      ├─ SKILL.md               # the skill definition the agent reads
      ├─ references/            # 10 deck templates + 2 video templates + starters + guides
      │  ├─ editorial-serif.html · bold-signal.html · warm-paper.html · …   (decks)
      │  ├─ motion-explainer.html · bold-signal-video.html                  (videos)
      │  ├─ deck-template.html · outline-template.html
      │  ├─ stage.css · style-presets.md · animation-patterns.md
      └─ visualizer/            # dependency-free live editor (slides + video)
         ├─ server.js · sdk.js · bin/slides-viz.js
         └─ ui/                 # shared editor-core.js + editor.css, two shells
```

## Using a template directly

You don't have to go through the agent — the templates are standalone:

```bash
cp skills/nextgen-slides/references/swiss-grid.html deck.html
# edit deck.html, keeping the .slide structure + script block
open deck.html          # ← / → or space to navigate
```

## License

MIT
