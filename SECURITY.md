# Security Policy & Architecture — Salesforce Debug Wizard

**Extension ID (Chrome Web Store):** `icmjmmheofkikaocildkjccphgoaania`  
**Manifest Version:** 3 (`minimum_chrome_version: "102"`)  
**Repository:** https://github.com/riyazuddin515/salesforce-debug-wizard

This document summarizes the extension's permission scope, security controls, and data flow for enterprise security reviews (including Palo Alto Prisma Browser allowlisting).

## Permissions Justification

| Permission | Scope | Justification |
| --- | --- | --- |
| `cookies` | Host-scoped to HTTPS Salesforce domains only | Reads the active tab's `sid` cookie when the user clicks the extension icon so the extension can call Salesforce APIs on the user's behalf without requiring a separate login. |
| `storage` | `chrome.storage.session` only | Temporarily stores the active org's `sid` in memory for the current browser session so the newly opened extension tab can access it. Never persisted to `storage.sync` or `storage.local`. |

The extension does **not** request `tabs`, `activeTab` is not declared, and `notifications`, `clipboardWrite`, `scripting`, `webRequest`, and `<all_urls>` are **not** used.

### Host Permissions

Restricted strictly to HTTPS Salesforce domains:

- `https://*.force.com/*`
- `https://*.salesforce.com/*`
- `https://*.salesforce-setup.com/*`

## Content Security Policy

Strict Manifest V3 extension page CSP:

```json
"content_security_policy": {
  "extension_pages": "script-src 'self'; object-src 'self';"
}
```

No `unsafe-eval`, no `unsafe-inline`, and no remote scripts are permitted.

## Key Security Controls

1. **Host-Scoped Session Cookie Lookup (`public/background.js`)**
   - Triggered only on explicit `chrome.action.onClicked` user action.
   - Validates `url.protocol === "https:"` and exact Salesforce suffix matching (`salesforce.com`, `force.com`, `salesforce-setup.com`).
   - Normalizes `.lightning.force.com` and `.my.salesforce-setup.com` hosts to `.my.salesforce.com` before calling `chrome.cookies.get` / `chrome.cookies.getAll` scoped to `url: "https://<host>/"`.
   - Verifies cookie domain ownership via exact suffix matching (`isCookieMatchingHost`) before accepting a `sid` value.

2. **Outbound Request Origin Guard (`src/utility/services.js` & `src/utility/salesforce.js`)**
   - Uses native browser `fetch` (zero third-party HTTP client dependencies).
   - Every API call passes through `isAllowedRequestUrl`, which rejects non-HTTPS URLs, URLs with embedded credentials or non-default ports, and any host outside the Salesforce suffix allowlist.
   - Relative `/services/data/` paths are permitted only during local Vite development builds.

3. **Input Validation & Encoding**
   - `?host=` query parameter is validated with `validateSalesforceOrigin` before use or `chrome.storage.session` lookup.
   - Salesforce record IDs are validated against `^[a-zA-Z0-9]{15}(?:[a-zA-Z0-9]{3})?$` before SOQL interpolation.
   - SOQL string literals escape `\` before `'` via `escapeSoqlString`.
   - Pagination cursors are validated with `isSafeSalesforceApiPath`.
   - URL parameters for View Log links are encoded with `encodeURIComponent`.

4. **Minimal Attack Surface**
   - Copy-to-clipboard uses `navigator.clipboard.writeText()` only (no `document.execCommand("copy")` fallback or `clipboardWrite` permission).
   - No backend servers, no telemetry, no remote code execution, and no runtime `eval`.
   - All UI IDs are generated using the browser's built-in `crypto.randomUUID()`.

## Data Flow

```mermaid
flowchart LR
    A["User clicks extension icon\non HTTPS Salesforce tab"] --> B["background.js reads host-scoped\n'sid' cookie via chrome.cookies"]
    B --> C["Stores 'sid' in memory\n(chrome.storage.session)"]
    C --> D["Opens extension tab:\nindex.html?host=https://<org>"]
    D --> E["App validates origin &\nreads 'sid' from session storage"]
    E --> F["Native fetch() to\nhttps://<org>/services/data/v65.0/*"]
```

No data leaves the user's browser except direct HTTPS requests to the authenticated Salesforce org.

## Reporting a Vulnerability

If you discover a security issue, please report it privately via GitHub Security Advisories or open an issue without including sensitive org data or session tokens at:  
https://github.com/riyazuddin515/salesforce-debug-wizard/security/advisories
