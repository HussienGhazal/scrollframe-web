# scrollframe-web

A lightweight, **bilingual LTR/RTL (English & Arabic)** editorial and cinematic web skill for AI coding agents — engineered for strict CSP security, cross-browser scroll-driven motion, and automated browser QA.

Built by [Hussien Ghazal (Aalij.dev)](https://aalij.dev) · MIT Licensed.

---

## Why This Skill Exists

Most web-builder prompts and skills assume LTR-only English layouts, rely on external demo video CDNs that break CSP headers, and trigger `animation-timeline` reveals that leave blank sections on browsers without full support.

`scrollframe-web` solves those gaps with six focused, progressive-disclosure Markdown files:

| Problem in Typical AI Web Builds | How `scrollframe-web` Handles It |
|---|---|
| LTR-only layouts with broken Arabic RTL | Logical CSS properties (`inset-inline-*`, `margin-inline-*`), `--dir-sign` motion polarity, `0` positive `letter-spacing` on Arabic, `dir="ltr"` isolation for code/numbers |
| Blank sections on Safari / Firefox | Every element defaults to `opacity: 1; transform: none;`; all `animation-timeline` rules are wrapped in `@supports` + `prefers-reduced-motion: no-preference` |
| External media hotlinking & CSP failures | 3-tier zero-hotlink local media pipeline: real user assets → locally compressed `WebP`/`AVIF`/`WebM` (`ffmpeg`) → procedural CSS/SVG |
| Bloated hero video on slow mobile networks | `Mode B` paints a static `WebP` poster first (`fetchpriority="high"`) and skips autoplay on `prefers-reduced-motion`, `saveData`, or `2g`/`slow-2g` |
| Visual clutter & AI cliché spam | Max **1 signature motion moment per viewport**, max **1 accent color**, max **2 font families**, grounded copy rules |
| Unverified visual regressions | Explicit dual QA gate for **Chrome DevTools MCP** and **Playwright CLI** (`0` console errors, `0` overflow, `0` mobile tap targets `< 44px`) |

---

## Two Modes & Performance Budgets

- **Mode A — Editorial / Light Motion:** Developer portfolios, SaaS, documentation, technical case studies. Targets `LCP < 2.0s`, `CLS < 0.01`, `0 KB` video.
- **Mode B — Cinematic Storytelling:** Product launches, hospitality, food & craft, brand showcases. Targets `LCP < 2.8s`, `CLS < 0.01`, `poster <= 60 KB`, optional mobile `480p WebM <= 450 KB`.

---

## Install

### Antigravity (Global)
```bash
git clone https://github.com/HussienGhazal/scrollframe-web.git ~/.gemini/config/skills/scrollframe-web
```

### Antigravity (Workspace-Scoped)
```bash
git clone https://github.com/HussienGhazal/scrollframe-web.git .agents/skills/scrollframe-web
```

### Claude Code / Cursor / Codex
Clone this repository locally (or into your agent's skills directory) and instruct your agent:

> Read `SKILL.md` in `scrollframe-web` and follow its 5-stage workflow to build my bilingual AR/EN landing page.

---

## Repository Structure

```text
scrollframe-web/
├── SKILL.md                         # Core 5-stage workflow, activation & anti-slop rules
├── LICENSE                          # MIT License
├── README.md
└── references/
    ├── modes-and-budgets.md         # Mode A vs Mode B comparison & mobile-safe video policy
    ├── rtl-arabic-craft.md          # Logical CSS, --dir-sign polarity & Arabic font pairs
    ├── motion-recipes.md            # 5 @supports-guarded CSS/JS recipes
    ├── media-and-presets.md         # ffmpeg local pipeline + 6 presets (3 Global + 3 MENA)
    └── qa-gate.md                   # Chrome DevTools MCP & Playwright CLI verification
```

---

## Presets Included

- **Global:** `obsidian-mint`, `alabaster-editorial`, `slate-monolith`
- **Arabic / MENA-Native:** `levant-stone-brass`, `desert-dusk-bronze`, `civic-clarity`

---

## License

MIT © 2026 [Hussien Ghazal](https://github.com/HussienGhazal)
