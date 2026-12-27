# Local Media Pipeline & Art-Direction Presets

## 1. Zero-Hotlink 3-Tier Media Pipeline

Strict order of preference—never invent URLs or hotlink third-party CDNs:

1. **Real user/project assets:** App screenshots, product photography, or verified brand clips supplied by the user (or captured from local builds with synthetic demo data).
2. **Locally generated assets:** Generate via any available local/connected image or video generation tool, then save into `src/assets/` and compress locally with `ffmpeg`:
   ```bash
   # Responsive WebP card images (quality 82–84)
   ffmpeg -y -i input.png -vf "scale=720:-2:flags=lanczos" -c:v libwebp -quality 82 out-720.webp
   ffmpeg -y -i input.png -vf "scale=1280:-2:flags=lanczos" -c:v libwebp -quality 84 out-1280.webp

   # Mode B muted looping video (desktop 720p <= 1.5 MB / mobile 480p <= 450 KB)
   ffmpeg -y -i raw.mp4 -an -vf "scale=1280:-2" -c:v libvpx-vp9 -crf 34 -b:v 0 -row-mt 1 hero-desktop.webm
   ffmpeg -y -i raw.mp4 -an -vf "scale=640:-2" -c:v libvpx-vp9 -crf 38 -b:v 0 -row-mt 1 hero-mobile.webm
   ffmpeg -y -i raw.mp4 -frames:v 1 -c:v libwebp -quality 82 hero-poster.webp
   ```
3. **Procedural CSS/SVG:** Crisp dot grids, architectural hairlines, subtle radial washes, or inline SVG diagrams—zero extra network requests.

Always store CSP-compatible local files inside the repo bundle so `img-src 'self' data:` and `media-src 'self'` stay strict.

---

## 2. Art-Direction Presets (3 Global + 3 Arabic/MENA-Native)

Each preset ships concrete tokens, font pairing, and **one** signature motion recipe. Never blend two accents unless explicitly requested.

### Global Presets

1. **`obsidian-mint` (Developer Tools, AI Workflows, Engineering Portfolios)**
   - Tokens: `--bg: #111214; --surface: #181a1f; --line: #282c34; --ink: #f3f4f6; --ink-muted: #9aa0aa; --accent: #4fd1b5;`
   - Fonts: `Plus Jakarta Sans` (EN) + `IBM Plex Sans Arabic` (AR) + `ui-monospace`
   - Signature motion: Single-DOM Sticky Split Stage + Scroll Progress Hairline.

2. **`alabaster-editorial` (SaaS, Agencies, Technical Writing)**
   - Tokens: `--bg: #f6f4ee; --surface: #ffffff; --line: #e2ddd2; --ink: #16171a; --ink-muted: #5c6068; --accent: #1f6f63;`
   - Fonts: `Inter` (EN) + `Readex Pro` (AR)
   - Signature motion: Direction-Aware Progressive Reveal (`view()` + `--dir-sign`).

3. **`slate-monolith` (B2B Infrastructure, Hardware, Systems)**
   - Tokens: `--bg: #0c0f14; --surface: #131822; --line: #232b3a; --ink: #eef2f7; --ink-muted: #8b96a8; --accent: #e07a5f;`
   - Fonts: `Inter` (EN) + `IBM Plex Sans Arabic` (AR) + `ui-monospace`
   - Signature motion: GPU-Safe Clip-Path Frame Reveal on hero architecture diagram.

### Arabic / MENA-Native Presets

4. **`levant-stone-brass` (Boutique Hotels, Real Estate, Architecture, Heritage Brands)**
   - Tokens: `--bg: #f4efe6; --surface: #fbf8f2; --line: #ddd3c2; --ink: #24201a; --ink-muted: #685f52; --accent: #9a6b2f;`
   - Fonts: `Cairo` or `IBM Plex Sans Arabic` (AR) + `DM Sans` (EN)
   - Signature motion: Mode B conditional architectural loop/poster + slow Clip-Path Reveal.

5. **`desert-dusk-bronze` (Perfume, Apparel, Artisan Luxury, Editorial Stories)**
   - Tokens: `--bg: #15110f; --surface: #201a16; --line: #362c25; --ink: #f5ede4; --ink-muted: #b09e8d; --accent: #c98c53;`
   - Fonts: `Readex Pro` (AR) + `DM Sans` (EN)
   - Signature motion: Scroll-linked warm light shift (`transform` on single background layer).

6. **`civic-clarity` (Education, Healthcare, Non-Profits, Public Services)**
   - Tokens: `--bg: #f8fafc; --surface: #ffffff; --line: #dbe3ec; --ink: #0f172a; --ink-muted: #475569; --accent: #0f766e;`
   - Fonts: `IBM Plex Sans Arabic` (AR) + `Inter` (EN)
   - Signature motion: Calm `opacity`/`transform` state transitions only (WCAG AAA contrast focus).
