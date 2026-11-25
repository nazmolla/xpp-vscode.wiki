# Database Performance Insights

Database Performance Insights runs four ready-made, read-only queries against the active environment's database:
missing indexes, the most expensive queries of the last 24 hours, the slowest batch jobs of the last 7 days, and
number sequences that serialize work. Each opens in the [SQL Query Panel](SQL-Query-Panel), runs right away, and stays
editable. They complement the static [Analyze Performance](Analyze-Performance) rules with what the database itself
has seen. Visual Studio has no equivalent.

## When to use it

- Users say "it got slow" and you need a starting point on real data.
- Before a release, to see which batch jobs take longest per company.
- When posting is slow and you suspect a continuous number sequence.
- To pick the query to look at with [Explain Plan](Explain-Plan).

## Before you start

- Database access for the active environment. See [Database Access](Database-Access). The queries were verified on a
  unified developer environment with Reader credentials.
- The results reflect the activity on that database. A fresh development environment with little use shows little.

## How to use it

1. Open the picker in one of these ways:
   - **Command Palette:** **F&O Studio: Database Performance Insights**.
   - **Dynamics 365 view:** Data > **Performance Insights…**.
   - **Database menu** (status bar): **Performance Insights…**.
2. The picker is titled `Database performance insights (read-only)`. Choose one of the four insights below.
3. A query tab opens with the insight's SQL and runs it at once with a limit of 500 rows.
4. Read the result, sort or filter it by editing the SQL, export it with **Export CSV**, or select a query text and
   use [Explain Plan](Explain-Plan).

## The insights

### Missing indexes

"Indexes SQL Server would have used, by estimated benefit (add them as table indexes in your model, not in SQL)."

Reads `sys.dm_db_missing_index_details`, `sys.dm_db_missing_index_groups` and
`sys.dm_db_missing_index_group_stats` for the current database. The top 25 rows, by benefit
(`avg_user_impact × (user_seeks + user_scans)`).

| Column | Meaning |
|---|---|
| Benefit | Estimated impact times the number of seeks and scans that would have used the index |
| TableName | The SQL table |
| EqualityColumns | Columns compared with `=` |
| InequalityColumns | Columns compared with `<`, `>`, `<>`, ranges |
| IncludedColumns | Columns the query reads that the index could carry |
| Seeks | How often the index would have been sought |
| ImpactPercent | Estimated cost reduction for those queries |
| LastSeek | When it was last wanted |

What to do: decide whether the index belongs in your model. Add it as a table index (in your table, or a table
extension of a standard table), equality columns first, then the inequality columns. Weigh the write cost on tables
with many inserts.

### Most expensive queries (last 24 hours)

"Query Store: total duration, executions and the slowest run; select a query and use Explain Plan."

Reads the Query Store views (`sys.query_store_runtime_stats`, `…_runtime_stats_interval`, `…_plan`, `…_query`,
`…_query_text`) for intervals that started in the last day. The top 20 queries by total duration.

| Column | Meaning |
|---|---|
| QueryId | Query Store's ID of the query |
| Executions | Runs in the period |
| TotalMs | Average duration × executions, in milliseconds |
| MaxMs | The slowest single run |
| LogicalReads | Average logical reads × executions |
| QueryText | The SQL text (first 2,000 characters) |

What to do: a query with a high **TotalMs** and many **Executions** usually comes from code that queries inside a loop
(see the loop rules in [Performance Rules Reference](Performance-Rules-Reference)). A query with a high **MaxMs** and few
executions is a candidate for [Explain Plan](Explain-Plan). If the query text has parameters (`@P1`…), replace them
with values before explaining it: Explain Plan does not accept `DECLARE`.

### Slowest batch jobs (last 7 days)

"Batch job history: runs, average and longest duration per job and company."

Reads `BATCHJOBHISTORY` for jobs started in the last 7 days that have an end time after their start. The top 25 by
longest run.

