# FAQ

### Is my data uploaded anywhere?
No. Blinkql has no backend. Files are read by your browser and processed inside it. See [Privacy & Security](Privacy-and-Security) for the details, including how to verify it yourself.

### How large a file can I open?
It depends on your machine, the file format and the query. The engine's memory is capped at 4 GB by WebAssembly, and browsers may allow less. Parquet goes much further than CSV because the engine reads only the columns it needs. Concrete guidance will come from the [benchmarks](Performance-and-Benchmarks); see [Browser Support & Limitations](Browser-Support-and-Limitations) for tips.

### Which file formats are supported?
CSV (and other delimited text), Excel (`.xlsx`, first sheet), Parquet, JSON / JSON Lines and DuckDB database files (`.duckdb`, opened read-only, each table listed) and SQLite databases (`.sqlite`, `.sqlite3`, each table copied in). CSV, Parquet and JSON can also be read from remote URLs, and cells copied from a spreadsheet can be pasted in as a new table. The older `.xls` format isn't supported: save it as `.xlsx` first.

### Do I need to know SQL?
SQL unlocks everything, but it isn't required for common tasks. You can sort, filter and search results from the grid, group and summarise a table, and combine two tables by picking columns; Blinkql writes the SQL into the editor so you can see and keep it. One-click profiling, a chart builder and ready-made templates (two-file reconciliation, data-quality checks, on-time delivery, OEE and more) cover the rest.

### Can I export results to Excel?
Yes. Results export as Excel (`.xlsx`), CSV, Parquet, JSON or NDJSON. An Excel sheet holds at most 1,048,576 rows; for a larger result Blinkql offers CSV or Parquet instead.

### Why DuckDB?
DuckDB is a fast, in-process analytical database with a rich SQL dialect and native readers for CSV, Parquet and JSON. Its WebAssembly build, DuckDB-wasm, brings that engine to the browser.

### How is Blinkql different from DuckDB's own web shell or other online SQL playgrounds?
Those prove the engine works in a browser and focus on the query console. Blinkql is a full workbench built around it: a results grid engineered for millions of rows, charts, schema browsing and profiling, local persistence, ready-made templates, and openly published performance work.

### Is Blinkql affiliated with DuckDB?
No. Blinkql is an independent open-source project built on DuckDB-wasm. It is not affiliated with or endorsed by DuckDB Labs or the DuckDB Foundation.

### Can I connect to my PostgreSQL / MySQL / SQL Server database?
Not directly. Browsers can't open raw database connections. Export the data you need to CSV or Parquet and open it in Blinkql.

### Does it work offline?
Yes. Once you have opened the workbench, it works offline: it opens, imports local files and runs queries with no network.

### Can I use Blinkql in two windows at once?
Yes. Each browser tab keeps its own query tabs and gets them back after a reload. A new browser tab starts with a copy of the most recently saved set.

### How do I clear everything Blinkql keeps on my device?
Select **Clear all data on this device** below the table list or in **Commands**, then confirm. It deletes imported files, history, saved queries, query tabs and preferences. Files you exported aren't touched.

### How do I check that a release is genuine?
Each release has a signed build provenance attestation and an SBOM. [SECURITY.md](https://github.com/Karthik-beta/Blinkql/blob/main/SECURITY.md) shows how to verify both with `gh attestation verify`.

### Can I self-host Blinkql?
Yes. `pnpm build` produces static files that can be served from any host that can set the cross-origin isolation headers described in [Tech Stack](Tech-Stack).

### Where does the name come from?
**Blink** + **QL** (query language): queries in the blink of an eye.

### How can I help?
See [Contributing](Contributing). Bug reports, benchmark runs on your hardware, sample datasets and templates from your industry are all valuable, and none require writing code.
