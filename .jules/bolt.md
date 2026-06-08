## 2024-05-24 - Throttling DOM Observers in Background Extensions
**Learning:** For continuous DOM observations (like `MutationObserver` bridges) in Chrome Extension content scripts, `requestAnimationFrame` is aggressively throttled or completely paused in background tabs, halting operations.
**Action:** Always use a boolean lock with `setTimeout` (e.g. 50ms) instead of `requestAnimationFrame` for throttling background process listeners, ensuring tasks run reliably even when the tab is out of focus.
