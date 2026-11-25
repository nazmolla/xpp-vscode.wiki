# Scenario: Batch Job End to End

This walkthrough is for developers who need a new batch job: from a standard precedent, through the SysOperation
classes, security and tests, to a job scheduled in the web client and monitored afterwards.

## The situation

Credit control wants a nightly job that reviews customers: for each customer with an overdue balance above a limit,
it writes a row to a custom table `ContosoCreditReview` so a collector can follow up the next morning. Users must be
able to run it on demand with a date, or schedule it as a recurring batch job.

You build it in the `ContosoExtensions` model with the standard SysOperation pattern:

| Element | Purpose |
| --- | --- |
| `ContosoCreditReviewContract` | Parameters (the date, plus the limit you add). `[DataContractAttribute]`. |
| `ContosoCreditReviewService` | The work, in `process(ContosoCreditReviewContract _contract)`. Extends `SysOperationServiceBase`. |
| `ContosoCreditReviewController` | Dialog and batch scheduling. Extends `SysOperationServiceController`. |
| `ContosoCreditReview` | Action menu item that starts the controller. |
| `ContosoCreditReviewGenerate` | Privilege that grants the menu item (Invoke). |

The `ContosoCreditReview` table already exists in the model (create it with **New Element…** > Table if not).

![New batch job wizard](images/batch-job-wizard.png)

## What you need

| Need | Why |
| --- | --- |
| A connected environment ([Connect-to-Environment](Connect-to-Environment)) | Metadata and build. |
| The `ContosoExtensions` project open | The wizard creates the elements in the project's model. |
| A label file with an en-US language in the model | The wizard puts the caption in a label; without one it uses plain text, which best practice reports. |
| A UDE (or cloud-hosted/VHD) with customer data | To run and schedule the job. |
| Database access (optional) | To check the result rows and the batch history. |

## Step by step

### Phase 1: Find a precedent

1. Run **Find Similar Standard Implementations** (Dynamics 365 view > Find) and describe the task, for example
   "batch job with contract". It returns ranked standard elements with the reason they match. See
   [Find-Similar-Implementations](Find-Similar-Implementations).
2. Open one or two of them and read how they split the work, use transactions and report progress.
3. Decide the unit of work. Here: one customer per transaction, so a restart can continue and one bad customer does
   not roll back the rest.

### Phase 2: Generate the classes

1. Run **New Batch Job (SysOperation)…** (Dynamics 365 view > Create > **New Batch Job…**, or **New Element…** >
   Wizards > **Batch job (SysOperation)**).
2. Answer the two prompts:
   - name: `ContosoCreditReview` (the classes get `Contract`, `Service` and `Controller` appended);
   - caption: `Customer credit review` (what users see on the menu and in the batch job list).
3. The wizard creates the five elements in one step (all or nothing) and they compile without warnings:
   - the contract with a `parmTransDate` data member;
   - the service with an empty `process` method;
   - the controller with `main` (it starts `process` of the service) and `defaultCaption`;
   - the action menu item `ContosoCreditReview` pointing at the controller;
   - the privilege `ContosoCreditReviewGenerate` granting the menu item with Invoke.
4. The message says "Add the privilege ContosoCreditReviewGenerate to a duty, then write the job in
   ContosoCreditReviewService.process." Click **Open Service**.

See [Wizard-Batch-Job](Wizard-Batch-Job).

### Phase 3: Write the job

1. Add the limit to the contract. In the code view of `ContosoCreditReviewContract`, type the parm method snippet (see
   [Snippets](Snippets)) or copy the pattern of `parmTransDate`:

   ```xpp
   [DataMemberAttribute]
   public AmountMST parmMinOverdue(AmountMST _minOverdue = minOverdue)
   {
       minOverdue = _minOverdue;
       return minOverdue;
   }
   ```

   and add `AmountMST minOverdue;` to the class declaration.
