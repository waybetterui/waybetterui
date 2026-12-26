# AI Design Cliché Ban, Emoji Prohibition, and SVG Mandate

## Elimination of AI Design Tropes and Clichés

Do not inject stereotypical AI-generated design artifacts into landing pages or components:

- **Text Gradients**: Do not use `background-clip: text` with multi-stop linear gradients on headings. Use solid, accessible color tokens.
- **Glassmorphism and Neon Glow Overlays**: Forbid arbitrary `backdrop-filter: blur(...)`, frosted-glass cards without a functional requirement, blurred ambient radial gradient blobs (`filter: blur(...)`) positioned behind containers, and neon glow overlays.
- **Ambient and Infinite Keyframe Animations**: Forbid looping rotation, floating (`@keyframes float`), bouncing, or pulsing effects on background art, cards, or hero media.
- **AI Sparkles and Magic Icons**: Never inject sparkle, stars, or magic wand icons unless explicitly requested for an AI feature interface.
- **Simulated Social Proof**: Never inject fake user avatar stacks (such as overlapping circular images with `+2k customers`), fake customer counters, unrequested or fake star-rating components, or simulated live activity feeds.

## Strict Prohibition of Emojis

Emojis are prohibited everywhere in delivered output:

- UI copy
- HTML text
- JavaScript strings
- Button labels
- Explanations
- Documentation
- Commit messages and commit-style descriptions

Enforcement rules:

- Zero tolerance for Unicode emoji characters.
- Do not use HTML entity equivalents or numeric character references representing emojis (such as `&#x1F355;` or `&#127829;`).
- Do not use emojis as bullet points, action prompts, or decorations in buttons, headers, or microcopy.

## Vector Graphics (Inline SVG) Mandate

Replace all emojis and Unicode decorative symbols with crisp, accessible vector graphics (or locally bundled standardized icon font classes such as Lucide, FontAwesome, or Heroicons when strictly demanded by requirements).

Inline `<svg>` requirements:

- Implement icons as inline `<svg>` elements.
- Define explicit `viewBox`, `width`, and `height` attributes.
- Use `fill="currentColor"` or `stroke="currentColor"`.
- Add `aria-hidden="true"` for decorative icons.
- Add an accessible `<title>` when the icon acts as an interactive button or label.
- Keep stroke width consistent across the interface (for example, a uniform `1.5px` or `2px` outline style).
- Use clean, monochromatic geometric glyphs.
- Never use multicolor emoji-style SVG illustrations.
