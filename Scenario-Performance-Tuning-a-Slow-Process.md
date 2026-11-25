# Scenario: Performance Tuning a Slow Process

This walkthrough is for developers asked to make a slow business process faster. It goes from a user's complaint to
a measured fix: capture a trace, find the hot spot, review the code statically, look at the database, change the code,
and measure again.

## The situation

Posting a sales invoice for an order with 300 lines takes four minutes in your UDE. Last month it took under one
minute. Since then the team added a Chain of Command class `SalesInvoiceJournalPost_ContosoExtensions_Extension` in
the `ContosoExtensions` model that writes a row to a custom table `ContosoInvoiceLog` for every invoice line, and
reads `ContosoInvoiceLog` again to check for duplicates.

You suspect the extension, but you want evidence before you change anything, and a number to compare after the fix.

## What you need

| Need | Why |
| --- | --- |
| A connected environment ([Connect-to-Environment](Connect-to-Environment)) | Metadata for the static analysis and the trace's code links. |
| A web client trace (`.etl`) of the slow posting | The trace analyzer reads it; no Trace Parser and no import database. |
| Database access (optional) | Database Performance Insights and Explain Plan. See [Database-Access](Database-Access). |
| The `ContosoExtensions` project | To change, build and deploy the fix. |
| A UDE or sandbox with realistic data | Never tune on production; never change data there. |

The trace analyzer needs the event manifests (`*.man`). It looks in PackagesLocalDirectory\bin\Monitoring (UDE),
`AosService\WebRoot\Monitoring` and the registered trace providers. If it reports "No event manifests (*.man) found",
set `xpp.trace.manifestFolder` to the folder that holds `DynamicsAXXppExecutionTraces.man`. See
[Analyze-Trace](Analyze-Trace).

## Step by step

### Phase 1: Reproduce and capture a trace

1. In the web client of the UDE, start a trace (Settings > Trace in the client), post the invoice for the 300-line
   order, then stop the trace and download the `.etl` file.
2. Write down the baseline: the order, the number of lines, the duration, the company, and the time (UTC) you posted.
3. Keep the trace short. A trace covers every AOS and session that ran while it recorded, including other users,
   batch and integrations.

### Phase 2: Find the hot spot in the trace

1. Run **Analyze Trace…** (Dynamics 365 view > Analyze, or right-click the `.etl` file in the VS Code Explorer) and
   pick the file.
2. The panel lists the requests on a timeline per AOS and thread, with UTC times, and every AOS and session with its
   user. Click your session to filter on it, so other users and batch work drop out.
3. Open the slowest request. Look at:
   - **hot methods**: methods by exclusive time;
   - **call tree**: the path from the request to the hot method; calls the report leaves out load when you expand a
     call or click **Show N more calls**;
   - **SQL per method**: the statements each method ran, with their count and time;
   - **pauses**: gaps where nothing ran.
4. In the example, the call tree under `SalesInvoiceJournalPost` shows
   `SalesInvoiceJournalPost_ContosoExtensions_Extension` with 300 calls, and the SQL view shows one SELECT and one
   INSERT on `CONTOSOINVOICELOG` per line: 600 round trips.
5. Click the method to open its code. A kernel class has no X++ code to open; the panel says so.

![Analyze Trace panel](images/trace.png)

See [Analyze-Trace](Analyze-Trace).

### Phase 3: Static review of the code