2. Write `process` in the service. Keep reads set-based and write one transaction per unit of work:

   ```xpp
   public void process(ContosoCreditReviewContract _contract)
   {
       CustTable custTable;

       while select AccountNum from custTable
       {
           AmountMST overdue = ContosoCreditReviewService::overdueAmount(custTable.AccountNum, _contract.parmTransDate());

           if (overdue >= _contract.parmMinOverdue())
           {
               ttsbegin;
               ContosoCreditReview::create(custTable.AccountNum, overdue, _contract.parmTransDate());
               ttscommit;
           }
       }
   }
   ```

3. Use labels for any message (the **extract to label** quick fix, `Ctrl+.`), and hover to check signatures. See
   [Quick-Fixes](Quick-Fixes) and [Hover](Hover).
4. Run **Analyze Performance** on the service. It flags queries and row-by-row writes inside loops, `while select` of
   every field, `select firstonly` inside `while select`, and unbalanced `ttsbegin`/`ttscommit`. Above, the
   `while select` reads only `AccountNum`. If `overdueAmount` runs a query per customer, consider one set-based query
   instead. See [Analyze-Performance](Analyze-Performance).
5. Run **Build Project** (`Ctrl+Shift+B`). Fix everything in Problems.

### Phase 4: Security and menu

1. Put the privilege in a duty. Run **New Element…** > **Security duty extension**, pick the duty credit control
   uses, and add `ContosoCreditReviewGenerate` to it in the designer. Or create your own duty with **New Element…** >
   **Security duty**.
2. Check placement and cost: **Analyze License** on `ContosoCreditReviewGenerate`, and **Who Can Access** on the menu
   item `ContosoCreditReview` after you add it. See [Analyze-License](Analyze-License) and
   [Who-Can-Access](Who-Can-Access).
3. Run **Find Security Gaps**: an uncovered menu item shows here. See [Find-Security-Gaps](Find-Security-Gaps).
4. To show the job on a module menu, add the menu item to a menu extension. **New Element…** has no menu extension
   type; the agent tools do (ask F&O Developer, below), or users can run it from a workspace tile or the URL.

### Phase 5: Try it

1. Quick check on a UDE: run **Deploy Models to Environment** (database sync **Module** if `ContosoCreditReview` is
   new). See [Deploy-to-Environment](Deploy-to-Environment).
2. Right-click the menu item `ContosoCreditReview` and choose **Open in Browser**. The web client opens
   `?mi=action:ContosoCreditReview`, which runs the controller and shows the job's SysOperation dialog.
3. Run it once interactively with a small limit. Then check the rows: right-click `ContosoCreditReview` (table) >
   **Browse Table Data**. See [Browse-Table-Data](Browse-Table-Data).
4. For a quick experiment on one customer without the menu item, use **Run Snippet in Environment** with a `main`
   method that builds a contract and calls the service. Delete the scratch class afterwards. See
   [Run-Snippet](Run-Snippet).

### Phase 6: Test

1. Right-click `ContosoCreditReviewService` > **Generate SysTest Class with Test Data (ATL)**. It creates
   `ContosoCreditReviewServiceTest` with an arrange/act/assert test per public method, customer data from the
   Acceptance Test Library, and offers **Add References** for the ATL packages. See
   [Generate-SysTest-Class](Generate-SysTest-Class).
2. Write two tests: a customer above the limit gets a row; a customer below does not.
3. Build, deploy, and run the tests from **Test Explorer** or **Run Tests**. F&O Studio warns when the build is newer
   than the last deploy and offers **Deploy First**. See [Run-Tests](Run-Tests).

### Phase 7: Schedule and monitor

1. In the web client, open the dialog again, turn on batch processing, set the recurrence (for example daily at
   02:00) and the batch group. This is standard D365FO, not F&O Studio.
2. After a few runs, run **Database Performance Insights** > **Slowest batch jobs (last 7 days)**: runs, average and
   longest duration per job and company. See [Database-Performance-Insights](Database-Performance-Insights).
