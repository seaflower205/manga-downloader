## 2024-06-03 - Optimizing Vanilla JS MutationObserver
**Learning:** Continuous DOM observers like `MutationObserver` without framework wrappers can easily cause starvation or lock the main thread if mutations happen rapidly (like streaming data changes).
**Action:** Always prefer throttling (e.g., using `requestAnimationFrame` with boolean locks that are released via `try...finally`) over generic debouncing or raw execution for layout/bridge observers to preserve JS UI responsiveness.
