# Login-Free UI Kit Sources (`llms.txt` and Open Reference)

> **IMPORTANT:** Before creating a frontend from scratch or modifying an existing site, identify the frontend language and framework being used (from the user's answer or the existing codebase) and consult this reference first to pick the matched `llms.txt` and component sources for that stack.

Curated reference of UI component libraries and block collections that can be inspected directly without an account, paywall, or screenshot guesswork. The primary selection criterion is reliable machine readability across stacks and languages.

## Selection Criteria

1. **No login required** to inspect components and source code.
2. **Machine readability:** publishes `llms.txt`, `.md` documentation pages, or JSON APIs.
3. **Explicit license:** code will be adapted into production projects.
4. **Code quality:** accessibility, visible focus states, and dark mode support.

## Quick Stack Matrix

| Stack | Primary Choice | Alternative |
|---|---|---|
| React / Next.js | [shadcn/ui](https://ui.shadcn.com/llms.txt) | [Mantine](https://mantine.dev/llms.txt), [HeroUI](https://www.heroui.com/llms.txt) |
| Vue / Nuxt | [Nuxt UI](https://ui.nuxt.com/llms.txt) | [Vuetify](https://vuetifyjs.com/llms.txt) |
| Svelte / SvelteKit | [shadcn-svelte](https://www.shadcn-svelte.com/llms.txt) | HTML Tailwind blocks ([HyperUI](https://hyperui.dev/llms.txt)) |
| React Native / Expo | [gluestack](https://gluestack.io/llms.txt) | [HeroUI](https://www.heroui.com/llms.txt) |
| Pure HTML + CSS | [HyperUI](https://hyperui.dev/llms.txt) | [Flowbite](https://flowbite.com/llms.txt), [Tabler](https://docs.tabler.io/llms.txt) |
| Frameworkless Tailwind | [daisyUI](https://daisyui.com/llms.txt) | [Preline UI](https://preline.co/blocks/) |
| Enterprise Design System | [Carbon](https://carbondesignsystem.com/llms.txt) | [Tabler](https://docs.tabler.io/llms.txt) |
| Headless React (Custom Styling) | [Base UI](https://base-ui.com/llms.txt) | Radix UI |
| Animations and Motion | [Aceternity UI](https://ui.aceternity.com/llms.txt) | [Magic UI](https://magicui.design/llms.txt), [React Bits](https://reactbits.dev/llms.txt) |

## Tier 1: Agent-Readable Documentation (`llms.txt`)

Always read `llms.txt` first, then fetch only the specific component page needed instead of crawling the entire site.

| Source | Contents | Machine Access | License | Best Used For |
|---|---|---|---|---|
| [shadcn/ui](https://ui.shadcn.com/llms.txt) | React + Tailwind components on Radix primitives, with CLI and registry | Public complete [llms.txt index](https://ui.shadcn.com/llms.txt) | [MIT](https://snapcn.dev/best-shadcn-animation-libraries) | Foundation for React interfaces where the codebase owns the component source |
| [daisyUI](https://daisyui.com/llms.txt) | Tailwind 4 CSS component classes, themes, and semantic colors | [llms.txt](https://daisyui.com/llms.txt) written with structured usage guidance | [Open source](https://uiarchives.com/categories/components) | Zero-JS UI, pure HTML, rapid prototyping |
| [HyperUI](https://hyperui.dev/llms.txt) | Pure HTML Tailwind blocks checked for accessibility, RTL, and dark mode | [llms.txt](https://hyperui.dev/llms.txt) + Markdown pages ([site](https://hyperui.dev/)) | Free and open source ([site](https://hyperui.dev/)) | Marketing sections, navbars, footers, HTML sections |
| [Mantine](https://mantine.dev/llms.txt) | Over 120 React components and 70 hooks, plus consolidated `/llms-full.txt` | [llms.txt](https://mantine.dev/llms.txt) linking individual `.md` pages | [MIT](https://freevector.co/software/ui-component-libraries) | React apps needing built-in forms, date pickers, and notifications |
| [Tabler](https://docs.tabler.io/llms.txt) | Bootstrap 5 dashboard UI kit with `.md` pages for documentation | Public [llms.txt](https://docs.tabler.io/llms.txt) and `llms-full.txt` ([getting started `.md`](https://docs.tabler.io/ui/getting-started.md)) | [MIT](https://docs.tabler.io/ui/getting-started) | Admin panels and HTML/Bootstrap dashboards |
| [Nuxt UI](https://ui.nuxt.com/llms.txt) | Over 125 accessible Vue components on Reka UI and Tailwind, also usable in plain Vue | [llms.txt](https://ui.nuxt.com/llms.txt) with `.md` pages | [MIT](https://ui.nuxt.com/llms.txt) | Vue and Nuxt projects |
| [Vuetify](https://vuetifyjs.com/llms.txt) | Over 80 Material Design components for Vue | [llms.txt](https://vuetifyjs.com/llms.txt) documentation index | [Open source](https://vuetifyjs.com/llms.txt) | Vue applications requiring Material Design |
| [shadcn-svelte](https://www.shadcn-svelte.com/llms.txt) | Svelte and SvelteKit components built on Bits UI | [llms.txt](https://www.shadcn-svelte.com/llms.txt) with `.md` pages | [MIT](https://www.shadcn-svelte.com/llms.txt) | Svelte projects that own component source code |
| [HeroUI](https://www.heroui.com/llms.txt) | React and React Native components on Tailwind 4 and React Aria | [llms.txt](https://www.heroui.com/llms.txt) | [Apache-2.0](https://adminlte.io/blog/react-ui-frameworks/) | Shared web and mobile systems |
| [gluestack](https://gluestack.io/llms.txt) | Copyable components for web (Next.js) and mobile (Expo, React Native) | [llms.txt](https://gluestack.io/llms.txt) | [Open source](https://gluestack.io/llms.txt) | Universal React and React Native apps |
| [Base UI](https://base-ui.com/llms.txt) | Unstyled React primitives with Tailwind 4 examples | [llms.txt](https://base-ui.com/llms.txt) with `.md` pages | [MIT](https://adminlte.io/blog/react-ui-frameworks/) | Fully custom design systems |
| [Carbon](https://carbondesignsystem.com/llms.txt) | IBM open-source design system with code, guidelines, and developer tools | [llms.txt](https://carbondesignsystem.com/llms.txt) with structured navigation | [Apache-2.0](https://freevector.co/software/ui-component-libraries) | Enterprise products and data-heavy interfaces |
| [Flowbite](https://flowbite.com/llms.txt) | HTML, CSS, and JavaScript Tailwind components with TypeScript support | [llms.txt](https://flowbite.com/llms.txt) with agent usage rules | Open source components plus paid blocks ([site](https://flowbite.com/llms.txt)) | HTML or server-side stacks |
| [Aceternity UI](https://ui.aceternity.com/llms.txt) | Animated React + Tailwind + Motion components with machine catalog and JSON API | [llms.txt](https://ui.aceternity.com/llms.txt), `llms-full.txt`, `/api/components` JSON | Custom license: free to use in projects, no redistribution as a library ([details](https://snapcn.dev/best-shadcn-animation-libraries)) | Hero scenes, backgrounds, high-impact effects |
| [Magic UI](https://magicui.design/llms.txt) | Animated landing page components on React and Tailwind | [llms.txt](https://magicui.design/llms.txt) with per-component links | [MIT](https://snapcn.dev/best-shadcn-animation-libraries) | Marquees, beams, animated text, bento grids |
| [React Bits](https://reactbits.dev/llms.txt) | Components, animations, backgrounds, and micro-interactions in four variants (JS/TS, CSS/Tailwind) | [llms.txt](https://reactbits.dev/llms.txt) with agent notes | MIT + Commons Clause: no reselling components ([details](https://snapcn.dev/best-shadcn-animation-libraries)) | Creative effects, cursors, shaders, text motion |

## Language and Framework Coverage

### JavaScript and TypeScript Frontend

- **React:** [shadcn/ui](https://ui.shadcn.com/llms.txt) for owned component code, [Mantine](https://mantine.dev/llms.txt) for a complete package with forms and hooks, and [Base UI](https://base-ui.com/llms.txt) for unstyled primitives ([MIT licenses](https://adminlte.io/blog/react-ui-frameworks/)). TypeScript is first-class across all three.
- **Vue:** [Nuxt UI](https://ui.nuxt.com/llms.txt) (also supports plain Vue via Vite plugin) and [Vuetify](https://vuetifyjs.com/llms.txt) for Material Design.
- **Svelte:** [shadcn-svelte](https://www.shadcn-svelte.com/llms.txt), built on Bits UI for Svelte and SvelteKit.
- **Angular:** No dedicated Angular source with `llms.txt` is currently verified. Use universal HTML and CSS kits (which work directly inside Angular templates) or [Carbon](https://carbondesignsystem.com/llms.txt) for enterprise interfaces.

### Mobile (React Native and Expo)

- [HeroUI](https://www.heroui.com/llms.txt) covers React and React Native under one system, and [gluestack](https://gluestack.io/llms.txt) targets web and mobile together.
- **Flutter, Swift, and Kotlin:** No equivalent `llms.txt` sources are verified here. State this gap explicitly rather than inventing references.

### HTML, CSS, and Server-Side Stacks

HTML components work directly inside Blade, Django, Rails, PHP, Astro, or static HTML projects:

- [HyperUI](https://hyperui.dev/) for accessible full sections.
- [Flowbite](https://flowbite.com/llms.txt) for HTML, CSS, and JavaScript components with TypeScript support.
- [Tabler](https://docs.tabler.io/ui/getting-started) for Bootstrap dashboards (MIT).
- [Uiverse](https://uiverse.io/) for community buttons, loaders, and toggles (over 7,400 elements).
- [Preline UI](https://preline.co/blocks/) for free open-access Tailwind blocks without an account.

## Tier 2: Frameworkless HTML/CSS Kits

| Source | Contents | Access | Notes |
|---|---|---|---|
| [HyperUI](https://hyperui.dev/) | HTML Tailwind components and templates with dark mode and RTL tested | Open access with `llms.txt` | Best default for pure HTML |
| [Preline UI](https://preline.co/blocks/) | Over 200 free Tailwind blocks across marketing, app UI, ecommerce, and blogs | Free access, no account required | Also sells premium blocks; stay strictly on blocks marked free |
| [Uiverse](https://uiverse.io/) | Over 7,400 community UI elements in HTML/CSS, Tailwind, React, and Figma | Free browsing and commercial use | Variable quality; suited for isolated controls (buttons, loaders, toggles), not full page layouts |
| [TailwindFlex](https://www.producthunt.com/p/tailwindflex/tailwindflex-2) | Over 3,000 Tailwind components with previews and raw HTML without registration | No signup required | Useful pool of full sections |
| [Htmlwind](https://htmlwind.com/) | Copyable Tailwind sections: heroes, footers, modals, navbars | No login, no paywall | Small catalog, openly accessible |

## Tier 3: Animation-Focused Sources

| Source | Focus | Access | License |
|---|---|---|---|
| [Aceternity UI](https://ui.aceternity.com/components) | Over 100 free copyable animated components for React and Next.js | [llms.txt](https://ui.aceternity.com/llms.txt) + JSON API | Custom license (free in projects; [details](https://snapcn.dev/best-shadcn-animation-libraries)) |
| [Magic UI](https://magicui.design/llms.txt) | Around 150 animated components following shadcn/ui conventions ([site](https://magicui.net/)) | [llms.txt](https://magicui.design/llms.txt) | [MIT](https://snapcn.dev/best-shadcn-animation-libraries) |
| [React Bits](https://reactbits.dev/llms.txt) | Large catalog of text, background, cursor, and shader effects | [llms.txt](https://reactbits.dev/llms.txt) | MIT + Commons Clause ([details](https://snapcn.dev/best-shadcn-animation-libraries)) |
| [Animata](https://animata.design/) | Over 169 free open-source animated React components | Public site | [MIT](https://beui.dev/guides/best-react-animation-libraries-2027) |
| [Animate UI](https://snapcn.dev/best-shadcn-animation-libraries) | Animated app components on headless Radix and Base UI primitives ([overview](https://keyframery.com/blog/best-animated-shadcn-libraries)) | Public site | MIT + Commons Clause ([details](https://snapcn.dev/best-shadcn-animation-libraries)) |

## Excluded Sources

Do not rely on sources where automated retrieval fails or terms prohibit usage:

- **Motion Primitives:** `robots.txt` declares `ai-train=no` and blocks automated retrieval ([robots.txt](https://www.motion-primitives.com/robots.txt)). Use only its public GitHub repository if explicitly referenced, never scrape the website.
- **Tailwind Plus:** Closed to new customers ([source](https://www.untitledui.com/blog/vibe-coding-libraries)).
- **21st.dev:** Free plan limits copies to roughly two per day ([source](https://www.masaischool.com/resources/tools/free-ui-kits-for-ai-built-apps)), making it unreliable for multi-component workflows.
- **Figma Community and `.fig` kits:** Require account sign-in to download and are binary design files rather than machine-readable code.
- **Registration-gated code blocks:** Any site requiring an email or account when copying code is unsuitable, even if previews are public.

## Licensing Rules

1. **MIT** (shadcn/ui, Mantine, Tabler, Nuxt UI, Magic UI, Animata, Base UI): Free to copy, modify, and use commercially while retaining the license notice. Safest default for commercial client work ([license comparison](https://snapcn.dev/best-shadcn-animation-libraries), [React licenses](https://adminlte.io/blog/react-ui-frameworks/)).
2. **MIT + Commons Clause** (React Bits, Animate UI): Allowed in products, prohibited from reselling or redistributing components as a library ([details](https://snapcn.dev/best-shadcn-animation-libraries)).
3. **Custom License or Apache-2.0** (Aceternity UI, Carbon, HeroUI): Free to use inside projects, with Apache-2.0 attribution obligations or Aceternity's non-redistribution rule.

For commercial or redistributable projects, prefer MIT sources and explicitly flag any code adapted from Commons Clause or custom-licensed kits.

## Agent Lookup and Compliance Protocol

1. Select the source matching the project's language and framework.
2. Fetch `llms.txt` first, then read only the specific component page needed (never crawl an entire documentation site).
3. If the stack is not listed (for example Angular, Blade, Django, Rails, PHP, or static pages), adapt a pure HTML and CSS kit (`HyperUI`, `Flowbite`, `Tabler`, `Uiverse`, or free `Preline` blocks).
4. **Enforce `waybetterui` compliance before shipping adapted code:**
   - Remove any prohibited decorative elements (pulse dots, badges, pill tags, chips, eyebrows, `//` markers, decorative dash dividers, or fake social proof).
   - Replace remote fonts or public CDN imports with locally bundled assets.
   - Verify keyboard navigation, `4.5:1` / `3:1` color contrast, visible `:focus-visible` states, and clean responsiveness down to `360px` / `375px`.
   - Keep external visual inspiration galleries (Awwwards, Godly, Land-book) out of automated code lookups, as they require visual browsing rather than machine-readable component code.
