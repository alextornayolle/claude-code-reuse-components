# Design system inventory: Faro

## Sources of truth
- Tokens: `styles/tokens.css`
- Components: `styles/components.css`
- Reference page: `index.html`

## Components
| Need | Use | Variants | Do not |
|---|---|---|---|
| Action | `.button` | `.button--quiet` for secondary actions | Restyle links as buttons |
| Group of content | `.card` | none | Add shadows or gradients |
| Status or label | `.badge` | none | Use it as a button |
| Form control | `.field` + `.field__input` | `.field__error` for errors | Style bare inputs |
| Page header | `.topbar` | none | Create a second navigation style |
| Page width | `.page` | none | Set a new max width |
| Vertical spacing | `.stack` | `.stack--lg` between sections | Add margins to children |
| Columns | `.grid` | none | Write a new grid for equal cards |
| Price figure | `.price` | none | Use it for headings |
| Choice between two views | `.switch` + `.switch__option` around a radio | none | Use it for on/off settings or form answers |
| Comparison data | `.table` around a `<table>` | none | Use it for layout |

## Decisions that a token cannot express
- One primary button per section. Everything else is `.button--quiet`.
- Headings use the serif font at normal weight. Never bold.
- Depth comes from borders, not shadows.
