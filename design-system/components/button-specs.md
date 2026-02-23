# Button Component Specification

## Variants

### Type
| Type | Background | Text | Border |
|------|-----------|------|--------|
| **primary** | `color.semantic.primary` (#3399FF) | white | none |
| **secondary** | transparent | `color.semantic.primary` | `color.semantic.primary` |
| **danger** | `color.semantic.danger` (#FF3333) | white | none |
| **ghost** | transparent | `color.semantic.text-primary` | none |

### Size
| Size | Height | Padding X | Font Size |
|------|--------|-----------|-----------|
| **sm** | 32px | 12px | 12px |
| **md** | 40px | 16px | 14px |
| **lg** | 48px | 24px | 16px |

### States
| State | Change |
|-------|--------|
| **default** | Base styles |
| **hover** | Background darkens one step (500 → 600) |
| **active** | Background darkens two steps (500 → 700) |
| **disabled** | Opacity 0.5, no pointer events |
| **loading** | Spinner replaces text, no pointer events |

## Common Properties
- Border radius: `radius.md` (8px)
- Font weight: `font.weight.medium` (500)
- Font family: Inter
- Transition: background-color 150ms ease

## Figma Component Structure

```
Button (Component Set)
├── type=primary, size=md, state=default
│   ├── [Icon Left] (optional, instance swap)
│   ├── Label (text, bound to type variable)
│   └── [Icon Right] (optional, instance swap)
├── type=primary, size=md, state=hover
├── type=primary, size=md, state=active
├── type=primary, size=md, state=disabled
├── type=primary, size=sm, state=default
│   ... (all size × state combinations)
├── type=secondary, size=md, state=default
│   ... (all combinations)
├── type=danger, ...
└── type=ghost, ...
```

## Usage in Code (CSS Variables)

```css
.button-primary {
  background: var(--component-button-primary-bg);
  color: var(--component-button-primary-text);
  border-radius: var(--component-button-primary-border-radius);
  padding: var(--component-button-primary-padding-y) var(--component-button-primary-padding-x);
  font-size: var(--component-button-primary-font-size);
  font-weight: var(--component-button-primary-font-weight);
}

.button-primary:hover {
  background: var(--component-button-primary-bg-hover);
}
```
