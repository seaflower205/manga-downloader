## 2026-05-31 - Manual WAI-ARIA Management in Vanilla JS
**Learning:** Custom UI components (like navigation tabs and dynamic icon-only buttons) require manual WAI-ARIA attribute management (`role`, `aria-selected`, `aria-controls`, `aria-label`, `aria-hidden` for SVGs) and state toggling for proper accessibility in this vanilla JS codebase.
**Action:** Always manually add WAI-ARIA attributes in HTML templates and dynamically update states like `aria-selected` via JavaScript listeners when building or modifying custom vanilla JS UI components.
