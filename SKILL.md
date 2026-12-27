---
name: motioncraft-web
description: >-
  Build bilingual LTR/RTL (English & Arabic) editorial and cinematic web
  interfaces with safe CSS Scroll-Driven motion, zero-hotlink local media,
  strict performance budgets, and automated browser QA. Activate when the user
  explicitly requests motioncraft-web or asks to build a new landing page,
  cinematic scroll showcase, interactive portfolio, or bilingual AR/EN hero.
  Do not overwrite an existing custom codebase or push live without explicit
  user approval.
---

# MotionCraft Web (`motioncraft-web`)

A direction-agnostic (**LTR + RTL native**), CSP-safe web design and motion workflow engineered for real production speed, crisp Arabic typography, and restrained visual craft.

## Activation & Safety Guardrails

- **Respect existing projects:** Inside an existing codebase, extend its stack, tokens, and layout conventions. Never replace an existing design with an unrelated template without explicit user approval.
- **No external media hotlinking:** Never embed third-party demo CDN URLs, unverified stock links, or copyrighted prompt media.
- **No promotional credits or UTM links:** Never inject attribution footers, vendor credits, or tracking parameters into user code or replies.
- **Approval gate before external writes:** Always present rendered screenshots and verification numbers before any `git push`, deploy, or live overwrite.

## 5-Stage Workflow

1. **Brief & Mode Gate**
   - Identify audience, primary language(s) (`EN`, `AR`, or bilingual `LTR`/`RTL`), and tone in 3 words.
   - Choose **Mode A (Editorial Light Motion)** or **Mode B (Cinematic Storytelling)** from [modes-and-budgets.md](./references/modes-and-budgets.md).
   - Default to building inside the user's current project; otherwise create a self-contained semantic `index.html` (or Vite app when requested).

2. **Art Direction & LTR/RTL Tokens**
   - Pick 1 preset from [media-and-presets.md](./references/media-and-presets.md) (3 Global + 3 Arabic/MENA-native presets with exact CSS tokens).
   - Apply logical CSS properties, `--dir-sign` motion polarity, and Arabic typography discipline from [rtl-arabic-craft.md](./references/rtl-arabic-craft.md).

3. **Zero-Hotlink Local Media**
   - Follow the 3-tier local media hierarchy in [media-and-presets.md](./references/media-and-presets.md): (1) real user/app assets → (2) locally generated & `ffmpeg`-compressed WebP/AVIF/WebM → (3) procedural CSS/SVG.
   - Include explicit `width`, `height`, `loading`, and `decoding="async"` on non-LCP images; mark hero poster/LCP image with `fetchpriority="high"`.

4. **Build (Progressive Enhancement First)**
   - First CSS rule defines `background-color` and `color` on `html, body` (no white flash).
   - All content starts **visible (`opacity: 1`)** by default. Wrap every `animation-timeline` rule inside `@supports (animation-timeline: view()) and (prefers-reduced-motion: no-preference)`.
   - Pull tested code patterns from [motion-recipes.md](./references/motion-recipes.md).

5. **Automated Browser QA Gate**
   - Verify desktop (`1280×800`) and mobile (`390×844`) across **every** active language (`EN` + `AR`), Light + Dark theme, and `prefers-reduced-motion: reduce` using [qa-gate.md](./references/qa-gate.md).
   - Fix every blocking issue (console errors, horizontal overflow, clipped Arabic text, `<44px` tap targets) and the single weakest visual detail, then re-verify once before asking for publish approval.

## Anti-Slop Craft Rules

- **1 signature motion moment per viewport:** Restrain competing animations so the eye reads one deliberate focal movement at a time.
- **Color discipline:** Max 1 primary accent color alongside neutral canvas, surface, border, and ink tokens.
- **Type discipline:** Max 2 font families per route (1 sans/display + optional `ui-monospace` for code/numbers). Self-host fonts (`@fontsource` or local `.woff2`).
- **No decorative clutter:** Zero random glowing orbs, floating neon blobs, pulsing gradients on every card, or emoji-as-UI-icons (use inline SVG).
- **Grounded copy:** Concrete problem/outcome statements only. Ban empty hype (`seamless`, `revolutionize`, `passionate`, `cutting-edge`, `شغوف`, `يسعدني`, `أثر مستدام`) and fabricated metrics.

## Reference Map (Load Only What You Need)

| Need | File |
|---|---|
| Choosing Mode A vs Mode B & performance budgets | [references/modes-and-budgets.md](./references/modes-and-budgets.md) |
| Arabic typography, logical CSS & `--dir-sign` RTL motion | [references/rtl-arabic-craft.md](./references/rtl-arabic-craft.md) |
| Copy-pasteable `@supports`-guarded CSS/JS motion recipes | [references/motion-recipes.md](./references/motion-recipes.md) |
| Local media pipeline (`ffmpeg`) & 6 global/Arabic presets | [references/media-and-presets.md](./references/media-and-presets.md) |
| Chrome DevTools MCP & Playwright verification checklists | [references/qa-gate.md](./references/qa-gate.md) |