1. Right-click `SalesInvoiceJournalPost_ContosoExtensions_Extension` in the project view and choose
   **Analyze Performance** (also in the code view's context menu, and in the Dynamics 365 view > Analyze).
2. The message says how many findings, how many warnings and in how many methods. Click **Show Problems**. Each
   finding is in Problems on the line, with source **X++ performance**, the rule and the fix.
3. Typical findings for this pattern:

   | Finding | Fix |
   | --- | --- |
   | Query inside a loop | Read once before the loop, or join. |
   | Row-by-row insert inside a loop | Collect rows in a `RecordInsertList`, or use `insert_recordset`. |
   | `select firstonly` inside `while select` | Use a join or `exists join`. |
   | `forupdate` without a write | Drop `forupdate`. |
   | Unbalanced `ttsbegin`/`ttscommit` | Balance them in the same method. |

4. Run it on the table `ContosoInvoiceLog` too: it reports missing indexes and cache settings, and set-based statements
   that would silently run row by row because the table overrides `insert`, has delete actions or is date-effective.
5. Run it on standard objects you call, if the trace points there. Findings on standard code are context, not your fix.

![Performance findings in Problems](images/analyze-performance.png)

See [Analyze-Performance](Analyze-Performance) and [Performance-Rules-Reference](Performance-Rules-Reference).

### Phase 4: Look at the database

1. Run **Database Performance Insights** (Dynamics 365 view > Data > **Performance Insights…**). Pick one of the four
   read-only queries:

   | Insight | What it shows |
   | --- | --- |
   | Missing indexes | Indexes SQL Server would have used, by estimated benefit. Add them as table indexes in your model, not in SQL. |
   | Most expensive queries (last 24 hours) | From Query Store: total duration, executions, slowest run and the query text. |
   | Slowest batch jobs (last 7 days) | Runs, average and longest duration per job and company. |
   | Number sequences that serialize work | Continuous sequences and non-continuous ones without preallocation. |

2. In the example, **Missing indexes** suggests an index on `CONTOSOINVOICELOG` by invoice ID and line number, and
   **Most expensive queries** lists the SELECT on `CONTOSOINVOICELOG` with thousands of executions.
3. Select the query in the SQL panel and use **Explain Plan** to see the plan: a scan instead of a seek confirms the
   missing index. See [Explain-Plan](Explain-Plan) and [Database-Performance-Insights](Database-Performance-Insights).
4. If the process is a form rather than posting, **Telemetry Queries (Application Insights KQL)** on the form gives
   KQL for the slowest forms and X++ exceptions, filtered to that form. See [Telemetry-Queries](Telemetry-Queries).

### Phase 5: Fix

1. Decide the fix from the evidence. Here:
   - add an index on `ContosoInvoiceLog` (`InvoiceId`, `LineNum`) in the table designer, as an alternate key if the
     pair is unique;
   - read the existing log rows for the invoice once, before the line loop, instead of once per line;
   - collect the new rows in a `RecordInsertList` and insert them once per invoice.
2. Open the code view and make the change. Use **Find Similar Standard Implementations** with "RecordInsertList" or
   the snippets for transactions with retry if you want a standard precedent. See
   [Find-Similar-Implementations](Find-Similar-Implementations) and [Snippets](Snippets).

   ```xpp
   RecordInsertList logRows = new RecordInsertList(tableNum(ContosoInvoiceLog));
   // ... inside the loop, instead of logRow.insert():
   logRows.add(logRow);
   // ... after the loop:
   logRows.insertDatabase();
   ```

3. Check that the wrapper still calls `next` and keeps the same transaction scope. A Chain of Command wrapper that
   skips `next` changes standard behaviour.
4. Run **Analyze Performance** again: the loop findings are gone.
5. Run **Build Project**. On a UDE, run **Deploy Models to Environment** with database sync **Module**, because the
   table got a new index. See [Deploy-to-Environment](Deploy-to-Environment) and
   [Synchronize-Database](Synchronize-Database). On a cloud-hosted or VHD environment, use
   **Synchronize Table(s) with the Database** on the table instead; the build restarts the local AOS for you
   (`xpp.build.restartLocalAos`).

### Phase 6: Measure again

1. Post the same kind of invoice (same number of lines, same company) and capture a new trace.
2. Run **Analyze Trace…** on it and compare: the request duration, the calls of your wrapper, the SQL count on
   `CONTOSOINVOICELOG`.
3. Run **Most expensive queries** again later to see the query drop out of the top list.
4. Write the before/after numbers in the work item or pull request.

### Phase 7: Keep it from coming back

1. Run **Review My Changes**: it includes performance findings for every changed element. See
   [Review-My-Changes](Review-My-Changes).
2. The **Pre-Deploy Checklist** counts performance warnings for the project's classes, tables, forms and data
   entities. See [Pre-Deploy-Checklist](Pre-Deploy-Checklist).
3. Add the rule to `.xpp/agent-rules.md` (for example "No database calls inside per-line loops in posting
   extensions") so Copilot follows it. See [Team-Rules](Team-Rules).

## Doing it with Copilot

**F&O Performance** (read-only) finds why it is slow and ranks the fixes:

> Sales invoice posting for a 300-line order takes 4 minutes on our UDE. Here is the trace:
> C:\Traces\invoice-300-lines.etl. Find the slowest request, the hot methods and the repeated SQL, run the static
> analysis on the ContosoExtensions classes involved and on ContosoInvoiceLog, and check the indexes. Rank the fixes
> by expected gain.

What it does: `xpp_analyze_trace` on the file (slowest requests, hot methods, SQL by total time), then again with
`session`, `user` or `method` to narrow it; `xpp_analyze_performance` on the classes and the table; `xpp_read_object`
for the indexes; `xppQueryData` for row counts on the UDE after you confirm the query. The answer lists each finding
with where, why (evidence), the fix and how to measure it.

Use the handoff **Implement the fixes** to switch to **F&O Developer**:

> Implement fixes 1 and 2: add the InvoiceId+LineNum index to ContosoInvoiceLog, read the existing log rows once per
> invoice and insert the new rows with a RecordInsertList. Keep the next call and the transaction as they are. Build,
> run the best practice checks and the performance analysis again.

Before that, run **Start Copilot Checkpoint** and **Set Copilot Scope…** to the extension class and the table. Follow
the calls in **Copilot Activity**. See [Copilot-Checkpoints-and-Scope](Copilot-Checkpoints-and-Scope).

**F&O Code Reviewer** checks the result before merge:

> Review the changes on this branch against main, focused on the posting extension: next calls, transactions,
> set-based fallbacks and anything that runs per line.

Checkpoints:
- Every finding cites the trace or the analysis (method, SQL, count), not a guess.
- The wrapper still calls `next`.
- `xpp_analyze_performance` returns no warnings for the changed class.
- The second trace shows the drop.

Agents don't capture traces or post invoices; you do that in the web client.

## Checklist

- [ ] Baseline recorded: process, volume, duration, company, UTC time.
- [ ] Trace captured and analyzed; your session filtered.
- [ ] Hot method and repeated SQL identified.
- [ ] Analyze Performance run on the classes and tables involved.
- [ ] Database insights and Explain Plan checked.
- [ ] Fix built; Chain of Command still calls `next`.
- [ ] Deployed with Module sync (new index) or tables synchronized locally.
- [ ] Second trace taken; before/after numbers recorded.
- [ ] Review My Changes shows no performance warnings.

## Related

- [Analyze-Trace](Analyze-Trace)
- [Analyze-Performance](Analyze-Performance)
- [Performance-Rules-Reference](Performance-Rules-Reference)
- [Database-Performance-Insights](Database-Performance-Insights)
- [Explain-Plan](Explain-Plan)
- [Telemetry-Queries](Telemetry-Queries)
- [Implementations-and-Chain-of-Command](Implementations-and-Chain-of-Command)
- [Agents-for-Developers](Agents-for-Developers)
- [Scenario-Batch-Job-End-to-End](Scenario-Batch-Job-End-to-End)
