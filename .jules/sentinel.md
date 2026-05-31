## 2024-05-31 - [Fix XSS in HTML Escaping]
**Vulnerability:** The custom `escapeHtml` function relied on text node insertion and reading `.innerHTML` to escape strings. This method failed to escape quotes (`"` and `'`), making it vulnerable to Cross-Site Scripting (XSS) via attribute injection.
**Learning:** Using DOM manipulation (`innerHTML` of text nodes) is insufficient for comprehensive escaping. It focuses on preventing text-based injection but leaves attributes exposed when the escaped string is embedded within HTML tags.
**Prevention:** Always use a comprehensive regex-based replacement covering all critical HTML entities (`&`, `<`, `>`, `"`, and `'`) to ensure strings are fully sanitized against all injection contexts.
