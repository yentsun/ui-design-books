# UI Design Books

A collection of self-contained UI design books, one directory each. No build
step, no dependencies.

## Books

| Book | What it is |
|---|---|
| [`glyph/`](glyph/) | **Glyph** — a console-inspired UI theme rendered in JetBrains Mono on a Solarized palette. Square edges, hairline rules, ASCII meters, native Web Components. |

## Add a book

- **One directory per book** at the repository root — `glyph/`, `next-book/`, …
- **One self-contained `index.html`** per book: fonts, styles and custom
  elements inlined, so it works offline and needs no build.
- **Link it from the root `index.html`** and add a row to the table above.
- **Serve locally** from the repository root with `npx serve .` — the landing
  page and every book load from there.
- A book that grows its own versioned library gets split into its own repository.

## Usage

Each book is fully self-contained. To browse the collection locally:

```bash
npx serve .                 # then visit http://localhost:3000/ and /glyph/
```

No build step, no dependencies, works offline.

## Glyph

Glyph treats the terminal as a design language, not a gimmick:

- **One typeface, everywhere.** JetBrains Mono with ligatures. The mono grid is the point —
  numbers align, ASCII art holds, every surface reads like a console.
- **Solarized, tokenized.** A monochrome base scale carries structure; eight accents carry
  meaning. Nothing hard-codes a hex — components read semantic CSS variables
  (`--bg`, `--rule`, `--text-em`, `--accent`, …) that remap between light and dark.
- **Three independent dials on the root element.** Theme, accent, and density are plain
  `data-*` attributes; set them once and every token cascades.
  - `data-theme` — `light` | `dark`
  - `data-accent` — `blue · cyan · green · yellow · orange · red · magenta · violet`
  - `data-density` — `compact` | *(unset = normal)* | `comfortable`
- **Square and hairline.** No rounded corners, no drop shadows — borders and color do the work.
- **Opt-in flourish.** A CRT scanline + vignette overlay is available but never on by default.

### What's in the book

A single, self-contained `index.html` documents the system with **live Web Component
specimens**, copy-paste **HTML/JS snippets**, and **props tables** for each component:

- **Foundations** — Color (base scale, accents, semantic tokens), Typography, Theming
- **Components** — Buttons · Avatars (`Avatar` / `PersonCell`) · Status badges · Tags ·
  Form elements (search, select, checkbox/radio/switch) · Dropdown · Tabs · KPI tiles ·
  Progress · Tables · Modals · Photo cards

Use the controls in the top bar to flip theme / accent / density / CRT — the whole book
responds exactly as a real app would at runtime.

### Tokens at a glance

```css
/* reach for semantic tokens — never a raw hex */
.panel {
  background: var(--bg-alt);
  border: 1px solid var(--rule);
  color: var(--text-em);
}
```

| Token | Role |
|---|---|
| `--bg` / `--bg-alt` / `--bg-dim` | page · raised panel · subtle fill |
| `--rule` | borders & grid lines |
| `--text` / `--text-em` / `--text-mut` | body · emphasized · muted |
| `--accent` / `--accent-bg` | active accent · accent wash |

## License

MIT — see [`LICENSE`](LICENSE).
