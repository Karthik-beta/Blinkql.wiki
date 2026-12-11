# Use Cases

Concrete scenarios Blinkql is designed for. Example queries use DuckDB SQL; table names refer to files imported into Blinkql.

---

## 1. Monthly revenue from an online-shop export

**Who:** Shop owner, e-commerce or finance analyst

**Situation:** The shop platform exports every order line: order ID, order date, customer email, status and amount. Two years of a busy shop runs past a million rows, beyond what Excel can open in a single sheet, and the file holds customer details that shouldn't go into a third-party tool.

**Today:** The export gets cut into date ranges, and each month's total is summed by hand.

**With Blinkql:** Drop the export, total it by month and chart the result. The customer data never leaves the laptop.

```sql
SELECT
  date_trunc('month', order_date)                 AS month,
  COUNT(DISTINCT order_id)                        AS orders,
  SUM(amount) FILTER (WHERE status <> 'refunded') AS revenue
FROM orders
GROUP BY month
ORDER BY month;
```

---

## 2. Validating a data-migration file before go-live

**Who:** Implementation, onboarding or support engineer

**Situation:** Before importing a client's 300,000-row asset master into a new system, the file needs checking for duplicate keys, missing mandatory fields and references to locations that don't exist. The file is client data covered by an NDA, so it can't go into third-party tools.

**With Blinkql:** One-click profiling plus a few checks, entirely on the engineer's machine.

```sql
-- Column profile: types, min/max, distinct counts, null percentage
SUMMARIZE asset_master;

-- Duplicate keys that would fail the import
SELECT asset_tag, COUNT(*) AS occurrences
FROM asset_master
GROUP BY asset_tag
HAVING COUNT(*) > 1;

-- Assets pointing at locations that don't exist
SELECT a.*
FROM asset_master a
ANTI JOIN locations l ON a.location_code = l.location_code;
```

---

## 3. Incident triage on a log export

**Who:** Backend or support engineer

**Situation:** A customer sends a large JSON-lines log export from their environment. The contract doesn't allow uploading it to a hosted log platform, and the file is too big for a text editor.

**With Blinkql:** Find the error spike and the slowest endpoints in minutes.

```sql
-- Errors per minute
SELECT
  date_trunc('minute', ts)                AS minute,
  COUNT(*) FILTER (WHERE level = 'error') AS errors,
  COUNT(*)                                AS total
FROM read_json('app-logs.jsonl')
GROUP BY minute
ORDER BY minute;

-- Slowest endpoints by p95 latency
SELECT
  endpoint,
  COUNT(*)                         AS requests,
  quantile_cont(latency_ms, 0.95)  AS p95_ms
FROM read_json('app-logs.jsonl')
GROUP BY endpoint
ORDER BY p95_ms DESC
LIMIT 20;
```

---

## 4. Carrier performance from a transport export

**Who:** Logistics or supply-chain analyst

**Situation:** The monthly carrier review needs on-time delivery and cost per kg by carrier and lane. The transport management system exports shipments with customer names and addresses, so the file can't go into a cloud tool.

**With Blinkql:** Open the export (CSV or Excel), choose the *On-time delivery by carrier* template and map its columns, or write the query directly:

```sql
SELECT
  carrier,
  count(delivered_date) AS delivered,
  round(100 * count(*) FILTER (WHERE delivered_date <= promised_date)
    / count(delivered_date), 1) AS on_time_pct
FROM shipments
GROUP BY carrier
ORDER BY on_time_pct;
```

Save the result and its chart as an HTML report for the review, or export it to Excel, and the shipment data stays on the analyst's laptop.

---

## 5. Inspecting a remote Parquet file without downloading it

**Who:** Data engineer

**Situation:** A multi-gigabyte Parquet file sits in object storage. Before wiring it into a pipeline, the engineer wants its schema, row-group layout and a quick distribution of one column.

**With Blinkql:** Query the URL directly. DuckDB-wasm reads the file footer and only the byte ranges it needs. (The host must allow CORS and HTTP range requests.)

```sql
-- Schema
DESCRIBE SELECT * FROM 'https://data.example.com/exports/events.parquet';

-- Row groups, sizes and compression from the file footer
SELECT * FROM parquet_metadata('https://data.example.com/exports/events.parquet');

-- Reads only the event_type column
SELECT event_type, COUNT(*) AS n
FROM 'https://data.example.com/exports/events.parquet'
GROUP BY event_type
ORDER BY n DESC;
```

---

## 6. Calculating OEE from an MES export

**Who:** Production or process engineer

**Situation:** IIoT counters log one row per machine per minute: planned minutes, run minutes, ideal cycle time, total count and good count. For 40 machines, one month is about **1.7 million rows**, beyond what Excel can open in a single sheet.

**Today:** The file gets split, pivot tables time out, and OEE formulas are copied across sheets by hand.

**With Blinkql:** Drop the file, pick the OEE template (or write the SQL), and get every machine's OEE as a ranked table and chart in seconds. The template puts the best machine first; the query below puts the worst first.

