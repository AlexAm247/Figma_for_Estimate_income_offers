# Filter Chip Component Specification

## Variants

### State
| State | Background | Text | Border |
|-------|-----------|------|--------|
| **default** | `gray.100` (#F1F3F5) | `text-secondary` (#868E96) | none |
| **active** | `primary-light` (#EBF5FF) | `primary` (#3399FF) | `primary` (#3399FF) |

### Options
| Option | Description |
|--------|------------|
| **hasIcon** | Shows icon before label |
| **removable** | Shows × close button after label |

## Properties
- Border radius: `radius.full` (9999px — pill shape)
- Padding: 4px vertical, 12px horizontal
- Gap between chips: 8px
- Font size: 14px
- Font weight: 500 (medium)

## Figma Component Structure

```
FilterChip (Component Set)
├── state=default, hasIcon=false, removable=false
│   └── Label
├── state=default, hasIcon=true, removable=false
│   ├── Icon
│   └── Label
├── state=active, hasIcon=false, removable=true
│   ├── Label
│   └── CloseIcon
└── ... (all combinations)

FilterBar (Auto Layout, horizontal)
├── FilterChip (instance)
├── FilterChip (instance)
├── FilterChip (instance)
└── ... gap: 8px
```

## Usage Examples

Filter by income type:
- `[Salary]` `[Freelance]` `[Investment]` `[Rental]`

Filter by date range:
- `[Today]` `[This Week]` `[This Month]` `[Custom ×]`

Filter by amount:
- `[< $1000]` `[< $5000]` `[$5000+]`
