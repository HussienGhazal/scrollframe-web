# Bilingual LTR/RTL & Arabic Craft Rules

Design Arabic and English as equal first-class layouts—never bolt RTL onto an LTR stylesheet afterwards.

## 1. Mandatory Logical CSS

Use CSS logical properties everywhere so a single stylesheet mirrors cleanly across `dir="ltr"` and `dir="rtl"`:

| Avoid (physical) | Use (logical) |
|---|---|
| `margin-left` / `margin-right` | `margin-inline-start` / `margin-inline-end` |
| `padding-left` / `padding-right` | `padding-inline-start` / `padding-inline-end` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `border-left` / `border-right` | `border-inline-start` / `border-inline-end` |
| `text-align: left` / `right` | `text-align: start` / `end` |
| `border-top-left-radius` | `border-start-start-radius` |

For directional icons (arrows, chevrons, back/next): mirror in RTL via `[dir="rtl"] .icon-directional { transform: scaleX(-1); }`.

## 2. Motion Polarity (`--dir-sign`)

Any horizontal slide, entrance nudge, or parallax must respect reading direction:

```css
:root,
[dir="ltr"] {
  --dir-sign: 1;
}

[dir="rtl"] {
  --dir-sign: -1;
}

/* Example: enter from the logical start edge */
.motion-slide-in {
  transform: translate3d(calc(var(--dir-sign) * -18px), 0, 0);
}
```

## 3. Arabic Typography Discipline

- **Zero positive letter-spacing on Arabic:** Never apply `letter-spacing` (`tracking-wide`, `tracking-widest`) to connected Arabic text—it breaks glyph ligatures. Keep `letter-spacing: 0` on `[dir="rtl"]`.
- **Line-height breathing room:** Arabic diacritics and tall ascenders/descenders require `line-height: 1.65–1.85` for body copy and `1.25–1.45` for display headings.
- **Avoid heavy uppercase tricks:** Arabic has no letter case; build hierarchy with weight (`600`/`700`), size contrast, and muted metadata color instead of `uppercase`.
- **Isolate embedded LTR tokens:** Wrap code snippets, URLs, emails, version numbers, stack pills (`Go 1.22`, `TCP 9100`), and phone numbers in `dir="ltr"` with `unicode-bidi: isolate` (or Tailwind `dir="ltr"`) so punctuation never jumps across the line.
- **Route-scoped self-hosted fonts:** Preload **only** the font needed for the current language route so Arabic pages do not wait on Latin display fonts and vice versa.

## 4. Recommended Self-Hosted Font Pairs (`@fontsource`)

| Mood | Arabic Family | Latin Family | Mono (code/metrics) |
|---|---|---|---|
| **Technical / Product** | `IBM Plex Sans Arabic` (400/600/700) | `Plus Jakarta Sans` (400/600/700) | `ui-monospace, SFMono-Regular, monospace` |
| **Editorial / Crisp** | `Readex Pro` (400/500/700) | `Inter` (400/600/700) | `ui-monospace, monospace` |
| **Warm Brand / Hospitality** | `Cairo` or `Tajawal` (400/600/700) | `DM Sans` (400/600/700) | `ui-monospace, monospace` |
