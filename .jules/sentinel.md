## 2024-05-24 - [CRITICAL] Fix XSS vulnerabilities related to innerHTML

**Vulnerability:**
1. Found an insecure implementation of `escapeHtml` in `content/content.js` and `content/ui.js` which relies on inserting text into a temporary DOM node and reading its `innerHTML`. This fails to correctly escape quotes (`"` and `'`) making it unsafe to use the result inside HTML attributes.
2. Found a direct DOM-based XSS vulnerability in `popup/popup.js` (`appendStep` function), where untrusted dynamically generated content (like manga titles scraped from pages) was interpolated directly into an HTML string and assigned via `div.innerHTML`.

**Learning:**
The use of `innerHTML` for escaping data is insufficient for attributes and generally risky. Interpolating variables into template literals that are passed to `innerHTML` is a classic recipe for XSS, especially when those variables stem from an external/untrusted source (DOM of other sites).

**Prevention:**
Always implement `escapeHtml` with full regex replacement for `&`, `<`, `>`, `"`, and `'`. Ensure variables are explicitly checked for null/undefined before stringification. For dynamic DOM elements, always use `document.createElement()` and assign text to `textContent` rather than interpolating into HTML strings.
