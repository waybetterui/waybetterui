# UI Markup Restrictions and Content Authenticity

The user interface must remain focused strictly on real content and real actions.

## Allowed vs. Forbidden UI Elements

### Allowed by Default

- Semantic headings
- Direct body copy
- Functional buttons
- Real navigation
- Local media assets
- Inline SVG icons
- Clear forms
- Honest labels
- Content supplied directly by the project requirements

### Forbidden by Default

- Pulse dots (including `<span class="pulse-dot"></span>` or any decorative AI status indicators)
- Badges (including pill badges and rounded status badges)
- Chips (category capsules or interactive filter chips)
- Tags (metadata tags or label containers)
- Eyebrows / Kickers (top sub-headers or micro-labels placed above primary titles)
- Decorative status capsules
- Fake telemetry labels, operational labels, or simulated infrastructure status text
- AI / internal telemetry strips and developer debug bars surfaced in end-user views without an explicit diagnostics requirement
- Text overlays on media unless explicitly required by the product specification
- Placeholder captions over images, videos, or canvas elements
- Uppercase monospace micro-labels with wide letter spacing
- Decorative dash-separated text (` - `) inside headings, labels, buttons, or UI copy
- Double-slash markers (`//`) anywhere in UI copy, headings, labels, decorative prefixes, or code blocks

## Absolute Prohibition of the 4 Decorative UI Elements

Strictly forbid the injection of **Badge**, **Chip**, **Tag**, and **Eyebrow** (Kicker) elements in any view or component.

Prohibited markup and CSS patterns include, but are not limited to:

- `<span class="pulse-dot"></span>`
- `<span class="badge">...</span>`
- `<div class="pill">...</div>`
- `<span class="chip">...</span>`
- `<div class="tag">...</div>`
- `<span class="eyebrow">...</span>`
- `<p class="kicker">...</p>`
- Uppercase pill-shaped containers (`border-radius: 9999px` or `border-radius: 20px` with background fills)
- Uppercase monospace tags (`font-family: monospace`, `text-transform: uppercase`, `letter-spacing: 0.1em`)

## Absolute Prohibition of Artificial Eyebrow Headers and Micro-Titles

Never insert decorative eyebrow labels, secondary contextual tags, or artificial micro-titles above, below, or inside UI components.

Banned examples include, but are not limited to:

- `Live Engine Telemetry`
- `Continuous Execution Feed`
- `Automated Inbound Monitor`
- `Real-Time Data Layer`
- `System Performance`
- Any simulated telemetry, engine, status, or infrastructure labels

Do not invent explanatory subheadings or contextual labels unless explicitly provided in the user specifications.

## Prohibition of AI / Internal Telemetry Strips and Robotic Copy

End-user interfaces must communicate product-level value and actionable context, never internal engineering diagnostics or AI-generated technical clutter.

- **No internal telemetry or debug strips:** Never insert status bars, sub-headers, or pipe-delimited metric strips that expose internal engine names, execution timings, latency readouts, backend modes, or diagnostic counters unless the user explicitly asked for a developer diagnostics or profiling view. Surfacing internal mechanics adds visual noise, clips on smaller viewports, and makes finished software read like an unpolished prototype.
- **Decision-oriented summaries only:** Limit summary bars to concise, user-relevant context that directly informs the user's next action (such as selection count, affected size, or the clear outcome of a completed action).
- **Natural, human UI copy:** Write plain, outcome-oriented language. Omit clauses or counters that do not apply to the current state rather than printing rigid template strings with irrelevant zero values or artificial infrastructure jargon.
- **Reliable state signaling over fragile glyphs:** Never rely on decorative or system-dependent Unicode symbols that can fall back to missing-glyph boxes across fonts. Express active, toggled, and selected states through intentional surface color, border contrast, underline indicators, or verified vector icons.

## Strict DOM Minimalist Architecture

- Keep UI containers strictly focused on explicit content.
- Do not inject placeholder overlays containing titles, labels, or captions over media elements (`<video>`, `<img>`, `<canvas>`).
- Media containers must present the raw visual asset directly without added text overlays, artificial captions, or decorative gradient cards.

## Copywriting and Content Authenticity

- Render only headings, descriptions, and labels supplied directly by the product requirements.
- Never inject placeholder marketing rhetoric, filler tech jargon, or simulated operational metrics.
- Never insert dash separators (` - ` or decorative dashes) inside headings, section labels, cards, or UI copy unless supplied verbatim by product requirements (such as an official brand name or real numeric data).
- Never use `//` anywhere in UI copy, section headers, numbered labels, decorative prefixes/separators, or delivered code blocks.
- If a container holds media or a component without explicit text provided, leave the container clean without inventing content.
