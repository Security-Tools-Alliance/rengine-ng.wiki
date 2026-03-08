# 🤖 AI-assisted coding (Cursor / Claude)

The reNgine-ng repository includes **rules** and **skills** so that AI assistants (Cursor, Claude) follow project conventions and centralizations. Using them helps keep generated code consistent with paths, DataTables, scan config, logging, and security rules.

---

## 📂 Where rules and skills live

- **Rules**: `.cursor/rules/*.mdc` in the rengine-ng repository root.
- **Skills**: `.cursor/skills/` (e.g. `rengine-ng-context` with `SKILL.md` and reference files).

If you open the project in Cursor (or an IDE that reads `.cursor/rules`), rules with `alwaysApply: true` are automatically included in the context. Other rules apply by file glob (e.g. when you edit `web/**/*.py` for the backend rule) or when you reference them.

---

## Rules overview

| Rule | Purpose |
|------|---------|
| **rengine-ng-coding** | General principles, scan config, type hints, tests, Ruff; no new dependencies or CI changes without approval. |
| **rengine-ng-security** | Paths, logs, URLs, XSS, file permissions, exceptions, external scripts — all must use the centralized helpers. |
| **rengine-ng-tests** | BaseTestCase, TestDataGenerator, anonymization, determinism, `make test`. |
| **rengine-ng-frontend** | JavaScript style, DataTables (server-side, load order, escape, columns, filters). |
| **rengine-ng-python-backend** | Layering, ModuleLogger / log_line only, Python style. |
| **rengine-ng-secator** | Listing workflows/scans/tasks; Secator documentation. |

For the full table and file paths, see [Rules and skills reference](dev-rules-reference).

---

## Skill: rengine-ng-context

The **rengine-ng-context** skill provides:

- Technology stack (Django, PostgreSQL, Secator, DataTables, etc.).
- Conventions and important paths (scan config, datatables helpers, logging).
- How to list Secator workflows, scans, and tasks.
- Pointers to `reference.md` and `references/secator-tools.md`.

Use it (or ask the AI to use it) when contributing, implementing a feature, or debugging. Reference: `.cursor/skills/rengine-ng-context/SKILL.md` in the repo.

---

## Good practices with AI

1. **Open the project in Cursor** so that project rules are loaded (especially those with `alwaysApply: true`).
2. **For a specific task**, mention the relevant rule or skill (e.g. “follow rengine-ng-security for path handling” or @-mention the rule file) so the AI applies the right constraints.
3. **Do not duplicate rules in prompts**: the rule files are the source of truth; this documentation points to them.
4. **After generation, verify**:
   - Paths built from user/request/DB data use `reNgine.core.path` and validators.
   - Dynamic HTML uses the central escape helpers (`htmlEncode`, safeText, safeAttr, etc.).
   - DataTables use the shared backend and frontend helpers; no ad-hoc init or duplicate column logic.
   - Logging uses `ModuleLogger` and `log_line(...)` only; no direct `logger.info`/`logger.debug` with user-controlled data in the message (use `%` formatting).

---

## Cross-references

- [Rules and skills reference](dev-rules-reference) — Full table and when each rule/skill applies.
- [Concepts and centralizations (3.0)](dev-concepts-3.0) — What must stay centralized and where.
