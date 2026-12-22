# Privacy & Security

## The short version

**Your data never leaves your device.** Blinkql has no backend, no database and no accounts. The website is a set of static files; once it's loaded, all analysis happens inside your browser tab.

## Where your data goes

| Data | Where it goes |
|---|---|
| Local files you open | Read directly by your browser into the in-browser engine. Never sent over the network. |
| Remote files (by URL) | Fetched by your browser straight from the host you entered. Blinkql has no servers in the path. |
| Saved queries and history | Stored locally in your browser (IndexedDB). **Clear all data on this device** removes them. |
| Query tabs | Stored locally in your browser (`localStorage`), separately for each browser tab. **Clear all data on this device** removes them. |
| Imported files | A copy is kept in your browser's Origin Private File System, accessible only to Blinkql in your browser profile, so the tables come back after a reload. **Forget** on a table deletes its copy; **Clear all data on this device** removes them all. Remote files are not copied. |
| Share links | Contain SQL text and chart settings only, never data, in the part of the link after `#`, which browsers don't send to any server. Whoever opens a link runs the query on their own files. ⚠️ If your SQL contains literal values (for example `WHERE employee_id = 'E1042'`), those values are part of the link; the **Share query** dialog lists them before you copy it. |

## Network activity you might see

- **Loading the app:** HTML, JavaScript, CSS and the DuckDB WebAssembly engine, served from Blinkql's static host.
- **Remote queries:** requests to URLs *you* entered.
- **Engine extensions:** some DuckDB features, including the Parquet and JSON readers, are extensions that load the first time they're used. Blinkql serves them from its own origin, pinned to one version and checked against published checksums when the app is built; your browser never contacts DuckDB's extension repository. This downloads code to your browser; nothing is uploaded.
- **Analytics:** Blinkql collects no telemetry about your files, queries or results. If anonymous page-view analytics are ever added, they will be cookieless and aggregate-only, and will be documented on this page first.

You can verify all of this in your browser's DevTools, under the Network tab.

## Security measures

- **Content Security Policy** restricting scripts to Blinkql's own origin, plus `'wasm-unsafe-eval'`, which browsers require to run WebAssembly
- **Cross-origin isolation** (COOP/COEP) headers
- **Self-hosted, version-pinned engine assets and extensions**, checksum-verified at build time, with no third-party CDN or extension repository at runtime
- **Lockfile-pinned dependencies** with automated vulnerability alerts (Dependabot)
- **Sandboxed execution:** SQL runs inside your own browser and reads the data you loaded and any file or web address the query names. A query opened from a share link asks before it runs if it reads files or web addresses or changes settings, because a query someone else wrote could send data from your tables to another website

- **Independent checks:** [OpenSSF Best Practices](https://www.bestpractices.dev/projects/18006) passing badge and OpenSSF Baseline, [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/Karthik-beta/Blinkql) on every change, CodeQL code scanning, signed build provenance and an SBOM for each release ([how to verify them](https://github.com/Karthik-beta/Blinkql/blob/main/SECURITY.md)), an [A+ TLS grade from SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=blinkql.karthik.nz), and a [Security Assessment](Security-Assessment) of the threats we've considered

## Reporting a vulnerability

Please **don't** open a public issue for security problems. Report them privately through [GitHub's private vulnerability reporting](https://github.com/Karthik-beta/Blinkql/security) on the repository's Security tab. Reports are acknowledged as quickly as possible, and reporters are credited in the fix's release notes unless they prefer otherwise.
