## 2024-05-19 - Accessible Custom Tabs
**Learning:** Vanilla JS tabs using `display: none`/`block` require manual management of `aria-selected`, `aria-controls`, `role="tab"`, `role="tablist"`, and `role="tabpanel"` attributes to ensure proper screen reader support. SVG icons within these tabs also need `aria-hidden="true"` to avoid verbose announcements.
**Action:** When building custom tab components without a framework, always pair the visual active class toggle with the corresponding `aria-selected` state update in the JavaScript handler.
