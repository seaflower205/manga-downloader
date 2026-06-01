
## 2024-05-24 - [Incomplete HTML Escaping Flaw]
**Vulnerability:** The existing `escapeHtml` functions in `content/content.js` and `content/ui.js` used a hack where text was inserted into a text node and then serialized by reading `.innerHTML`. This failed to escape quotes (`'` and `"`), exposing the application to XSS via attribute injection when using the output of `escapeHtml` inside HTML tags. Additionally, `popup/popup.js` injected text directly into `innerHTML` for the diagnostics panel.
**Learning:** Using DOM properties like `innerHTML` to sanitize output is insufficient and error-prone because it does not reliably escape all necessary special characters, particularly those needed for attribute contexts.
**Prevention:** Always use robust regex-based replacing or built-in secure sanitization APIs that handle ALL HTML-sensitive characters (`&`, `<`, `>`, `"`, `'`). Instead of building strings for DOM updates, use `createElement` and `textContent`.
