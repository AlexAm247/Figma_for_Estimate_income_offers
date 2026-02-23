# Income Badge Component Specification

## Purpose
Visual indicator for income changes: positive (growth), negative (decline), neutral.

## Variants

| Variant | Background | Text | Icon |
|---------|-----------|------|------|
| **positive** | `success-light` (#E6F9F0) | `success` (#00C369) | ↑ arrow up |
| **negative** | `danger-light` (#FFF0F0) | `danger` (#FF3333) | ↓ arrow down |
| **neutral** | `gray.100` (#F1F3F5) | `text-secondary` (#868E96) | — dash |

## Properties
- Border radius: `radius.sm` (4px)
- Padding: 4px vertical, 8px horizontal
- Font family: JetBrains Mono (monospace for number alignment)
- Font size: 14px
- Font weight: 600 (semibold)

## Display Format
- Positive: `+$1,234` or `+12.5%`
- Negative: `-$567` or `-3.2%`
- Neutral: `$0` or `0.0%`

## Figma Component Structure

```
IncomeBadge (Component Set)
├── trend=positive
│   ├── TrendIcon (↑, colored green)
│   └── Value (text, mono font)
├── trend=negative
│   ├── TrendIcon (↓, colored red)
│   └── Value (text, mono font)
└── trend=neutral
    ├── TrendIcon (—, colored gray)
    └── Value (text, mono font)
```

## Composition Example

```
IncomeCard
├── Header
│   ├── Title: "Monthly Income"
│   └── IncomeBadge (trend=positive): "+12.5%"
├── Amount: "$45,230"  (number-display typography)
└── Subtitle: "vs last month"
```
