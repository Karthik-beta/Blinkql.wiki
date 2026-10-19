# P-02: Keep results as Arrow and read cells lazily

**Context:** In the M1 workbench, every query result was copied out of Arrow into one JavaScript object per row before the table rendered it ([P-01](P-01-Baseline)). ADR-004 says results should stay in Arrow's columnar vectors. This experiment removes the copy.

**Hypothesis:** Reading cell values straight from the Arrow vectors removes the conversion time and cuts memory.

**Change:** [#20](https://github.com/Karthik-beta/Blinkql/issues/20). `toRowObjects()` is gone. `resultColumns()` sets up one reader per column, choosing the formatter for the column's Arrow type once, and the results table reads and formats each cell from its vector as it renders that cell. The change also fixes how values inside lists, structs and maps are formatted, which doesn't affect these numbers: the benchmark datasets have no nested columns. The `blinkql:results-convert` measure keeps its name so runs stay comparable. Since P-02 it times setting up the column readers.

**Method:**

- **Before:** `main` at `0f1b864`, which has the same results code as the P-01 baseline. **After:** `7726e09`. Both had clean working trees and were served by `vite preview` with the production headers.
- **Same session, back to back.** This run was about 10% slower across the board than the P-01 run two days earlier, including engine-only queries that P-02 doesn't touch. So P-02 is compared with a fresh run of `main` on the same day, not with the P-01 file. In this pair of runs the engine-only queries agree to within ±10%, with no direction.
- **Scenarios:** the 8 S and M dataset scenarios (warm). Start-up scenarios weren't re-run, since P-02 doesn't touch them.
- **Iterations:** 3 warm-up and 10 measured iterations per scenario; median and p95 reported.
- **Environment:** the reference laptop from [P-01](P-01-Baseline#method) (Intel Core i5-8250U, 24 GB, Windows 11 Pro 10.0.26300), on mains power, Chromium 156.0.8078.4 headless, Node 26.12.0.

All times are in milliseconds, given as **median / p95**.

## Preparing the result (`blinkql:results-convert`)

10,000 rows (`SELECT * … LIMIT 10000`). Before: copying them into row objects. After: setting up the column readers.

| Dataset | Before | After | Change (median) |
|---|---|---|---|
| S narrow CSV | 48.2 / 54.0 | 0.1 / 0.2 | −100% |
| S narrow Parquet | 59.6 / 63.7 | 0.1 / 0.2 | −100% |
| S wide CSV | 141.8 / 175.5 | 0.2 / 0.4 | −100% |
| S wide Parquet | 181.7 / 215.6 | 0.6 / 0.7 | −100% |
| M narrow CSV | 43.3 / 54.6 | 0.1 / 0.1 | −100% |
| M narrow Parquet | 43.6 / 52.1 | 0.1 / 0.2 | −100% |
| M wide CSV | 149.1 / 167.6 | 0.9 / 1.1 | −99% |
| M wide Parquet | 153.4 / 179.1 | 0.3 / 0.5 | −100% |

## Render (`blinkql:results-render`)

From the result reaching the main thread until the frame after its rows are committed. This includes preparing, reading and formatting every cell.

| Dataset | Before | After | Change (median) |
|---|---|---|---|
| S narrow CSV | 2,903 / 3,088 | 2,833 / 3,216 | −2% |
| S narrow Parquet | 2,969 / 3,447 | 2,969 / 5,275 | 0% |
| S wide CSV | 13,539 / 15,765 | 13,407 / 13,674 | −1% |
| S wide Parquet | 13,367 / 13,816 | 13,387 / 14,241 | 0% |
| M narrow CSV | 2,730 / 2,883 | 2,701 / 2,814 | −1% |
| M narrow Parquet | 2,697 / 2,877 | 2,645 / 2,773 | −2% |
| M wide CSV | 13,417 / 13,673 | 13,344 / 13,615 | −1% |
| M wide Parquet | 13,537 / 13,826 | 13,504 / 13,780 | 0% |

## Memory (10,000-row result on screen)

From `performance.measureUserAgentSpecificMemory()`, median. The engine worker is unchanged (34.5 MB for CSV, 42.5 MB for Parquet).

| Dataset | Before | After | Change |
|---|---|---|---|
| S narrow CSV | 88.4 MB | 87.2 MB | −1.2 MB (−1%) |
| S narrow Parquet | 95.9 MB | 94.7 MB | −1.2 MB (−1%) |
| S wide CSV | 317.3 MB | 308.6 MB | −8.7 MB (−3%) |
| S wide Parquet | 323.9 MB | 315.4 MB | −8.5 MB (−3%) |
| M narrow CSV | 88.9 MB | 87.3 MB | −1.6 MB (−2%) |
| M narrow Parquet | 95.9 MB | 94.8 MB | −1.1 MB (−1%) |
| M wide CSV | 317.3 MB | 308.4 MB | −8.9 MB (−3%) |
| M wide Parquet | 324.2 MB | 315.7 MB | −8.5 MB (−3%) |

## Findings

1. **The conversion is gone.** Preparing 10,000 rows took 43–182 ms and now takes under 1 ms. On wide results that was a 140–180 ms block of main-thread work, more than three times M2's 50 ms limit for any single task. Reading 10,000 rows no longer costs anything up front.
2. **Render time didn't change.** Medians move by 0–2%, within run-to-run noise. Reading and formatting the cells still happens for every cell, just later, and it was never the expensive part. React rendering and the layout of every cell dominate: 80,000 `<td>` elements for a narrow result and 500,000 for a wide one. P-03 (#21) and P-04 (#22) target that.
3. **Memory falls by the size of the row objects, and no more.** The row objects for a wide 10,000-row result were about 9 MB, and a narrow result's about 1 MB. The other ~220 MB that a wide result adds is the DOM. That only shrinks when fewer rows are in the DOM (P-04).
4. **The p95 render for S narrow Parquet (5,275 ms) comes from a slow stretch.** Three consecutive iterations took 4.5, 5.9 and 3.5 s. The other seven took 2.7–3.2 s, the median is unaffected, and no other scenario shows it. Treat it as noise unless it comes back in later runs.

**Trade-offs:**

- A cell is now read from its Arrow vector each time it renders, instead of once up front. Until P-03 and P-04, the whole table re-renders when a new query starts, so every cell is read again. Cells were already formatted on every render, and the extra reads are lost in the render time above. Once P-04 renders only the visible rows, lazy reads are what make that cheap.
- The Arrow table now has to stay alive as long as its result is shown. It already did, in the query store (ADR-004).

**Limitations:**

- **Chromium only, reference laptop only, no throttled profile**, as in P-01.
- **The headline effect is small next to the render cost**, so it is measured mainly by the convert measure. Render times can't separate it from noise.
- **Worker memory is still a lower bound** (P-01, limitation 1).
- **Not the final code.** The measured commit predates the PR's last review fix, which changes how fields inside struct values are read. The benchmark datasets have no struct columns, so that code isn't on the measured path.

**Evidence:** Raw results: [`bench/results/2026-10-19T10-21-06Z-0f1b864.json`](https://github.com/Karthik-beta/Blinkql/blob/main/bench/results/2026-10-19T10-21-06Z-0f1b864.json) (before) and [`bench/results/2026-10-19T09-49-25Z-7726e09.json`](https://github.com/Karthik-beta/Blinkql/blob/main/bench/results/2026-10-19T09-49-25Z-7726e09.json) (after). To reproduce: `pnpm bench:data`, then for each commit `pnpm bench` with `--scenario dataset-<size>-<shape>-<format>` for the eight S and M datasets.

**Conclusion:** Adopt. P-02 removes the conversion and its main-thread block at no cost to render time, and it is the precondition for P-03 and P-04. Those are where the render time and most of the memory are.
