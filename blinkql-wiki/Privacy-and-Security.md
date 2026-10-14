# Privacy & Security

## The short version

**Your data never leaves your device.** Blinkql has no backend, no database and no accounts. The website is a set of static files; once it's loaded, all analysis happens inside your browser tab.

## Where your data goes

| Data | Where it goes |
|---|---|
| Local files you open | Read directly by your browser into the in-browser engine. Never sent over the network. |
| Remote files (by URL) | Fetched by your browser straight from the host you entered. Blinkql has no servers in the path. |
| Saved queries, history, settings | Stored locally in your browser (IndexedDB). Clearing site data removes them. |
| Persisted datasets (planned) | Stored in your browser's Origin Private File System, accessible only to Blinkql in your browser profile. |
| Shareable links (planned) | Contain SQL text and chart settings only, never data. ⚠️ If your SQL contains literal values (for example `WHERE employee_id = 'E1042'`), those values are part of the link. |

## Network activity you might see

- **Loading the app:** HTML, JavaScript, CSS and the DuckDB WebAssembly engine, served from Blinkql's static host.
- **Remote queries:** requests to URLs *you* entered.
- **Engine extensions:** some optional DuckDB features download an extension from the official DuckDB extension repository the first time they're used. This downloads code to your browser; nothing is uploaded.
- **Analytics:** Blinkql collects no telemetry about your files, queries or results. If anonymous page-view analytics are ever added, they will be cookieless and aggregate-only, and will be documented on this page first.

You can verify all of this in your browser's DevTools, under the Network tab.

## Security measures

- **Content Security Policy** restricting scripts to Blinkql's own origin, plus `'wasm-unsafe-eval'`, which browsers require to run WebAssembly
- **Cross-origin isolation** (COOP/COEP) headers
- **Self-hosted, version-pinned engine assets**, with no third-party CDN at runtime
- **Lockfile-pinned dependencies** with automated vulnerability alerts (Dependabot)
- **Sandboxed execution:** SQL runs inside your own browser and can only access data you loaded or URLs you provided

## Reporting a vulnerability

Please **don't** open a public issue for security problems. Report them privately through [GitHub's private vulnerability reporting](https://github.com/Karthik-beta/Blinkql/security) on the repository's Security tab. Reports are acknowledged as quickly as possible, and reporters are credited in the fix's release notes unless they prefer otherwise.
