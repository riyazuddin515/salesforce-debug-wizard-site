# Privacy Policy — Salesforce Debug Wizard

**Effective Date:** December 28, 2026  
**Extension ID (Chrome Web Store):** `icmjmmheofkikaocildkjccphgoaania`  
**Repository:** https://github.com/riyazuddin515/salesforce-debug-wizard-site

## Summary

Salesforce Debug Wizard operates **entirely client-side** inside your browser. It does **not** operate any backend server, does **not** collect telemetry or analytics, and does **not** transmit Salesforce session tokens, debug logs, metadata, or user data to the developer or any third party.

## Data the Extension Accesses

When you explicitly click the extension icon on an active HTTPS Salesforce tab, the extension accesses:

- **Salesforce Session Cookie (`sid`)** — Read strictly for the active tab's normalized HTTPS Salesforce host (`*.salesforce.com`, `*.force.com`, or `*.salesforce-setup.com`).
- **Salesforce Debug Logs & Trace Flags** — Retrieved directly from your authenticated Salesforce org via Salesforce REST/Tooling/Bulk APIs (`v65.0`) when you view, search, download, delete, or manage Trace Flags.
- **UI Preferences** — Stored locally in your browser via `localStorage` (e.g., remembered user name filter in the Trace Flags toolbar).

## How Data Is Stored

- **Session ID (`sid`)** — Held in `chrome.storage.session` (in-memory browser session storage). It is **never** written to disk via `chrome.storage.local` or `chrome.storage.sync`, and is automatically cleared when the browser session ends.
- **UI Preferences** — Stored locally in browser `localStorage` on the extension origin only.

## How Data Is Transmitted

- All API requests go **directly from your browser to your active Salesforce org over HTTPS**.
- The extension enforces an origin allowlist (`validateSalesforceOrigin` / `isAllowedRequestUrl`) so `Authorization: Bearer <sid>` is never sent to non-HTTPS or non-Salesforce domains.
- No data is sent to any developer-controlled server, analytics platform, advertising network, or third-party API.

## Optional Uninstall Feedback

The extension registers a Chrome uninstall URL (`https://forms.gle/uiReDbBFhm974R679`) pointing to a voluntary feedback form. Chrome opens this URL only if you uninstall the extension; no extension data or Salesforce information is attached to the URL.

## Third-Party Data Sharing

Salesforce Debug Wizard does **not** sell, rent, share, or transfer user data to any third party.

## Contact

For privacy questions or enterprise compliance inquiries, please open an issue at https://github.com/riyazuddin515/salesforce-debug-wizard-site/issues or email riyazuddin515@gmail.com.
