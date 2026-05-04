# Книжен Кабинет · AI Author Studio

A single-file, browser-based writing studio for authors — six AI agents (Developmental Editor, Line Editor, Beta Reader Personas, Hook Optimizer, Continuity Editor, Marketing Suite) running directly against the Anthropic Claude API.

Built from a Bulgarian-language software spec for *Сърца в облаците* — a memoir.

## Run it

Open [`index.html`](index.html) in any modern browser, or use the live deploy via GitHub Pages.

You'll need an [Anthropic API key](https://console.anthropic.com/settings/keys). The key stays in your browser's localStorage and is sent only to `api.anthropic.com`.

## What's inside

**Six agents, all streaming:**
- ◇ **Developmental Editor** — JSON scores (overall · pacing · character · prose), strengths, improvements, one action; three depth modes
- ☯ **Line Editor** — word-level diff view, per-edit rationale, voice-match score, one-click apply
- ☼ **Beta Reader** — three reader personas with reactions, questions, would-continue verdicts
- ✦ **Hook Optimizer** — three alternative openings (in-medias-res / image-led / voice) with one-click apply
- ∞ **Continuity Editor** — checks the current chapter against the rest of the book for timeline / character / motif contradictions
- ♛ **Marketing Suite** — back cover · 30/60/90 social calendar · PR pitches · Amazon SEO

**Author tools:**
- Live sensory-density meter (sight / sound / smell / taste / touch words per 100, BG + EN)
- Cliché detector
- 6-step writing protocol with free-write timer and rotating prompts
- Auto-save with history snapshots, restorable
- Per-chapter scores persisted with the manuscript
- Markdown export per chapter or full manuscript
- BG ↔ EN UI toggle
- Multi-book support (4 books seeded from the spec)
- Keyboard shortcuts: `Ctrl+,` settings · `Ctrl+E` export · `Ctrl+/` workflow

## Stack

- Single static `index.html` — no build step
- React 18 + Babel standalone (CDN)
- Tailwind CSS (CDN)
- Anthropic Messages API with `anthropic-dangerous-direct-browser-access` header for direct browser streaming
- LocalStorage for all state (chapters, drafts, scores, history, settings)

## License

MIT
