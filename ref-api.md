# 🔌 API (developer reference)

Technical reference for developers: the reNgine-ng REST API is built with **Django REST Framework (DRF)**. It is used by the web frontend and by external tools (Burp Suite, scripts). For end-user API key management and usage, see [Using the API](usage-api).

---

## 🔐 Authentication

- **Header:** `Authorization: Api-Key <your_api_key>`
- Requests authenticated with an API key do **not** require a CSRF token.
- API key creation, activation, deactivation, and deletion: [Using the API](usage-api).

---

## Base URL and routes

- **Base URL:** `<deployment_base_url>/api/` (e.g. `https://rengine.example.com/api/`).
- Route definitions: `web/api/urls.py` (router and path entries). The main URLconf includes the API at `path("api/", include("api.urls", "api"))` in `web/reNgine/urls.py`.
- Many list endpoints are **project-scoped**: the project context is derived from the request (e.g. session or query parameters). Data returned is limited to the current project.

---

## Pagination and filters

- List endpoints are **paginated**.
- **Optional query parameters** allow filtering and ordering. For DataTables list endpoints (scopes, targets, subdomains, scan history, activity logs, etc.), parameter names and semantics are documented in [DataTables API filters](ref-datatables-api-filters).

---

## Burp Suite integration

External tools such as Burp Suite use the same API with an API key. Setup and usage: [Using the API](usage-api).

---

## Summary

| Topic | Reference |
|-------|-----------|
| Auth, API key header | This page |
| Key management (create, delete, etc.) | [Using the API](usage-api) |
| List endpoints, filter parameters | [DataTables API filters](ref-datatables-api-filters) |
| Full endpoint list by category (projects, scans, recon, Secator, tools) | [API reference (full, by category)](ref-api-reference) |
| Route definitions | `web/api/urls.py` |
