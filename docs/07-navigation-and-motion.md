# Animated Navigation and Bespoke Motion

Never ship a plain, static classic navbar, and never recycle the same header layout across projects. Push your reasoning and engineering craft to the maximum to build a custom, fluid, animated navbar and interactive motion in **the project's native stack** (whether TypeScript, JavaScript, React, Next.js, Vue, Svelte, Astro, or vanilla HTML and CSS) that genuinely fits the project.

## Core Principles

- **No preset templates or fixed formulas:** Decide how navigation behaves, how it transforms, and which motion belongs on the page based on the specific business, layout, and audience. Every site should feel distinct rather than pulled from a shared kit.
- **Dynamic, scroll-aware navigation:** Push past rigid single-state bars. Consider having the navbar smoothly reshape, resize, or adapt its geometry, proportions, or layout as the visitor scrolls, opens menus, or moves between sections, invented specifically for the project.
- **Stack-native rigor across languages:** Write idiomatic, strongly reasoned code in whatever language and framework the project uses (strict TypeScript types without unsafe shortcuts, clean reactive state, deterministic timing, proper cleanup of listeners and observers, and SSR/hydration safety) without relying on bloated animation wrappers or infinite idle background loops.
- **Strict visual cleanliness:** Keep animated headers and menus completely free of prohibited decorative elements (pulse dots, badges, pill tags, chips, eyebrows, `//` markers, and decorative dash separators).

## Engineering and Performance Guardrails

- **Mobile-first behavior:** Never squeeze a desktop navbar onto narrow screens. Keep mobile headers clean (logo, menu toggle, and at most one short action if it fits comfortably at 360px), with touch targets at least 44x44px and full link navigation on desktop.
- **60 fps fluidity:** Animate GPU-friendly properties (`transform`, `opacity`) so scroll transitions and menu animations stay smooth on mobile devices.
- **Full accessibility:** Use a real semantic `<button>` toggle with `aria-expanded` and `aria-controls`, close menus on link activation, `Escape`, and viewport expansion, prevent background scroll and focus (`inert`) while an overlay menu is open, preserve `scroll-margin-top` for anchored sections, maintain full contrast in every scrolled, hover, and open state, and respect `prefers-reduced-motion: reduce`.
