# P-09: Convert CSV to Parquet in OPFS

**Context:** A CSV table is a view over the file, so DuckDB parses the text again on every query. Since M4, each imported file is also kept in the browser's Origin Private File System ([ADR-011](Architecture-Decision-Records)). Converting a CSV to Parquet once, and keeping the Parquet copy instead, should spare every later query the parsing and shrink what's kept on the device.

**Hypothesis:** Converting a CSV table to Parquet makes repeat queries on it much faster.

**Change:** [#38](https://github.com/Karthik-beta/Blinkql/issues/38), pull request [#138](https://github.com/Karthik-beta/Blinkql/pull/138).

- **Action:** local CSV and TSV tables get **Convert to Parquet** (an icon button, or the C key on a focused table). It's opt-in, per table.
- **How:** `convertTable()` in `src/features/catalog/catalog.ts` runs `COPY (SELECT * FROM read_csv(…)) TO … (FORMAT parquet)` through the existing `exportQuery()`, so DuckDB writes the file in its worker and the main thread only receives the finished bytes. The view is then pointed at the Parquet file, the CSV is unregistered, and the kept copy is replaced, so the table is still Parquet after a reload. If anything fails, the table keeps reading the CSV.
- **Measure:** the time from sending a query until its Arrow result is on the main thread (`blinkql:query`), as in the dataset scenarios.

**Method:**

- **Scenarios:** `repeat-query-csv` and `repeat-query-parquet`, added for this experiment (`bench/scenarios/repeat-query.ts`). Each iteration imports the dataset, waits for its copy to be kept, then runs the same query 5 times: `SELECT machine_id, count(*) AS n, avg(temperature_c) AS temp FROM t WHERE status = 'RUN' GROUP BY machine_id ORDER BY machine_id` (40 rows). `firstQueryMs` is run 1, and `repeatQueryMs` is the median of runs 2 to 5. The CSV scenario then clicks **Convert to Parquet** (`convertMs`, from the click until the row says Parquet) and runs the same 5 queries on the converted table (`convertedFirstQueryMs`, `convertedRepeatQueryMs`). Each iteration forgets the table at the end, so the next one starts empty.
- **Dataset:** `telemetry-m-narrow`, 1,000,000 rows × 8 columns. The CSV is 47,733,416 bytes; the Parquet written by Convert is 5,226,498 bytes (DuckDB's default codec). `repeat-query-parquet` reads the benchmark generator's own Parquet file of the same data (4,856,841 bytes, zstd).
- **Build:** [`4e98b5a`](https://github.com/Karthik-beta/Blinkql/commit/4e98b5a) on the pull request's branch, clean, served by `vite preview` with production headers.
- **Iterations:** 3 warm-up and 10 measured iterations per scenario, in one session: `pnpm bench --scenario repeat-query-csv --scenario repeat-query-parquet --browser chromium`.
- **Environment:** the reference laptop from [P-01](P-01-Baseline#method) (Intel Core i5-8250U, 24 GB, Windows 11 Pro 10.0.26300), Chromium 156, headless. A first run was discarded because an unrelated process held the CPU at 99%; this run was taken after it was stopped, with the machine otherwise idle.

All times are in milliseconds, given as **median / p95**.

## Repeat queries: CSV vs converted Parquet

| Metric | Before: CSV | After: converted Parquet | Change (median / p95) |
|---|---|---|---|
| First query (`firstQueryMs`) | 1,577 / 2,418 | 1,458 / 1,594 | −7.5% / −34.1% |
| Repeat query (`repeatQueryMs`) | 1,581 / 2,326 | 1,383 / 1,767 | −12.5% / −24.0% |
| Kept copy | 47.7 MB | 5.2 MB | 9.1× smaller |
| Conversion (`convertMs`) | | 6,559 / 7,050 | one-off |

The generator's zstd Parquet of the same data (`repeat-query-parquet`) took 2,567 / 3,161 ms for the first query and 2,400 / 2,988 ms for repeats: slower than the CSV.

## Findings

1. **Repeat queries are faster, but not much faster.** The median repeat query drops by 12.5%, about 200 ms. The p95 drops more, by 24%, so converted tables are also more predictable. For this query, most of the time is the scan and aggregation itself rather than parsing the CSV, so skipping the parsing saves less than expected.
2. **The kept copy is 9.1× smaller.** 47.7 MB of CSV becomes 5.2 MB of Parquet. With every imported file kept in OPFS by default, that matters for the storage quota and for how quickly the table is restored after a reload.
3. **Conversion is a one-off cost of about 4 queries.** At 6.6 s for 47.7 MB, it pays for itself in query time after roughly 33 repeat queries at the measured saving.
4. **zstd Parquet is slower than CSV in the browser.** The generator's zstd-compressed Parquet was about 50% slower than the CSV for the same query, which matches earlier `dataset-m-narrow` results. Convert writes DuckDB's default codec, which doesn't have this problem. This affects zstd Parquet files that users import directly, and is worth its own experiment.
5. **The hypothesis held only modestly.** Repeat queries are faster, especially at the tail, but "much faster" overstates it for this kind of query. The clearer gain is storage.

**Trade-offs:**

- **Memory during conversion.** COPY writes the whole Parquet file into the engine's in-memory file system, and `copyFileToBuffer` then copies it to the main thread, so the converted file is briefly held twice (about 11% of the CSV's size at this ratio), on top of DuckDB's working memory while it reads the CSV. Not measured separately.
- **No progress.** DuckDB-wasm reports no byte progress for COPY, so the row only says "Converting to Parquet…".
- **Local files only.** Remote tables and tables that are already Parquet or JSON don't offer the action.

**Limitations:**

- **One query, one dataset, Chromium only.** A filter and GROUP BY over 8 narrow columns. Queries that read few columns of a wide CSV should gain more, because Parquet reads only the columns a query needs; that wasn't measured here.
- **One session on the working laptop.** Ten measured iterations per scenario, with other apps open but idle.

**Evidence:**

- Raw results in [`bench/results`](https://github.com/Karthik-beta/Blinkql/tree/main/bench/results): `2026-10-25T18-13-54Z-4e98b5a.json`, with both scenarios.
- To reproduce: run `pnpm bench:data --size m --shape narrow`, then `pnpm bench --scenario repeat-query-csv --scenario repeat-query-parquet`.

**Conclusion:** Ship **Convert to Parquet** as an opt-in action on CSV tables. It makes repeat queries modestly faster (12.5% at the median, 24% at p95) and the kept copy 9.1× smaller, at a one-off cost of a few seconds. Don't convert automatically on import: the speed gain alone doesn't justify the wait and the memory for every file. Next, look into why zstd Parquet reads slower than CSV in the browser.