3. If a run is slow, capture a trace while it runs and use **Analyze Trace…**: the trace lists the batch sessions,
   and you can filter on them. See [Analyze-Trace](Analyze-Trace) and
   [Scenario-Performance-Tuning-a-Slow-Process](Scenario-Performance-Tuning-a-Slow-Process).
4. If a run fails, take the message from the batch job log to **Find Message Source**. See
   [Scenario-From-Error-Message-to-Fix](Scenario-From-Error-Message-to-Fix).

**Debugging the job.** On a cloud-hosted or VHD environment, set `"processName": "Batch.exe"` in the `xpp` launch
configuration to attach to the batch service. See [Debugging-on-Cloud-Hosted](Debugging-on-Cloud-Hosted). Run it
interactively (without batch processing) to debug it in the web client's process instead.

### Phase 8: Review and ship

1. Run **Review My Changes** and the **Pre-Deploy Checklist**. The checklist fails while Run Snippet's scratch class is
   in the model. See [Review-My-Changes](Review-My-Changes) and [Pre-Deploy-Checklist](Pre-Deploy-Checklist).
2. Commit, link the work item, push.

## Doing it with Copilot

**F&O Developer** builds the job:

> Create a SysOperation batch job ContosoCreditReview in ContosoExtensions: contract with a date and a minimum overdue
> amount, a service that writes a ContosoCreditReview row per customer above the limit (one transaction per customer,
> set-based reads), a controller, an action menu item in a menu extension of the Accounts receivable menu, and a
> privilege added to a duty extension. Follow a standard batch job precedent. Build until clean and run the best
> practice checks.

What it does: `xpp_find_examples` for a precedent, `xpp_get_guide` for the SysOperation pattern, `xpp_create_object`
for the classes, menu item, privilege and extensions, `xpp_build`, `xpp_check_best_practice`, and `xppOpenElement` to
show you the service. Run **Start Copilot Checkpoint** first; watch **Copilot Activity**.

**F&O Performance** (read-only) checks it before volume:

> Review ContosoCreditReviewService for performance with 200,000 customers: loops, queries per row, transactions,
> and whether it should split the work into batch tasks.

It runs `xpp_analyze_performance` and reads the tables' indexes; use **Implement the fixes** to hand back to F&O
Developer.

**F&O Test Engineer** writes and runs the tests:

> Write ATL-based SysTests for ContosoCreditReviewService: above the limit gets a row, below doesn't, and a rerun for
> the same date doesn't duplicate rows. Build and run them.

**F&O Support** (read-only) investigates a failed run:

> Last night's Customer credit review batch job ended with an error in its log: <paste the message>. Find where it
> comes from and why.

Checkpoints:
- The plan names a standard precedent before anything is created.
- The service uses one transaction per unit of work; performance analysis is clean.
- The privilege is in a duty; no security gaps.
- Tests pass on the deployed code.

## Checklist

- [ ] Standard precedent read.
- [ ] Wizard created contract, service, controller, menu item and privilege.
- [ ] Contract parameters added; `process` written with one transaction per unit.
- [ ] Analyze Performance clean; build clean.
- [ ] Privilege in a duty; menu item reachable; Find Security Gaps clean.
- [ ] Deployed; run interactively; result rows checked.
- [ ] Tests written and passing.
- [ ] Scheduled in the web client; batch history checked after some runs.
- [ ] Scratch class deleted; Review My Changes and Pre-Deploy Checklist pass.

## Related

- [Wizard-Batch-Job](Wizard-Batch-Job)
- [Find-Similar-Implementations](Find-Similar-Implementations)
- [Snippets](Snippets)
- [Analyze-Performance](Analyze-Performance)
- [Add-to-Privilege](Add-to-Privilege)
- [Run-Snippet](Run-Snippet)
- [Run-Tests](Run-Tests)
- [Database-Performance-Insights](Database-Performance-Insights)
- [Debugging-on-Cloud-Hosted](Debugging-on-Cloud-Hosted)
- [Scenario-Build-a-Feature-End-to-End](Scenario-Build-a-Feature-End-to-End)