| Column | Meaning |
|---|---|
| Job | The batch job's caption |
| Company | The company it ran in |
| Runs | Number of runs |
| AvgSeconds | Average duration in seconds |
| MaxSeconds | Longest duration in seconds |

What to do: for a slow job of your own, record a trace of one run and open it with [Analyze Trace](Analyze-Trace), or
run [Analyze Performance](Analyze-Performance) on its classes. See [Wizard: Batch Job](Wizard-Batch-Job) for the
recommended structure.

### Number sequences that serialize work

"Continuous sequences (a lock per number) and non-continuous ones without preallocation."

Reads `NUMBERSEQUENCETABLE` for sequences that are continuous, or have no preallocation (`FETCHAHEAD = 0`), with a
review text per row:

| Column | Meaning |
|---|---|
| NumberSequence | The number sequence code |
| Continuous | 1 when continuous |
| Preallocation | 1 when preallocation is on |
| PreallocationQty | Numbers fetched ahead |
| Review | "Continuous: numbers are taken one at a time under a lock; keep it only where gaps are not allowed", or "No preallocation: each number is a database round trip; consider preallocating" |

What to do: discuss with the functional consultant. Continuous sequences are needed where gaps are not allowed (often
legal documents); elsewhere a non-continuous sequence with preallocation removes the lock and the round trips. The
change is setup in **Organization administration > Number sequences**, not code.

## Options and settings

There are no settings. To change a query (another period, more rows, one company), edit the SQL in the tab and run it
again; it stays read-only.

For example, the slowest batch jobs of one company over 30 days:

```sql
SELECT TOP 25 CAPTION AS Job, COUNT(*) AS Runs,
  AVG(DATEDIFF(second, STARTDATETIME, ENDDATETIME)) AS AvgSeconds,
  MAX(DATEDIFF(second, STARTDATETIME, ENDDATETIME)) AS MaxSeconds
FROM BATCHJOBHISTORY
WHERE STARTDATETIME > DATEADD(day, -30, GETUTCDATE()) AND ENDDATETIME > STARTDATETIME
  AND COMPANY = 'usmf'
GROUP BY CAPTION
ORDER BY MaxSeconds DESC
```

## How it works

- The queries are defined once in
  [core/src/data/insights.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/data/insights.ts) (part of
  `@fno-studio/core`, so other hosts can use them too).
- The command ([src/database/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/database/index.ts)) shows
  the picker and opens a query panel with the chosen SQL and `autoRun`, which runs it with 500 rows.
- They run like any query in the panel: read-only check, a transaction that is rolled back, 60-second limit. See
  [SQL Query Panel](SQL-Query-Panel) and [Database Access](Database-Access).
- Nothing is cached; each run reads the database's current statistics.

## Limitations

- The DMVs and Query Store hold what SQL Server collected; missing-index statistics are not kept forever, and Query
  Store must be on for the expensive-queries insight to return rows.
- The insights look at the whole database, not your model. Map table names back to your tables yourself.
- Batch job history only covers jobs whose history was kept.
- They are pointers, not fixes. Verify each one with [Explain Plan](Explain-Plan), a trace, or the code.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The picker opens but the tab asks for credentials | No access on a UDE | Choose **Request Credentials**; see [Database Access](Database-Access) |
| "Most expensive queries" returns no rows | No Query Store data for the last day | Use the environment first, or widen the period in the SQL |
| "Slowest batch jobs" returns no rows | No batch job with a start and end in the last 7 days | Widen the period in the SQL |
| A query is cut off after about a minute | The 60-second time limit | Narrow the period or add `TOP` |

## Related

- [Analyze Performance](Analyze-Performance)
- [Performance Rules Reference](Performance-Rules-Reference)
- [Explain Plan](Explain-Plan)
- [Analyze Trace](Analyze-Trace)
- [Telemetry Queries](Telemetry-Queries)
- [SQL Query Panel](SQL-Query-Panel)
- [Scenario: Performance Tuning a Slow Process](Scenario-Performance-Tuning-a-Slow-Process)
