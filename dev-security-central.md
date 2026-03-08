# 🔒 Security centralization

Security-sensitive behaviour (paths, logging, URLs, XSS, exceptions) is **centralized** in specific modules. Do not reimplement or bypass these; use the listed helpers and follow the rule `rengine-ng-security.mdc`.

---

## 📁 Paths (path traversal / uncontrolled path)

- **Module**: `reNgine.core.path` and `reNgine.core.validators`.
- **Helpers**:
  - `resolve_results_dir_under_base(base_dir, results_dir)` — resolve a directory under a base path.
  - `safe_rmtree(base_dir, path)` — delete a path (only for paths already resolved via `resolve_results_dir_under_base` or equivalent).
  - `is_safe_path(basedir, path)` — check before any file access.
  - `sanitize_path_component(component)` — sanitize a single filename or path segment (e.g. workflow names, domain names used in paths).
- **Rule**: No path built from user, request, or database data without these helpers. Do not concatenate such data with `Path()`, `os.path.join()`, or pass it to `open()` without validation.

---

## Logs (log injection)

- Use **`%`-style formatting with arguments** for any log message that can contain user, request, or database data: `logger.log_line("... %s ...", value)` (or equivalent with the project logger). Do not use f-strings or string concatenation for such data.
- **Rule**: Reject patterns like `logger.info(f"... {variable}")` when `variable` is or may be externally controlled.

---

## URLs (incomplete URL substring sanitization)

- Use **`urllib.parse.urlparse(url)`** and compare `.netloc` or `.hostname` (and optionally `.scheme`). Do not use simple substring checks (e.g. `"example.com" in url`).
- URLs built from user data (display, redirects, outgoing requests) must be **validated** (allowed schemes, no `javascript:` etc.) before use.

---

## XSS and dynamic content (DOM / client-side)

- **Client**: A single implementation for HTML escaping and related helpers:
  - `web/static/custom/custom.js` — `htmlEncode` and related helpers.
  - `web/static/custom/datatables/escape.js` — `safeText`, `safeAttr`, `safeBadge`, `safeLink`, `safeTooltipTitle` for DataTables and dynamic HTML.
- Any data from the server or user that is injected into the DOM (innerHTML, template literals producing HTML, attributes like `title`, `data-*`, `href`) must go through these **before** insertion.
- **Templates**: Use `|escape` by default; use `|safe` only for content whose origin and format are understood and documented.
- **URL attributes** (href, src): In addition to HTML escaping, validate the scheme (e.g. allow only http/https) or use a dedicated helper (e.g. `sanitizeUrlForAttribute`).

---

## Exceptions (information exposure)

- **Do not** return to the client the raw exception text (`str(e)`) or a stack trace. Log the full exception server-side (`logger.exception` or equivalent), then return a **generic or sanitized** message.
- Use a central helper (e.g. `get_safe_user_message`) for user-facing messages from exceptions; for 500 or unknown errors, return a fixed generic message.

---

## Dynamic object keys (remote property injection)

- When an object key (e.g. `obj[key]`) comes from the network, API, or user, do not use it directly on a plain object. Use a **Map** or **validate the key** against an allowlist or strict format; reject values like `__proto__`, `constructor`, `prototype`.

---

## Summary table

| Risk | Central module / helpers | Rule reference |
|------|--------------------------|----------------|
| Path traversal | `reNgine.core.path`, `reNgine.core.validators`: `resolve_results_dir_under_base`, `safe_rmtree`, `is_safe_path`, `sanitize_path_component` | rengine-ng-security.mdc §1 |
| Log injection | `%` formatting with arguments; `ModuleLogger` + `log_line` only | rengine-ng-security.mdc §2 |
| URL misuse | `urllib.parse.urlparse`; validate scheme for constructed URLs | rengine-ng-security.mdc §3 |
| XSS | `web/static/custom/custom.js` (`htmlEncode`), `web/static/custom/datatables/escape.js` (`safeText`, `safeAttr`, etc.); templates `|escape` | rengine-ng-security.mdc §4 |
| Exception leakage | Sanitized/generic user message; full trace only in server logs | rengine-ng-security.mdc §8 |
| Prototype / key injection | Map or validated keys for network/API/user-derived keys | rengine-ng-security.mdc §5 |

For the full rule set (file permissions, external scripts, etc.), see the repository file `.cursor/rules/rengine-ng-security.mdc`.
