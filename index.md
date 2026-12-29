# Salesforce Debug Wizard

View, search, download and delete Salesforce debug logs, filter by username, and manage trace flags — free Chrome extension.

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/icmjmmheofkikaocildkjccphgoaania)**

Salesforce's native debug log pages make you open logs one by one. Debug Wizard gives you one screen for the whole job: every log in a searchable table, search across all logs at once, one-click download and bulk delete, and trace flag management without digging through Setup. It runs entirely in your browser — no backend server, no analytics, and your session token and logs never go anywhere except your own Salesforce org.

## Search across all debug logs

Type an Account Id, error text, or any string and find which logs contain it. Matching logs are highlighted in the list — no more opening logs one at a time.

![Searching across Salesforce debug logs](screenshots/debug-logs-search.png)

## Read logs with Debug, Queries, DML, Exceptions, Callouts and Limits filters

Open a log and jump straight to the parts that matter. USER_DEBUG output is shown cleanly (JSON pretty-printed), and the search term is highlighted with match navigation.

![Debug log detail with USER_DEBUG output and filters](screenshots/log-detail-debug.png)

## Manage user trace flags

Create, edit and delete trace flags for any user, with debug level and start/expiration times — without leaving the extension.

![User trace flags management](screenshots/trace-flags.png)

## Dark mode

Easy on the eyes for late-night debugging sessions.

![Salesforce Debug Wizard in dark mode](screenshots/dark-mode.png)

## Features

- **Search across logs** — find an Id, error, or string across every debug log in the org
- **Filter by user** — see only one user's logs
- **Bulk actions** — download selected logs as a zip, delete selected logs, or delete all (up to 2,000) in one click
- **Log detail filters** — Debug, Queries (SOQL), DML, Exceptions, Callouts, Limits
- **Trace flags** — create, update and delete user trace flags
- **Live debugger toggle** — start/stop capturing with a countdown indicator
- **Dark mode**
- **Private by design** — client-side only, no data collection

## How to use

1. Install the extension from the Chrome Web Store and pin it to your toolbar.
2. Open any Salesforce org (Production, Sandbox, or Developer Edition) and sign in.
3. Click the extension icon — your debug logs open in a new tab.

## Links

- [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/icmjmmheofkikaocildkjccphgoaania)
- [Privacy Policy](privacy)
- [Security](SECURITY)
- Questions or feedback: [open an issue](https://github.com/riyazuddin515/salesforce-debug-wizard-site/issues) or email riyazuddin515@gmail.com

Developed by Riyazuddin Mohammed.