```sql
WITH daily AS (
  SELECT
    machine_id,
    shift_date,
    SUM(run_min) / SUM(planned_min)                        AS availability,
    SUM(ideal_cycle_s * total_count) / 60.0 / SUM(run_min) AS performance,
    SUM(good_count) / SUM(total_count)                     AS quality
  FROM production_log
  GROUP BY machine_id, shift_date
)
SELECT *, availability * performance * quality AS oee
FROM daily
ORDER BY oee ASC;
```

---

## 7. Downtime Pareto and MTTR for maintenance reviews

**Who:** Maintenance manager

**Situation:** A breakdown log from an Andon system or CMMS lists machine, failure reason, start time and end time. The weekly review needs to know which reasons cause most of the downtime and which machines take longest to fix.

**With Blinkql:** A Pareto chart (bars by downtime, cumulative percentage line) and an MTTR table, both from SQL.

```sql
-- Pareto: downtime by reason with cumulative %
WITH by_reason AS (
  SELECT reason, SUM(date_diff('minute', start_ts, end_ts)) AS downtime_min
  FROM breakdowns
  GROUP BY reason
)
SELECT
  reason,
  downtime_min,
  ROUND(100.0 * SUM(downtime_min) OVER (ORDER BY downtime_min DESC)
        / SUM(downtime_min) OVER (), 1) AS cumulative_pct
FROM by_reason
ORDER BY downtime_min DESC;

-- Mean time to repair per machine
SELECT
  machine_id,
  COUNT(*)                                   AS breakdowns,
  AVG(date_diff('minute', start_ts, end_ts)) AS mttr_min
FROM breakdowns
GROUP BY machine_id
ORDER BY mttr_min DESC;
```

---

## 8. Shift reports when the night shift crosses midnight

**Who:** Shift supervisor or plant HR

**Situation:** The night shift runs 22:00 to 06:00. Grouping by calendar date splits each night shift across two days, so output and attendance numbers look wrong. The data also contains employee information that shouldn't be uploaded anywhere.

**With Blinkql:** Assign each event to its *production day* and shift, then report. The data never leaves the supervisor's laptop.

```sql
SELECT
  CAST(event_ts - INTERVAL 6 HOUR AS DATE) AS production_day,  -- production day starts at 06:00
  CASE
    WHEN hour(event_ts) >= 6  AND hour(event_ts) < 14 THEN 'A'
    WHEN hour(event_ts) >= 14 AND hour(event_ts) < 22 THEN 'B'
    ELSE 'C'
  END AS shift,
  SUM(good_count) AS output
FROM production_log
GROUP BY ALL
ORDER BY production_day, shift;
```

---

## 9. Reconciling ERP and MES exports

**Who:** Stores or inventory controller, plant accountant

**Situation:** The ERP says how much material stores issued; the MES says how much production consumed. The two exports come from different systems, and a mismatch means loss, scrap that wasn't recorded, or a data-entry error.

**Today:** VLOOKUPs across two large sheets, which are slow and fragile.

**With Blinkql:** A full outer join that surfaces every part where the two systems disagree, largest variance first. Without SQL, **Combine** joins the two tables on `part_code` and previews how many rows match before it runs.

```sql
WITH issued AS (
  SELECT part_code, SUM(qty) AS qty_issued
  FROM erp_material_issues
  GROUP BY part_code
),
consumed AS (
  SELECT part_code, SUM(qty) AS qty_consumed
  FROM mes_material_consumption
  GROUP BY part_code
),
recon AS (
  SELECT
    COALESCE(i.part_code, c.part_code) AS part_code,
    COALESCE(i.qty_issued, 0)          AS qty_issued,
    COALESCE(c.qty_consumed, 0)        AS qty_consumed
  FROM issued i
  FULL OUTER JOIN consumed c ON i.part_code = c.part_code
)
SELECT *, qty_issued - qty_consumed AS variance
FROM recon
WHERE qty_issued <> qty_consumed
ORDER BY abs(qty_issued - qty_consumed) DESC;
```

---

## 10. Teaching SQL with real data

**Who:** Trainers, colleges, bootcamps, team leads onboarding analysts

**Situation:** Lab machines are locked down, installing a database takes days of coordination, and toy datasets don't prepare learners for real work.

**With Blinkql:** Share one link. Built-in sample datasets load instantly, and exercises can be shared as query links that learners open and run.

---

## Pattern: share the analysis, not the data

A regional manager writes a refund-rate query (refunds by store, product and reason) and sends the Blinkql link to five stores. Each store opens the link, maps it to its own export and runs it locally. Everyone uses the same logic, and no store's data is ever sent anywhere. A quality head can do the same with a reject-rate query across five plants.

---

**Have a use case we haven't covered?** Share it in [Discussions](https://github.com/Karthik-beta/Blinkql/discussions). The best ones become built-in templates.
