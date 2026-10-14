# Market Gap & Positioning

## The landscape

| Category | Examples | Great at | Falls short when… |
|---|---|---|---|
| Spreadsheets | Excel, Google Sheets | Familiar and flexible; ideal for small data and data entry | Data exceeds row or cell limits, needs joins across files, or recalculation slows to a crawl |
| Cloud BI & dashboards | Power BI, Tableau, Looker Studio, Metabase | Governed, shared dashboards over managed data sources | You need a quick, one-off answer from a file, or the data can't be uploaded |
| Notebooks | Jupyter with pandas or Polars | Unlimited flexibility for programmers | The person with the question doesn't code, or can't install a Python environment |
| Desktop SQL clients & CLIs | DBeaver, DataGrip, DuckDB CLI | Power users with installed tools | Software installation is restricted, or the user isn't comfortable with a terminal |
| Cloud data workspaces | Hex, Observable, MotherDuck | Collaborative analysis on cloud data | An account and a cloud workspace are required, which is not ideal for sensitive local files |
| Browser SQL playgrounds | Various DuckDB-wasm and SQLite demos | Proving an engine runs in the browser | They focus on the query console; large-result exploration, charts, persistence and domain workflows are minimal |

## The gap

Few tools manage to be **all of these at once**:

1. **Zero-install:** runs from a URL, including on managed machines
2. **Zero-upload:** data stays on the device, by design
3. **Fast on millions of rows:** end to end, including rendering, not just query execution
4. **Approachable:** guided analyses for common operational questions, not just a blank SQL box
5. **Transparent:** open source, with published, reproducible performance numbers

Blinkql aims to sit in that intersection.

## Positioning statement

> For **operations teams, analysts and engineers** who need answers from large data exports but can't (or shouldn't) upload them anywhere, **Blinkql** is a **browser-based SQL workbench** that delivers desktop-class analytical speed with zero install and zero upload. **Unlike spreadsheets**, it handles millions of rows. **Unlike cloud BI**, your data never leaves your machine. **Unlike notebooks**, there's nothing to set up.

## Differentiators

- **Performance is a published feature.** Benchmarks, methodology and before/after results live in the repository, and anyone can verify them on their own machine.
- **Privacy by architecture.** There is no backend that could receive your data.
- **An operations analytics pack.** OEE, downtime Pareto, MTTR/MTBF, shift-aware reporting (including night shifts that cross midnight) and two-file reconciliation, designed by someone who has built MES and ERP software for factories.
- **Share the analysis, not the data.** Shareable links carry the SQL and chart settings; the recipient runs them against their own copy of the file.
- **Works where software can't be installed.** A browser is all it needs.

## Who Blinkql is *not* for (yet)

- Teams that need **governed, multi-user dashboards** refreshed on a schedule. A BI platform is the right tool.
- **Live connections** to production databases. Browsers can't open direct database connections; export to CSV or Parquet first.
- Datasets far beyond **what a browser tab can hold in memory**. See [Browser Support & Limitations](Browser-Support-and-Limitations).
