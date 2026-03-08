# 📜 Rules and skills reference

The reNgine-ng repository contains **Cursor rules** (`.cursor/rules/*.mdc`) and **skills** (`.cursor/skills/`) so that AI assistants (Cursor, Claude) follow project conventions and centralizations. This page lists them and when to use them.

---

## 📌 Rules (`.cursor/rules/`)

| Name | File | When it applies | Main topics |
|------|------|-----------------|-------------|
| **rengine-ng-coding** | `.cursor/rules/rengine-ng-coding.mdc` | Always (`alwaysApply: true`) | KISS, DRY, SOLID; scan config architecture; type hints; tests; Ruff; no new deps/CI without approval |
| **rengine-ng-security** | `.cursor/rules/rengine-ng-security.mdc` | Always (`alwaysApply: true`) | Paths (`reNgine.core.path`), logs (no f-strings for user data), URLs, XSS/escaping, file permissions, exceptions, external scripts |
| **rengine-ng-tests** | `.cursor/rules/rengine-ng-tests.mdc` | Always (`alwaysApply: true`) | `BaseTestCase`, `TestDataGenerator`, anonymization, determinism, `make test`, test layout under `web/<app>/tests/` |
| **rengine-ng-frontend** | `.cursor/rules/rengine-ng-frontend.mdc` | Frontend / DataTables / templates (globs or manual) | JS style, DataTables server-side, load order, escape.js, column definitions, filters, `FILTER_CONTEXT_*` |
| **rengine-ng-python-backend** | `.cursor/rules/rengine-ng-python-backend.mdc` | Backend Python (`web/**/*.py`) | Layering, `ModuleLogger` and `log_line` only, Python style and simplifications |
| **rengine-ng-secator** | `.cursor/rules/rengine-ng-secator.mdc` | Secator, workflows, scans, tasks | Commands to list workflows/scans/tasks; Secator documentation links |

Rules with `alwaysApply: true` are automatically included in the AI context in Cursor; others apply by file glob or when you reference them (e.g. @-mention the rule file).

---

## Skill (`.cursor/skills/`)

| Name | Path | When to use | Main topics |
|------|------|-------------|-------------|
| **rengine-ng-context** | `.cursor/skills/rengine-ng-context/SKILL.md` | Contributing, implementing features, debugging, or when asking about stack/architecture | Stack (Django, PostgreSQL, Secator, DataTables); conventions; scan config; Secator commands; references (reference.md, secator-tools.md) |

The skill is used by the AI when the task involves project context (e.g. "how does reNgine-ng work?", "where is scan config resolved?"). In Cursor you can request it explicitly or it may be suggested for broad tasks.

---

## Summary

- **Source of truth**: The rule and skill files in the repository are the authoritative reference; this wiki page is a quick index.
- **Path in repo**: From the rengine-ng repository root: `.cursor/rules/` and `.cursor/skills/rengine-ng-context/`.
- For how to get the best from AI with these rules and skills, see [AI-assisted coding](dev-ai-coding).
