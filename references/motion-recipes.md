# Tested Motion Recipes (`@supports`-Guarded)

All recipes animate GPU-composited properties only (`transform`, `opacity`, `clip-path`). Every scroll-driven rule degrades to static, **fully visible** content (`opacity: 1`).

## 1. Scroll Progress Hairline (`scroll(root)`)

```css
.scroll-rail {
  position: fixed;
  inset-block-start: 0;
  inset-inline: 0;
  height: 2px;
  background: var(--accent);
  transform-origin: inline-start center; /* Safari fallback: set via [dir] */
  transform: scaleX(0);
  z-index: 50;
  pointer-events: none;
}

[dir="ltr"] .scroll-rail { transform-origin: left center; }
[dir="rtl"] .scroll-rail { transform-origin: right center; }

@supports (animation-timeline: scroll()) {
  @media (prefers-reduced-motion: no-preference) {
    .scroll-rail {
      animation: mc-rail-grow linear both;
      animation-timeline: scroll(root);
    }
  }
}

@keyframes mc-rail-grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

## 2. Direction-Aware Progressive Reveal (`view()`)

Notice the default state is **fully visible** (`opacity: 1; transform: none;`)—elements never stay blank on Safari/Firefox.

```css
.mc-reveal {
  opacity: 1;
  transform: none;
}

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .mc-reveal {
      animation: mc-slide-reveal linear both;
      animation-timeline: view();
      animation-range: entry 0% cover 28%;
    }
  }
}

@keyframes mc-slide-reveal {
  from {
    opacity: 0.2;
    transform: translate3d(calc(var(--dir-sign, 1) * -16px), 18px, 0);
  }
  to {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}
```

## 3. Single-DOM Sticky Split Stage (Desktop Rail + Mobile Tabs)

Render the interactive showcase panel **once** in the DOM to avoid duplicate IDs, bloated HTML, and doubled media downloads.

```js
// Desktop (>= 1024px): update activeIdx while scrolling station cards
const mq = window.matchMedia('(min-width: 1024px)');
if (mq.matches && 'IntersectionObserver' in window) {
  const io = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          setActive(Number(entry.target.dataset.stationIdx));
        }
      }
    },
    { rootMargin: '-32% 0px -48% 0px', threshold: 0.1 }
  );
  stations.forEach((el) => io.observe(el));
}
```

- Inactive station cards keep subtle depth (`opacity: 0.72; transform: scale(0.985)`).
- Mobile (`< 1024px`) renders compact `role="tablist"` buttons (`min-height: 44px`) above the single shared stage panel.

## 4. GPU-Safe Clip-Path Frame Reveal

Use on 1 focal visual frame per section (avoid spamming on every card):

```css
.mc-frame {
  clip-path: inset(0% 0% 0% 0% round 1rem);
}

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .mc-frame {
      animation: mc-unclip linear both;
      animation-timeline: view();
      animation-range: entry 0% cover 36%;
    }
  }
}

@keyframes mc-unclip {
  from { clip-path: inset(8% 4% 8% 4% round 1.25rem); transform: scale(1.03); }
  to   { clip-path: inset(0% 0% 0% 0% round 1rem);    transform: scale(1); }
}
```

## 5. Mobile-Safe Conditional Video Loader (Mode B)

```js
export function initAdaptiveVideo(videoEl) {
  if (!videoEl) return;
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
  const saveData = Boolean(conn?.saveData);
  const verySlow = conn?.effectiveType === '2g' || conn?.effectiveType === 'slow-2g';
  if (reduced || saveData || verySlow) return; // keep instant WebP poster

  const src = window.innerWidth < 768 ? videoEl.dataset.srcMobile : videoEl.dataset.srcDesktop;
  if (!src) return;

  const hydrate = () => {
    videoEl.src = src;
    videoEl.load();
    videoEl.play().catch(() => {});
  };

  if (document.readyState === 'complete') hydrate();
  else window.addEventListener('load', hydrate, { once: true });
}
```
