
## 2024-06-07 - Unsafe HTML serialization and injection

**Vulnerability:** XSS via unsafe HTML injection. Found multiple instances:
1. Custom `escapeHtml` used `document.createElement('div').innerHTML` combined with `createTextNode`. This fails to escape quotes (`"` and `'`), allowing attribute injection XSS.
2. In `popup/popup.js`, the Smart Diagnostics feature rendered `tab.title` directly into `innerHTML` via `appendStep`, allowing Cross-Site Scripting if a user visits a maliciously crafted page.

**Learning:**
1. Using the DOM (`createTextNode` + `innerHTML`) for escaping HTML is dangerous because it only encodes `<`, `>`, and `&`. It does NOT encode quotes, which is critical when the escaped output is placed inside HTML attributes.
2. Even in diagnostic or utility UIs, all variable inputs (like `tab.title` from arbitrary sites) must be strictly sanitized and escaped before DOM insertion.

**Prevention:**
1. Use regex-based full replacement (`&`, `<`, `>`, `"`, `'`) for HTML escaping, and handle null/undefined explicitly.
2. Always sanitize/escape inputs before injecting into `innerHTML`, or prefer `textContent` and `createElement` for dynamic data.
