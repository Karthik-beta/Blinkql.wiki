# ⚡ Blinkql

**Queries in the blink of an eye.**

Blinkql is a fast, private, zero-install SQL analytics workbench that runs entirely in your browser. Drop in a CSV, Parquet or JSON file, or point it at a remote Parquet URL, write SQL, and explore millions of rows in an interface that stays responsive. No account. No server. No upload.

Powered by [DuckDB-wasm](https://github.com/duckdb/duckdb-wasm) and [Apache Arrow](https://arrow.apache.org/).

| | |
|---|---|
| 🌐 **Live app** | [blinkql.karthik.nz](https://blinkql.karthik.nz) |
| 📦 **Source** | [github.com/Karthik-beta/Blinkql](https://github.com/Karthik-beta/Blinkql) |
| 📄 **License** | MIT |
| 🎉 **Status** | [Version 1.9](https://github.com/Karthik-beta/Blinkql/releases/latest), with workbooks: keep an analysis in a file and re-run it on next month's data. Next are notebooks and reports: see the [Roadmap](Roadmap-and-Milestones) |

---

## Why Blinkql?

A huge amount of everyday data lives in exports: online-shop orders, website analytics, finance and payroll exports, CRM and ERP reports, shipment records, application logs. Getting answers from those files usually means stretching a spreadsheet past its limits, waiting on someone else's BI setup, or uploading sensitive data to a third-party service.

Blinkql takes a different route:

- **⚡ Fast.** A columnar analytical engine compiled to WebAssembly, results moved as Apache Arrow, and rendering that only draws what's on screen. Every optimization is benchmarked and published.
- **🔒 Private by architecture.** There is no backend. Your files are read by your browser and never leave your device.
- **🪶 Zero setup.** It's a URL. It works on managed machines where installing software needs approval.
- **🧰 More than a SQL console.** Group, combine, profile and chart without writing SQL, plus ready-made analyses such as two-file reconciliation, data-quality checks, delivery performance and factory OEE.

Read more in [Vision & Motivation](Vision-and-Motivation) and [Market Gap & Positioning](Market-Gap-and-Positioning).

## Feature set

| Feature | Status |
|---|---|
| Drag-and-drop CSV, Excel (.xlsx), Parquet and JSON import | ✅ Shipped |
| SQL editor with schema-aware autocomplete | ✅ Shipped |
| Schema browser and one-click data profiling | ✅ Shipped |
| Virtualized results grid for millions of rows | ✅ Shipped |
| Sort, filter and search the whole result from the grid | ✅ Shipped |
| Column statistics: blanks, distinct values, top values and a histogram | ✅ Shipped |
| Group and summarise a table without writing SQL | ✅ Shipped |
| Combine two tables, with a preview of matched and unmatched rows | ✅ Shipped |
| Paste a table copied from a spreadsheet | ✅ Shipped |
| Open DuckDB database files (read-only), each table listed | ✅ Shipped |
| Open SQLite databases, each table copied in | ✅ Shipped |
| Query tabs, `$name` parameters and SQL formatting | ✅ Shipped |
| Query remote Parquet over HTTP (range requests) | ✅ Shipped |
| Charts: bar, line, scatter, histogram, Pareto | ✅ Shipped |
| Query cancellation and query history | ✅ Shipped |
| Local persistence (OPFS): reopen datasets without re-importing | ✅ Shipped |
| Operations analytics pack: OEE, downtime, shifts, reconciliation | ✅ Shipped |
| Logistics pack: on-time delivery, lead time, cost per kg | ✅ Shipped |
| Export results as CSV, Parquet, Excel (.xlsx), JSON, NDJSON or PNG | ✅ Shipped |
| Export an analysis as a self-contained HTML report | ✅ Shipped |
| Shareable query links (the query is shared, the data never is) | ✅ Shipped |
| Offline support (PWA) | ✅ Shipped |
| Layout for phones and tablets | ✅ Shipped |
| Command palette and keyboard shortcuts | ✅ Shipped |
| Onboarding tour using the sample datasets | ✅ Shipped |
| Accessibility: axe-checked core flows, keyboard-only use | ✅ Shipped |

Legend: ✅ Shipped · 🛠️ In progress · 🔜 Planned

## Wiki map

**Understand the project**
- [Vision & Motivation](Vision-and-Motivation): the problem, why now, and why this project exists
- [Market Gap & Positioning](Market-Gap-and-Positioning): where Blinkql fits among existing tools
- [Use Cases](Use-Cases): concrete scenarios with example queries
- [Goals & Non-Goals](Goals-and-Non-Goals): what success looks like, and what's deliberately out of scope

**Under the hood**
- [Tech Stack](Tech-Stack)
- [Architecture](Architecture)
- [Performance & Benchmarks](Performance-and-Benchmarks)
- [Architecture Decision Records](Architecture-Decision-Records)
- [Privacy & Security](Privacy-and-Security)
- [Browser Support & Limitations](Browser-Support-and-Limitations)

**Design**
- [Design Language](Design-Language): how Blinkql looks, moves, behaves and speaks, and why
- [Design Tokens](Design-Tokens): the shadcn/ui, Tailwind and CSS implementation

**Plan & participate**
- [Roadmap & Milestones](Roadmap-and-Milestones)
- [Contributing](Contributing)
- [FAQ](FAQ)

## Get involved

Blinkql is built in the open, and contributions of every size are welcome: code, bug reports, benchmark runs on your hardware, sample datasets, analysis templates from your industry, documentation, design and accessibility reviews. Start with the [Contributing guide](Contributing) or open an [issue](https://github.com/Karthik-beta/Blinkql/issues).

If Blinkql is useful to you, a ⭐ on the repository helps others find it.

---

<sub>Blinkql is an independent open-source project. It is not affiliated with or endorsed by DuckDB Labs or the DuckDB Foundation. "DuckDB" is a trademark of the DuckDB Foundation.</sub>
