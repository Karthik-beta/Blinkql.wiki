# Roadmap & Milestones

Blinkql is built in milestones. Each one ends with a working, deployed app and, where relevant, published benchmark results. Progress is tracked in [GitHub Milestones](https://github.com/Karthik-beta/Blinkql/milestones) and issues.

Legend: ✅ Done · 🛠️ In progress · 🔜 Planned

```mermaid
flowchart LR
  M0["M0<br/>Foundations"] --> M1["M1<br/>Core query loop"] --> M2["M2<br/>Perf pass I"] --> M3["M3<br/>Explore & visualize"]
  M3 --> M4["M4<br/>Big files & persistence"] --> M5["M5<br/>Operations pack"] --> M6["M6<br/>Perf pass II"] --> M7["M7<br/>v1.0"] --> M8["M8<br/>Excel, reports<br/>& logistics"]
  M8 --> M9["M9<br/>Explore results"] --> M10["M10<br/>Summarise<br/>without SQL"] --> M11["M11<br/>Engine 2.0<br/>& editor"]
  M11 --> V17["v1.7<br/>Quality & trust"] --> M12["M12<br/>Workbooks"] --> M13["M13<br/>Notebooks<br/>& reports"] --> M14["M14<br/>Opt-in assistant"] --> M15["M15<br/>Clean & scale"]
```

Version 1.5 (M9–M11) completes the everyday loop: find, slice and summarise a large file without writing SQL, and a modern editor for those who do. Version 1.9 (M12) makes work repeatable: keep an analysis as a file and re-run it on next month's export. Version 2.0 (M13–M15) builds on it with notebooks, an opt-in assistant and data clean-up. Everything stays in the browser, with no backend and no account.

## M0: Foundations ✅

*Goal: a solid base so every later change is fast, safe and measurable.*

- Vite + React + TypeScript (strict) scaffold with shadcn/ui and Tailwind CSS
- Biome, Vitest and Playwright configured
- GitHub Actions CI: typecheck, lint, test, build
- Vercel production and preview deployments, with cross-origin isolation headers
- Benchmark harness skeleton and deterministic dataset generator
- Issue and PR templates, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`
- Landing page that says what Blinkql is, says plainly that it's a work in progress, and invites contributors, designed to the [Design Language](Design-Language#12-marketing-surfaces) ([#72](https://github.com/Karthik-beta/Blinkql/issues/72))

**Exit criteria:** CI green on `main`; app shell live at blinkql.vercel.app (now blinkql.karthik.nz); landing page live, showing work-in-progress status and inviting contributors; `pnpm bench` runs end to end on a stub scenario.

## M1: Core query loop (intentionally naive) ✅

*Goal: a working workbench, and an honest baseline.*

- Load DuckDB-wasm; import CSV, Parquet and JSON by drag and drop
- SQL editor with a run shortcut, a results table and a table list
- Readable error messages
- A deliberately simple implementation: results converted to row objects, kept in React state and rendered as a plain table

**Exit criteria:** a 1M-row file queried end to end; **baseline benchmark (P-01) published**.

## M2: Performance pass I, never block the UI ✅

- Results kept as Arrow, with lazy cell reads (no row-object conversion)
- Results stored outside React state
- Virtualized results grid
- Streaming record batches
- Query cancellation and superseded-query handling

**Exit criteria:** no main-thread task over 50 ms during queries; write-ups P-02 to P-06 published.

## M3: Explore & visualize ✅

- Schema browser with column types and statistics; one-click profiling (`SUMMARIZE`)
- Schema-aware autocomplete
- Chart builder (bar, line, scatter, histogram, Pareto) with SQL-side aggregation
- Query history and saved queries
- Export to CSV, Parquet and PNG

**Exit criteria:** in a usability check with 3–5 people, someone who doesn't write SQL can profile a file and build a chart in under a minute.

## M4: Big files & persistence ✅

- OPFS persistence: reopen previously imported datasets instantly
- Optional CSV → Parquet conversion on import
- Remote Parquet and CSV by URL
- Memory guardrails: size warnings, graceful out-of-memory recovery, engine restart

**Exit criteria:** previous datasets available immediately after a reload; a remote Parquet schema inspected without a full download.

## M5: Operations analytics pack ✅

- Synthetic manufacturing sample datasets: telemetry, breakdowns, shifts, quality
- Templates: OEE, downtime Pareto, MTTR/MTBF, shift-aware reporting (including night shifts across midnight), two-file reconciliation, data-quality checks for import files
- Column mapping, so templates run against any user's file

**Exit criteria:** every template runs on the sample data and on a user file with mapped columns.

## M6: Performance pass II, cold start & rendering ✅

- Lazy engine loading after the app shell; self-hosted engine with long-term caching
- Service worker caching and offline mode (PWA)
- Canvas-rendered results grid
- Single-threaded vs multithreaded engine evaluation
- Code-split editor and charts
- Performance regression checks in CI

**Exit criteria:** all [performance budgets](Performance-and-Benchmarks#performance-budgets) met; CI fails on budget regression.

## M7: v1.0 ✅

- Accessibility pass: keyboard-only flows, screen-reader labels, axe-clean core flows
- Keyboard shortcuts and a command palette
- Shareable query links (SQL and chart settings only, never data)
- Onboarding tour using the sample datasets
- Complete documentation and v1.0 release notes

**Exit criteria:** the [success metrics](Goals-and-Non-Goals) are met; v1.0 tagged.

## M8: Excel, reports and logistics ✅

*Goal: the first features after v1.0, picked from the ideas below.*

- Excel (`.xlsx`) import with DuckDB's `excel` extension, served from our own origin and loaded on first use ([#167](https://github.com/Karthik-beta/Blinkql/issues/167))
- Export an analysis as a self-contained HTML report: the SQL, the chart and the first 1,000 rows, readable offline ([#168](https://github.com/Karthik-beta/Blinkql/issues/168))
- Logistics template pack: a shipments sample, on-time delivery by carrier, delivery lead time by lane and cost per kg ([#169](https://github.com/Karthik-beta/Blinkql/issues/169))

**Exit criteria:** all three shipped. Released as part of v1.5; there was no separate v1.1 tag.

## Version 1.5

### M9: Explore results ✅

*Goal: find what you need in a large result without rewriting the query.*

- Filter, sort and search in the results grid, run by the engine over the whole result, not only the rows on screen
- Column statistics in the grid: blanks, distinct values, a small histogram and the most common values
- Export results to Excel (`.xlsx`), JSON and NDJSON, alongside CSV and Parquet

**Exit criteria:** a 2-million-row result can be filtered, sorted and searched without blocking the page; every grid action is usable by keyboard and screen reader; released.

### M10: Summarise without SQL ✅

*Goal: someone who doesn't write SQL can summarise and combine files, and see the SQL that did it.*

- A "group and summarise" panel: choose columns to group by, totals to calculate and rows to keep; Blinkql writes the SQL into the editor and runs it
- A "combine files" dialog: join two tables on chosen columns, with a preview of matched and unmatched rows
- Paste a table copied from a spreadsheet as a new table

**Exit criteria:** in a usability check, someone who doesn't write SQL can total a file by two columns and join it to a second file in under two minutes; released.

### M11: Engine 2.0 and editor 🛠️

*Goal: move to a supported engine, and use what it adds.*

- Upgrade to a DuckDB 2.0-based engine once a release is published, re-pin the self-hosted extensions and drop the `mvp` build
- Keep saved work running: rewrite the old `x -> x + 1` lambda syntax in saved queries, history and share links, and check that stored datasets survive the upgrade
- Underline errors at their exact position, and format SQL with one shortcut
- Query parameters: a `$name` in the SQL gets an input box, which also makes templates adjustable
- Open `.duckdb` and SQLite files
- Multiple query tabs

**Shipped in v1.5:** query tabs, `$name` query parameters, SQL formatting (Shift+Alt+F) and opening `.duckdb` database files read-only, with each table listed. Errors are underlined wherever the 1.x engine reports a position, as since v1.0. v1.5.1 added SQLite files (`.sqlite`, `.sqlite3`, or a `.db` file that's SQLite), read with sql.js and copied into the engine table by table.

**Waiting for an upstream release:** no DuckDB 2.0-based DuckDB-wasm build has been published on npm, so the engine upgrade, the lambda rewrite and the stored-dataset check move to a later release, with exact error positions for every mistake, which come from the 2.0 parser. v1.5 still runs on the 1.x engine.

**Exit criteria:** every saved query, template and stored dataset from v1.x works after the upgrade; all performance budgets met. v1.5 was tagged with the editor items above; the upgrade gets its own release when the engine is published.

## Version 1.7

### v1.7: Quality and trust ✅

*Goal: the highest-quality release so far: no lost work, works on phones and tablets, and releases anyone can verify.*

- No lost or confused work: separate query tabs per window ([#220](https://github.com/Karthik-beta/Blinkql/issues/220)), stable database table names after a reload ([#222](https://github.com/Karthik-beta/Blinkql/issues/222)), no stray pasted tables ([#223](https://github.com/Karthik-beta/Blinkql/issues/223)), sorts that apply to the result on screen ([#224](https://github.com/Karthik-beta/Blinkql/issues/224)), and reopening a closed tab ([#221](https://github.com/Karthik-beta/Blinkql/issues/221))
- The workbench on phones and tablets ([#268](https://github.com/Karthik-beta/Blinkql/issues/268)), with a column menu button for touch screens ([#225](https://github.com/Karthik-beta/Blinkql/issues/225))
- Clear everything Blinkql keeps on a device ([#269](https://github.com/Karthik-beta/Blinkql/issues/269)); an SBOM with each release and a documented way to verify it ([#270](https://github.com/Karthik-beta/Blinkql/issues/270))
- CI you can trust: no flaky tests ([#271](https://github.com/Karthik-beta/Blinkql/issues/271)) and coverage with a floor ([#272](https://github.com/Karthik-beta/Blinkql/issues/272))

**Exit criteria:** every item of the quality bar in the [Release Plan](Release-Plan-v1.7#quality-bar) is met; tracked in [#273](https://github.com/Karthik-beta/Blinkql/issues/273). v1.7.0 was released on 2026-12-20, before every item was met, and v1.7.1 on 2026-12-22 with most of the rest; what's left is in [#311](https://github.com/Karthik-beta/Blinkql/issues/311).

## Version 1.8

### v1.8: Contributed templates ✅

*Goal: ship what contributors built, without waiting for workbooks.*

- Three templates: hours worked per operator ([#232](https://github.com/Karthik-beta/Blinkql/issues/232)), defect Pareto ([#231](https://github.com/Karthik-beta/Blinkql/issues/231)), and freight spend by month and carrier ([#233](https://github.com/Karthik-beta/Blinkql/issues/233))
- Shift+F10 shown as a way to open a column's menu ([#236](https://github.com/Karthik-beta/Blinkql/issues/236))
- A shared query is still checked after a reload, and when run from Saved or History ([ADR-012](Architecture-Decision-Records#adr-012-ask-before-running-a-shared-query-that-reads-beyond-the-loaded-tables))

v1.8.0 was released on 2026-12-23. v1.8.1, the same day, fixes the workbench staying on "Starting engine…" on some first visits, mainly in private windows ([#327](https://github.com/Karthik-beta/Blinkql/pull/327)). v1.8.2, released on 2026-12-25, is a security update: a specially written share link could avoid the question asked before a shared query reads beyond the loaded tables ([#331](https://github.com/Karthik-beta/Blinkql/pull/331)). v1.8.3, the same day, retries a failed engine download, so reloading or opening a second tab during a first visit no longer leaves the engine starting for good ([#333](https://github.com/Karthik-beta/Blinkql/pull/333)).

## Version 1.9

### M12: Workbooks ✅

*Goal: keep an analysis and re-run it on next month's file.*

- A `.blinkql` workbook file, in plain readable text, holding several queries, chart settings, parameters and column mappings, never data
- "Re-run on a new file": apply a workbook to a new export and match any renamed columns
- Share a small workbook as a link, with a file download when the link gets too long

**Exit criteria:** a workbook made on one month's export re-runs on the next month's, including renamed columns; v1.9 tagged.

v1.9.0 was released on 2026-12-25 ([#337](https://github.com/Karthik-beta/Blinkql/pull/337)). The format and its limits are in [ADR-015](Architecture-Decision-Records#adr-015-workbooks-are-versioned-json-files-with-the-sql-line-by-line-and-never-hold-rows).

## Version 2.0

### M13: Notebooks and reports 🔜

*Goal: tell the story of an analysis in one place.*

- A notebook view of a workbook: SQL, text and chart cells in order, where later cells can use earlier results by name
- An HTML report with several charts, clearly labelled as containing result data

### M14: Opt-in assistant 🔜

*Goal: help fix and draft SQL without weakening the privacy promise.*

- "Fix this error": suggest a corrected query and run it only when the user accepts
- "Draft SQL from a question", always shown as SQL before it runs
- Off by default. It uses an on-device model where the browser has one, or the user's own API key. A first-use screen lists exactly what leaves the device (SQL, error text, table and column names) and never sends row values unless separately allowed

### M15: Clean and compare 🔜

*Goal: tidy and check data in place.*

- One-click column clean-ups (trim, change case, split, change type with a count of values that failed, remove duplicates, fill blanks), each added as a visible SQL step that re-runs with the workbook
- Compare two results or files: schema differences, row counts and changed values
- Re-test the multithreaded engine ([P-08](P-08-Multithreaded-Engine)) on the 2.0 engine

**Exit criteria for 2.0:** M13–M15 shipped; v2.0 tagged.

## Ideas under discussion

Not committed. Open for discussion and contributions:

- **Maps** for location columns with the DuckDB spatial extension
- **"Open with Blinkql"** from the file manager, and remembering a folder of exports (Chromium only)
- **Grouping near-duplicate values**, such as customer or carrier names spelt differently
- **The results grid as a standalone, embeddable package**
- **General sample data and templates**: online-shop orders, website events and SaaS subscriptions, with revenue by month, a conversion funnel, and MRR and churn. The factory samples and templates stay as one group among them
- **More template packs**: finance, workforce analytics
- **Excel import, next steps**: choosing a sheet, and columns that mix numbers and text

## Not planned

- **Real-time co-editing**: it needs a server to connect browsers, which breaks the no-backend promise
- **Scheduled refresh, alerts and managed dashboards**: they need a server; see [Goals & Non-Goals](Goals-and-Non-Goals)
- **A built-in proxy for remote files**: requests would pass through a server
- **Stored cloud credentials**: use pre-signed links instead
- **Direct database connections** (Postgres, MySQL): the engine can't make them from a browser
- **Python cells**: a large download for a SQL-first tool

Have an idea? Start a thread in [Discussions](https://github.com/Karthik-beta/Blinkql/discussions).
