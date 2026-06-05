## 2024-06-06 - Incomplete HTML Escaping using innerHTML
**Vulnerability:** The `escapeHtml` function implemented via `createTextNode` and `innerHTML` failed to escape quotation marks (`"` and `'`), potentially leading to Cross-Site Scripting (XSS) if the escaped value is inserted into an HTML attribute.
**Learning:** Using browser DOM APIs for escaping might look clean but has edge cases. Specifically, creating a text node and reading `innerHTML` escapes `<` and `>`, but quotes are generally untouched because they don't have to be escaped in normal text nodes.
**Prevention:** Implement HTML escaping using comprehensive regex replacement covering `&`, `<`, `>`, `"`, and `'`. Ensure `null`/`undefined` inputs are explicitly handled.
