# Design System — Estimate Income Offers

## Overview

This repository contains the design system (brand book) for the Estimate Income Offers family of projects.
All design decisions are expressed as **W3C DTCG design tokens** stored in `design-system/tokens/`.

## Token Files

| File | Contents |
|------|----------|
| `design-system/tokens/colors.tokens.json` | Color palette and semantic colors |
| `design-system/tokens/typography.tokens.json` | Font families, sizes, weights, text styles |
| `design-system/tokens/spacing.tokens.json` | Spacing scale, border radii, shadows |
| `design-system/tokens/components.tokens.json` | Component tokens: buttons, inputs, filters, cards, badges |

## Design Principles

1. **Use semantic tokens, not raw values.** Write `color.semantic.primary`, not `#3399FF`.
2. **4px spacing grid.** All spacing is a multiple of 4px.
3. **Typography:** Inter for UI text, JetBrains Mono for numbers and amounts.
4. **Buttons** come in 4 types (primary, secondary, danger, ghost) and 3 sizes (sm, md, lg).
5. **Income indicators** use green for positive, red for negative.

## Figma Integration

- **Figma MCP Server** is configured for this project
- Figma file: "Brand — Estimate Income Offers" (add link after creation)
- Tokens are synced via **Tokens Studio** plugin

## How Claude Code Should Use This

When generating UI code for any project in this ecosystem:

1. Read the token files to understand available values
2. Use CSS custom properties generated from tokens (e.g., `var(--color-semantic-primary)`)
3. Follow the component token specs for button padding, border radius, etc.
4. Maintain the spacing scale: 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80
5. Use the semantic color layer — never reference palette colors directly in components

## Building Tokens to CSS

```bash
npm install
npx style-dictionary build --config design-system/build/style-dictionary.config.json
```

Output goes to `design-system/build/output/`.
