
## 2024-05-30 - [XSS] Regex-based HTML Escaping for Attribute Injection
**Vulnerability:** The `escapeHtml` functions in `content.js` and `ui.js` used a DOM-based strategy (`div.appendChild(document.createTextNode(str)); return div.innerHTML;`) which escapes `<` and `>` but silently fails to escape quotes (`"` and `'`), making it vulnerable to XSS attribute injection if the returned string is placed inside an HTML attribute.
**Learning:** `innerHTML` does not encode quotes by default in most browser implementations when reading from it.
**Prevention:** Always use regex-based replacements `(&, <, >, ", ')` for HTML escaping or built-in secure sanitizers instead of relying on DOM insertion.
