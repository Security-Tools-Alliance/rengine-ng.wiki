# 👩‍💻 Developer guide

This section is for **contributors** working on the reNgine-ng codebase (backend, frontend, tests). After version 3.0, the project relies on **concepts and centralizations** that must be respected; this guide describes where to find the rules and how to use **AI-assisted coding** (Cursor / Claude) with the rules and skills in the repository.

For general contribution workflow (issues, branching, commits, code style, Ruff, pre-commit), see the [Contributing guide](Contributing) in this wiki, which points to the repository [CONTRIBUTING.md](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CONTRIBUTING.md). The developer guide **complements** that with the "where" and "how" of centralizations and AI usage.

---

## 📑 Contents

- [Concepts and centralizations (3.0)](dev-concepts-3.0) — Scan config, DataTables, logging, Secator, scheduling, and the single-source modules to use.
- [DataTables (backend and frontend)](dev-datatables) — Backend helpers, frontend modules, filters, column maps, and checklist for adding tables or columns.
- [Security centralization](dev-security-central) — Paths, logs, URLs, XSS/escaping, exceptions, and where each is centralized.
- [AI-assisted coding (Cursor / Claude, rules, skills)](dev-ai-coding) — How to use the repository rules and skills so that AI-generated code respects conventions.
- [Rules and skills reference](dev-rules-reference) — Table of all `.cursor/rules` and `.cursor/skills` with when to use them and what they cover.

---

## Quick links

| Topic | Page |
|-------|------|
| Scan parameters, DataTables, logging, Secator | [Concepts and centralizations (3.0)](dev-concepts-3.0) |
| Adding or changing DataTables / columns / filters | [DataTables](dev-datatables) |
| Safe paths, HTML escaping, exceptions | [Security centralization](dev-security-central) |
| Using Cursor/Claude with project rules | [AI-assisted coding](dev-ai-coding) |
| List of rules and skills | [Rules and skills reference](dev-rules-reference) |

---

## Reference (technical)

Technical reference pages are grouped in the **Reference** section of the sidebar:

- [DataTables API filters](ref-datatables-api-filters) — Filter query parameters and semantics for server-side list endpoints.
- [API (developer reference)](ref-api) — DRF API, authentication, base URL, pagination, and links to filter docs and usage-api.
- [Make and commands](ref-make) — Make targets for tests, Ruff, backup/restore, dev environment, migrations.
- [Development mode (dev_up) and debugging](ref-dev-up) — Ports exposed, step debug (debugpy), DB connection (DBeaver), Redis, auto-reload.

---

*See also: [Contributing](Contributing) | [CONTRIBUTING.md](https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/CONTRIBUTING.md) in the repository.*
