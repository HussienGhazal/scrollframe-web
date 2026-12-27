# Modes & Performance Budgets

Select **one** mode at the start of every build. Budgets are pass/fail gates verified before delivery.

## Mode Comparison

| Criterion | Mode A — Editorial / Light Motion | Mode B — Cinematic Storytelling |
|---|---|---|
| **Best for** | Developer portfolios, SaaS, docs, technical case studies | Brand launches, hospitality, food & craft, product reveals |
| **Motion engine** | CSS Scroll-Driven (`scroll()`/`view()`), `IntersectionObserver` sticky stage, subtle GPU transitions | Scroll-linked visual reveals + lightweight compressed WebM/AVIF loops or minimal `<canvas>` |
| **Mobile LCP target** | `< 2.0s` | `< 2.8s` |
| **CLS ceiling** | `< 0.01` | `< 0.01` |
| **Hero media budget** | CSS/SVG or `<= 80 KB` WebP/AVIF | `poster` WebP `<= 60 KB` (`fetchpriority="high"`) |
| **Video budget (optional)** | None (`0 KB`) | Desktop `<= 1.5 MB` WebM (`720p`); Mobile `<= 450 KB` WebM (`480p`) |
| **JS budget (gzip added)** | `<= 15 KB` | `<= 35 KB` (lazy-load heavy scenes below fold) |
| **External media / hotlinks** | `0` (strictly local/same-origin) | `0` (strictly local/same-origin) |
| **Accessibility & SEO** | `100` target (`>= 95` hard floor) | `100` target (`>= 95` hard floor) |
| **`reduced-motion` fallback** | Instant state change, zero parallax/scrub | Static high-res `poster`, no autoplay video |

## Mobile-Aware Video Policy (Mode B)

Do **not** blindly kill cinematic motion on phones—many MENA/mobile-first visitors view sites primarily on smartphones. Instead:

1. Always paint the static WebP `poster` first (`fetchpriority="high"`, explicit `width`/`height`).
2. Load a muted looping mobile WebM (`480p`, `<= 450 KB`) **after** window `load`.
3. Skip video playback and keep the crisp `poster` **only** when at least one constraint holds:
   - `prefers-reduced-motion: reduce`
   - `navigator.connection?.saveData === true`
   - `effectiveType` is `'2g'` or `'slow-2g'`

## Cross-Browser Safety Rule

- Every element must render completely readable with **`opacity: 1`** and **`transform: none`** when `animation-timeline` is unsupported (older Safari, Firefox without flag) or when `prefers-reduced-motion: reduce` is active.
- Never hide above-the-fold hero copy behind JS hydration or delayed reveal timers.
