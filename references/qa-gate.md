# Automated Browser QA Gate

Never claim a page is verified without actually opening it, inspecting screenshots visually, and running the numeric checks below.

## Mandatory Pass Criteria

- **Console:** `0` errors (no failed local fonts/images, no hydration warnings, no CSP violations).
- **Horizontal overflow:** `document.documentElement.scrollWidth <= window.innerWidth` at both `1280×800` and `390×844` in **both** `EN (ltr)` and `AR (rtl)`.
- **Mobile tap targets (`390×844`):** `0` interactive controls (`a`, `button`, `summary`, inputs) with visible height or width `< 44px` inside primary flows.
- **Visual inspection:** Open actual screenshots (desktop + mobile, `EN` + `AR`, Light + Dark if supported) and check Arabic ligatures, clipping, contrast, and image aspect ratios.
- **Reduced motion:** Emulate `prefers-reduced-motion: reduce` and confirm every section remains `opacity: 1` and readable.
- **Performance:** Check Lighthouse mobile (`CLS < 0.01`, `Accessibility >= 95` target `100`, `SEO >= 95` target `100`).

---

## Path 1: Chrome DevTools MCP (Antigravity)

1. Open target URL via `new_page` and ensure the tab is selected via `select_page`.
2. Check desktop (`resize_page` `1280×800`) and mobile (`resize_page` `390×844`) sequentially—never take parallel screenshots across two tabs.
3. Run the DOM/overflow/tap-target check via `evaluate_script`:
   ```js
   () => {
     const small = [...document.querySelectorAll('a,button,summary,input,select')]
       .map(el => ({ t: (el.innerText || el.getAttribute('aria-label') || '').trim().slice(0, 30), r: el.getBoundingClientRect() }))
       .filter(x => x.r.width > 0 && x.r.height > 0 && (x.r.height < 44 || x.r.width < 44));
     const brokenImgs = [...document.querySelectorAll('img')]
       .filter(i => !i.complete || i.naturalWidth === 0).map(i => i.src);
     return {
       dir: document.documentElement.dir,
       scrollW: document.documentElement.scrollWidth,
       innerW: window.innerWidth,
       overflow: document.documentElement.scrollWidth > window.innerWidth,
       smallTargetsCount: small.length,
       brokenImgs
     };
   }
   ```
4. Read `list_console_messages`, capture screenshots via `take_screenshot`, inspect every saved PNG visually, and run `lighthouse_audit` when available.

---

## Path 2: Playwright CLI (Claude Code / Cursor / Codex)

```bash
# Quick headless smoke check (EN + AR viewports + reduced-motion)
npx playwright screenshot --viewport-size=1280,800 http://127.0.0.1:4173/ shot-en-desktop.png
npx playwright screenshot --viewport-size=390,844 http://127.0.0.1:4173/ar/ shot-ar-mobile.png
```

For full assertions (overflow, console errors, `smallTargetsCount`, `brokenImgs`, and `reducedMotion: 'reduce'`), run the exact JS probe from Path 1 inside `page.evaluate()` and assert `overflow === false`, `brokenImgs.length === 0`, and `smallTargetsCount === 0`.
