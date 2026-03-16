# Secator Tag routing (reference)

This page documents how reNgine-ng routes **Secator Tag** findings to the correct data models and repositories. It is part of the reference section (ref-xxx).

---

## Overview

Secator tasks emit findings of type **Tag** with `category`, `name`, `match`, and `value`. Instead of storing all tags in the generic **Technology** model, reNgine-ng uses a **centralized tag dispatcher** that routes specific `(category, name)` pairs to dedicated repositories and models (DomainInfo, EndPoint, IpAddress, etc.). Tags that are ignored or left for later still fall back to Technology or are not persisted.

---

## Inventory of Secator tasks that emit Tags

| Task | category | name(s) | match | value | reNgine target / status |
|------|----------|---------|-------|-------|-------------------------|
| **getasn** | info | asn | IP or host | ASN line | **IpAddress** (if input is IP) or **DomainInfo** (if input is domain) – ASN stored in extra_data. |
| **gf** | url_pattern | (pattern name) | URL | URL | **EndPoint** – `matched_gf_patterns`. |
| **gitleaks** | secret | RuleID | File:Line:Col | Secret | **Secret** – SecretRepository.save_from_secator_tag; value stored in plain text (reconnaissance). |
| **jswhois** | info | whois | domain | raw whois | **DomainInfo** – `extra_data["raw_whois"]`. |
| **netdetect** | info | net_interface, net_cidr | localhost | adapter/CIDR | **Ignored** – not stored. |
| **prompt** | info | user_input | auto/prompt | input | **Ignored for now** – user validation. |
| **trivy** | secret | RuleID | Target | Match | **Secret** – SecretRepository.save_from_secator_tag; value in plain text (reconnaissance). |
| **trufflehog** | secret | rule_id | file/path | raw | **Secret** – SecretRepository.save_from_secator_tag; value in plain text (reconnaissance). |
| **urlparser** | info | url_root, url_base, url_query, url_param | base_url | value | **Intermediate task** (e.g. workflow url_params_fuzz) – no special routing; fallback Technology or ignore. |
| **wafw00f** | info | waf | url | waf_name | **Subdomain.waf** (M2M Waf) – optional, to be implemented later. |

---

## Target models

- **Technology** – default for tags without a dedicated handler; `name`, `value` (500 chars), `category`, `stored_response_path`; associated to Subdomain or EndPoint via `_associate_technology(match)`.
- **DomainInfo** – `extra_data` (JSON): `raw_whois` (jswhois), `asn` (getasn when input is domain/host).
- **IpAddress** – `extra_data` (JSON) used for getasn when input is IP: ASN info stored under a dedicated key (e.g. `asn`).
- **EndPoint** – `matched_gf_patterns` (10000 chars), `screenshot_path` – gf (url_pattern).
- **Secret** – scan_history, rule_name, matched_at, source (gitleaks/trufflehog/trivy), value (plain text for reconnaissance), extra_data, discovered_date – gitleaks, trivy, trufflehog (category=secret).
- **Subdomain** – `waf` (M2M **Waf**) – wafw00f to be documented and implemented later.
- **Waf** – name, manufacturer – optional routing later.

---

## Centralized dispatcher

The API view for Secator findings (`SecatorFindingCreate` / `SecatorFindingUpdate`) does **not** branch with multiple `if (name == "whois")` / `if (category == "url_pattern")`. Instead it calls a single **dispatch_secator_tag** function (in `reNgine.secator.tag_routing`).

1. For `finding_type == "tag"`, the view calls `dispatch_secator_tag(finding_data, scan_history_id, target_id, validate_scan_context_fn)`.
2. The dispatcher resolves `category` and `name` from the payload.
3. It checks if the tag is in the **ignored** set (e.g. net_interface, net_cidr, user_input) → returns “ignored” and the view responds 200 with a synthetic id without persisting.
4. It looks up a **handler** for `(category, name)` or `(category, None)` in the registry.
5. If a handler exists, it is called; on success the view returns 200 with the saved object’s id; on failure 422 (CREATE) or 400 (UPDATE).
6. If no handler is found, the view continues with `get_repository_for_finding_type("tag")` → **TechnologyRepository** (default).

Handlers are registered in `web/reNgine/secator/tag_routing.py` (e.g. whois → DomainRepository.save_raw_whois_from_secator_tag, url_pattern → EndpointRepository.add_gf_pattern_from_secator_tag, asn → save_asn_from_secator_tag which delegates to Ip or DomainInfo by input type).

---

## Out-of-scope and synthetic IDs

When a Secator finding (e.g. subdomain, endpoint) is **out of scope** for the current target/scope (e.g. the host is not in the scope’s allowed set), the API does not persist it. The view returns **200** with a **synthetic ID** so that Secator can continue its run without failing. The finding is not stored in reNgine-ng. Scope restriction is defined in [Scopes – Restrict findings to target](usage-scope#restrict-findings-to-target).

---

## Routing rules summary

- **getasn** (info, name=asn): route to IpAddress or DomainInfo depending on whether `match` is an IP address or a host/domain; store ASN line in extra_data.
- **netdetect**: **ignore** – do not persist.
- **prompt**: **ignore** for now.
- **Secrets** (gitleaks, trivy, trufflehog): route to **Secret** model via SecretRepository.save_from_secator_tag; value stored in plain text (reconnaissance context).
- **urlparser**: **intermediate task** (e.g. url_params_fuzz workflow); no dedicated routing, fallback Technology or ignore.
- **waf** (wafw00f): document and implement optionally later (Subdomain.waf + Waf).

---

## Related

- [Secator (Scan Engine)](usage-secator)
- [API (developer reference)](ref-api)
- Route definitions and Secator finding API: `web/api/views.py`, `web/reNgine/secator/tag_routing.py`
