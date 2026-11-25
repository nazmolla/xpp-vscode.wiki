# Performance and Trace Analysis

## Analyze Performance (static)

Right-click a class, table, form or data entity → **Analyze Performance**. Findings go to Problems with the fix. No environment needed. It finds:

- queries and row-by-row writes inside loops;
- lookups inside `while select` (use a join or exists join), and `while select` of every field;
- `select forupdate` without a write, and unbalanced `ttsbegin`/`ttscommit`;
- unlimited `crossCompany`;
- `insert_recordset` / `update_recordset` / `delete_from` that silently run row by row (the table overrides insert/update/delete, has delete actions or is date-effective);
- missing indexes and cache settings;
- data entity readiness problems.

![Analyze Performance](images/analyze-performance.png)

## Database Performance Insights

With database access (see [[Data and SQL]]): missing indexes, the most expensive queries, batch job history, and number sequences that slow posting.

## Analyze Trace

**Analyze Trace…** reads a web client trace (`.etl`, from *Settings → Trace* in the web client or the trace tools) with F&O Studio's own parser. No Trace Parser and no import database. It shows:

- requests on a timeline, per AOS and thread, with UTC times to match integration logs;
- every AOS and session in the trace with its user (other users, dual-write, OData integrations, batch), one click to filter;
- errors and exceptions with the full X++ call stack, including `Global::error`, `checkFailed`, `warning`, and frames unwound by an exception with the method that caught it;
- call trees, hot methods and SQL per method; calls left out of the report load when you expand them;
- pauses;
- each method one click from its code.

![Analyze Trace](images/trace.png)

Agents use the same analysis through `xpp_analyze_trace` with the filters `aos`, `session`, `user`, `method` (requests that reach it, with the path) and `from`/`to` (UTC).

## Telemetry queries

**Telemetry Queries (Application Insights KQL)** gives ready-made KQL for the most used and slowest forms, X++ exceptions and custom events. On a form, the queries are filtered to that form.

![Telemetry queries](images/telemetry-queries.png)
