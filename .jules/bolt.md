## 2026-05-27 - Throttle MutationObserver in Content Scripts

**Learning:** When optimizing continuous DOM observers like `MutationObserver` in vanilla JS content scripts (e.g., for communication bridges), using `requestAnimationFrame` is aggressively throttled or paused in background tabs, which will halt background communication.

**Action:** Use a `setTimeout`-based approach with a reasonable interval (e.g., 50ms) and a boolean lock instead of `requestAnimationFrame`. Always ensure locks are safely released in a `try...finally` block.
