# 🔑 Using the reNgine-ng API

You can call the reNgine-ng API from scripts, external tools, or Burp Suite using **user API keys**. This page describes how to create and use them. For programmatic access (pagination, filters), the API supports standard query parameters; see [DataTables API filters](ref-datatables-api-filters) for list endpoints. For a full list of endpoints by category (projects, scans, recon results, Secator, tools), see [API reference (full, by category)](ref-api-reference).

## 📋 API key management

### Where to find it

Open the **user menu** (top right) → **API Keys**. You need to be logged in.

### Create an API key

1. Click **Create New API Key**.
2. Enter a **name** (e.g. "Burp Suite", "CI script").
3. Submit the form. The key is **shown only once** in a modal—copy and store it securely.
4. Use the header: `Authorization: Api-Key <your-key>`.

You can create multiple keys (e.g. one per tool or environment) and revoke them individually.

### Activate / deactivate / delete

- **Deactivate**: Use the pause icon on the key row; the key stays stored but no longer authenticates.
- **Activate**: Use the play icon to turn it back on.
- **Delete**: Use the trash icon; the key is permanently removed and cannot be used again.

## Using the API

- **Base URL**: Your reNgine-ng base URL (e.g. `https://rengine.example.com`).
- **Authentication**: Send the key in the request header: `Authorization: Api-Key <key>`.
- **CSRF**: Browser-based sessions use CSRF tokens; API key requests do not require a CSRF token.

Example with `curl`:

```bash
curl -H "Authorization: Api-Key YOUR_API_KEY" "https://your-rengine-url/api/..."
```

Replace `YOUR_API_KEY` and the URL with your key and project/base path as needed. Many endpoints are scoped by project (e.g. `/api/<project_slug>/...`); check the API routes or the frontend network tab for the exact paths.

## Burp Suite integration

reNgine-ng supports integration with Burp Suite for sending findings or coordinating with scans. Use a user API key in Burp’s configuration so that requests to the reNgine-ng API are authenticated. Configure the same `Authorization: Api-Key <key>` header in the tool that talks to reNgine-ng.

## API Vault (third-party keys)

The **API Vault** (Settings → API Vault) is separate from user API keys. It stores keys for **third-party services** (e.g. OpenAI, Netlas) used by reNgine-ng (e.g. LLM analysis). Do not confuse it with the **API Keys** page, which is for authenticating **your** scripts and tools to the reNgine-ng API.

## Summary

| What | Where |
|------|--------|
| Create / manage keys for calling the API | User menu → **API Keys** |
| Header for API requests | `Authorization: Api-Key <key>` |
| Keys for external services (LLM, etc.) | Settings → **API Vault** |

For filter parameters and list endpoints, see [DataTables API filters](ref-datatables-api-filters).
