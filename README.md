# Production Safe Landing Page Standard

> Credits and acknowledgments: [waybetterui (waybetterui)](https://github.com/waybetterui)

## What this project is

This repository is a production guardrail system for building commercial landing pages that can be sold, handed off, and deployed without common frontend, privacy, legal, accessibility, and quality errors.

It is not a UI kit, a template pack, or a decorative component library. It is a set of rules, constraints, and review gates that must be applied before any code is generated.

The purpose is simple:

- Avoid typical AI-generated frontend mistakes.
- Avoid privacy and consent violations.
- Avoid unlicensed or remotely leaked assets.
- Avoid inaccessible markup.
- Avoid fake marketing patterns.
- Avoid decorative UI noise that reduces trust.
- Produce landing pages that are actually ready for real business use.

## Installation

Install as a skill directly from GitHub:

```bash
npx skills add waybetterui/waybetterui
```

To target the skill explicitly:

```bash
npx skills add waybetterui/waybetterui --skill waybetterui
```

For manual installation, copy `skills/waybetterui/` into `.agents/skills/waybetterui/` in your project.

Read the complete specification in [STANDARD.md](STANDARD.md).

![waybetterui - Production-Safe Landing Page Standard](.github/banner.jpg)
