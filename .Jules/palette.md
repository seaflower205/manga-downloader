## 2024-06-06 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Pure icon buttons (buttons with only SVG and no visible text) across the popup HTML lack `aria-label` attributes and the SVGs lack `aria-hidden="true"`, making them difficult for screen readers to interpret. The dynamic `makeIconButton` function also doesn't set these attributes.
**Action:** When adding new icon-only buttons statically or dynamically, always ensure they are given an `aria-label` that clearly describes their function, and that decorative SVGs inside them are marked with `aria-hidden="true"`.
