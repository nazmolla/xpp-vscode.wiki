# Agents for Functional Consultants

F&O Studio includes ten Copilot agents written for functional consultants and key users. They answer in business
terms (menu paths, fields as labelled in the client, setup and data) and show X++ only when you ask. They read the
application's metadata with the F&O Studio tools when a development environment is connected, and look at the running
environment through Microsoft's Dynamics 365 ERP MCP server. Five shared agents (Solution Designer, Architect,
Security & License, Integration, and BI & Fabric Analyst) also serve consultants; they are described on [Agents for Developers](Agents-for-Developers).

For how agents are picked and routed, see [Copilot Agents](Copilot-Agents).

## When to use them

- You need to know what a field, parameter or process does and which setup drives it.
- A user reports an error or an unexpected result, and you want the setup or data cause and the fix.
- You need to explain why a sales order, invoice, voucher or item looks the way it does.
- You are designing roles, writing test scenarios, running a fit-gap, planning a data migration or writing release
  notes.

## Before you start

| Need | Why |
|---|---|
| VS Code with GitHub Copilot, chat in agent mode | The agents are Copilot custom agents. |
| F&O Studio installed | It contributes the agents. |
| Dynamics 365 ERP MCP server connected (recommended) | Lets the agents read setup, open forms and read data in the running environment. Microsoft's setup page: [Use the Dynamics 365 ERP MCP server in VS Code](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/mcp/mcp-vscode). |
| A development environment connected in F&O Studio (optional) | Makes the F&O Studio tools (`xpp_*`) available: the agents can then read forms, tables, labels and the code behind a behaviour. See [Connect to Environment](Connect-to-Environment). |
| Database access (optional) | On a development environment, `xppQueryData` reads the business database with one read-only SELECT. See [Database Access](Database-Access). |

### Working without a development environment

You can use most functional agents without a development environment. Explainer, Setup Advisor, Data Investigator,
Functional Triage, Test Scenarios, Fit-Gap Analyst and Data Migration then work from the live environment and
documentation (`xpp_search_docs` when available, otherwise Microsoft Learn on the web), and say that metadata-based
checks were skipped. Role Designer and Release Notes rely on the F&O Studio tools (`xpp_analyze_security`,
`xpp_diff_changes`), so they need a development environment for a full answer.

### The Dynamics 365 ERP MCP server

The ERP MCP server is Microsoft's MCP server for Finance & Operations. F&O Studio does not install or configure it.
When it is connected, the agents use its tools to see the environment as users see it:

| Tools | Used for |
|---|---|
| `data_*` | Find and read records through data entities (and, when allowed, create, update or delete them) |
| `form_*` | Open menu items and forms, read controls, filter grids, open lookups |
| `api_*` | Find and invoke actions |

When it is not connected, the agent suggests connecting it, or opens the environment with the browser tools.

## The rule about changes

Only two functional agents may change anything: **F&O Setup Advisor** and **F&O Data Migration**. They follow this
rule:

- They create, change or delete data, setup, security or metadata only after you explicitly allow that change.
- Only in a development, sandbox or build environment, never in production.
- If they don't know which kind of environment it is, they ask, and treat it as production until you answer.
- Where they may not change something, they describe the change: the menu path and the values to enter.

All other functional agents are read-only. They recommend changes and offer the next agent.

Always tell the agent which environment you are connected to, for example "This is the UAT sandbox" or "This is
production; read only".

## Overview

| Agent | Changes things? | Use it to | Hands off to |
|---|---|---|---|
| [F&O Functional Explainer](#fo-functional-explainer) | No | Explain a form, field, parameter or process | Setup Advisor |
| [F&O Setup Advisor](#fo-setup-advisor) | Yes, with permission | Check configuration and say what to fix | Data Investigator |
| [F&O Data Investigator](#fo-data-investigator) | No | Explain why a record looks the way it does | Setup Advisor |
| [F&O Functional Triage](#fo-functional-triage) | No | Turn a user's error into a cause and a fix | F&O Support |
| [F&O Role Designer](#fo-role-designer) | No | Design roles for a job, with license and SoD | Developer, Security & License |
| [F&O BI & Fabric Analyst](#fo-bi--fabric-analyst) | No | Trace F&O data into reporting; plan Fabric/Synapse Link, semantic models and migration | Developer, Integration |
| [F&O Test Scenarios](#fo-test-scenarios) | No | Write functional test cases | (none) |
| [F&O Fit-Gap Analyst](#fo-fit-gap-analyst) | No | Classify requirements against standard | Solution Designer |
| [F&O Data Migration](#fo-data-migration) | Yes, with permission | Plan loads and fix import errors | Integration |
| [F&O Release Notes](#fo-release-notes) | No | Write user-facing release notes | (none) |

## F&O Functional Explainer

Explains the system to a functional consultant or key user.

How it works:

1. Finds the form, field or process (`xpp_find_object`, `xpp_get_form_layout` for what the form shows,
   `xpp_read_label`).
2. Reads the logic behind it (`xpp_read_object`, `xpp_find_references`) to know which parameters and setup it uses and
   when, and translates that into business rules.
3. Confirms with Microsoft Learn (`xpp_search_docs`) and, when connected, the actual setup in the live environment.

Output: a short explanation: what it does, the setup that drives it (menu path, field, values), examples and
exceptions.

Example prompts:

```text
What does the "Credit limit type" parameter in Accounts receivable parameters do?
```

```text
On the customer group form, what is the "Terms of payment" field used for when a sales order is created?
```

```text
When does a sales order line get its warehouse from the item and when from the customer?
```

## F&O Setup Advisor

Reviews configuration and says what to fix. It may change setup only with your permission and never in production.

How it works:

1. Reads the setup in the live environment: parameters forms, number sequences, posting profiles, groups, defaults,
   per legal entity.
2. Knows what each setting does (`xpp_read_object` on the parameters table and the code that reads it,
   `xpp_search_docs`) to judge its impact.
3. Compares against what the process needs, or against another legal entity or environment when you ask.

Output: a checklist: setting (menu path), current value, expected value, impact, fix.

Example prompts:

```text
Check the Accounts receivable setup in legal entity USMF for invoicing sales orders. This is a sandbox; read only.
```

```text
Compare the number sequences of USMF and DEMF for sales orders and invoices.
```

## F&O Data Investigator

Investigates data, one record at a time.

How it works:

1. Finds the record and its related records (lines, transactions, vouchers, inventory dimensions, settlements) in the
   live environment, or with `xppQueryData` on a development environment. It uses the table relations
   (`xpp_read_object`) to join correctly and filters by company (DataAreaId).
2. Finds the setup and code that produced the values (defaults, posting, price and discount logic) with the F&O
   Studio tools.
3. Keeps queries narrow: specific records, few columns, row limits.

Output: what happened to the record, step by step, with the evidence (records, fields, values) and the setup or
action that caused it; how to correct it, if needed.

Example prompts:

```text
Sales order SO-000123 in USMF has a line discount of 10% that nobody entered. Why?
```

```text
Why did invoice CIV-000045 post to main account 130100 instead of 130200?
```

See also [Scenario: Investigate Why a Record Looks Wrong](Scenario-Investigate-Why-a-Record-Looks-Wrong).

## F&O Functional Triage

First line for a user's error or unexpected result.

How it works:

1. Gets the exact message and context (form, action, company, record).
2. Runs `xpp_find_message_source`. For "Field '...' must be filled in." the platform checks a mandatory field: the
   agent finds which field on the form or entity is empty. Otherwise it reads the condition in the raising code and
   translates it into setup and data.
3. Checks that setup or data in the live environment.
4. If the cause is a code defect, says so and hands off to F&O Support.

Output: the cause in one sentence, evidence, the fix (menu path and values), and how to avoid it next time.

Example prompts:

```text
A user gets "Field 'Customer group' must be filled in." when creating a customer in USMF. What's missing?
```

```text
Posting a vendor invoice fails with "The posting profile is not set up". The vendor is in group 10.
```

See also [Find Message Source](Find-Message-Source) and [Scenario: From Error Message to Fix](Scenario-From-Error-Message-to-Fix).

## F&O Role Designer

Designs security roles from job descriptions.

How it works:

1. Lists the tasks the job needs (menu items, view or maintain) and the ones it must not have.
2. Finds standard roles and duties that cover them (`xpp_analyze_security` with `op=access` and `op=placement`),
   preferring reuse over new privileges.
3. Checks the license (`op=license`) and conflicts (`op=sod`), and proposes read-only access where it lowers the
   license.

Output: the role design: roles and duties to assign, duties or privileges to add or remove, license per role,
conflicts and mitigations. Building new security elements goes to the F&O Developer.

Example prompts:

```text
Design a role for a sales clerk who enters and confirms sales orders but must not post invoices or change prices.
```

```text
Can a user with TradeSalesClerk get by with a cheaper license if we remove maintain access on customer groups?
```

See also [Scenario: Design a Security Role and Reduce License Cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost).

## F&O BI & Fabric Analyst

Read-only BI, analytics and Microsoft Fabric / Synapse Link specialist for Dynamics 365 Finance & Operations. It
bridges local F&O metadata and X++ writers to reporting; it does not provision cloud services or publish reports.

Use it to answer questions such as "where does this measure come from?", plan table-first reporting, inventory a
legacy BYOD or Entity Store design, generate a semantic-model starting point, prepare a data dictionary, or reconcile
a BI total against AxDB.

### How to work

1. **Trace the source.** The agent calls `xpp_describe_data_model` on the table, view or entity. It can return
   effective fields (including table extensions and their origin), localized labels and HelpText, enums, keys,
   inheritance, relations, Fabric Link eligibility and top X++ writers. It should read relevant writer methods and
   state evidence and limits; a list of writers alone does not establish the business definition of a KPI.
2. **Plan synchronization.** `xpp_plan_fabric_link` maps selected tables, entities, forms, Entity Store measurements
   or models to physical tables, including required inheritance base tables, custom extension fields, eligibility
   findings and starter SQL views. Physical tables are the preferred table-first route for external reporting.
3. **Assess legacy designs.** `xpp_assess_bi_migration` keeps BYOD `AxDataEntityView` assets separate from Entity
   Store `AxAggregateMeasurement`/`AxAggregateDimension` assets. The latter are for Power BI Embedded inside F&O
   workspaces; neither pathway is assumed to be active just because metadata exists. Its effort and complexity are
   heuristics, not a migration commitment.
4. **Create handover material.** `xpp_generate_semantic_model` produces PBIP/TMDL starting files from selected tables,
   entities or measurements. `xpp_generate_data_dictionary` exports localized Markdown or CSV for reporting teams.
   Review files and model relationships before handing them to the Power BI Authoring MCP or another modeling tool.
5. **Reconcile measures.** It may prepare checks for `xpp_reconcile_data`; VS Code asks once for the whole suite and
   lists every read-only AxDB query before running it. Compare the user-supplied BI value with the F&O result; investigate
   variance hints rather than treating a match as proof that the business definition is correct.
6. **Security handover.** `xpp_draft_bi_security` produces draft Power BI TMDL roles and/or Fabric SQL RLS, and lists
   XDS policies and role grants as review evidence. It does not configure effective F&O, Power BI or Fabric security.

**Critical security caveats:** regenerate all Fabric SQL RLS scripts generated by v0.19.0; the role predicate in that
release did not filter on requested roles correctly. v0.19.1 requires an enabled, currently valid assignment of a
requested role (or a role containing it) and respects company restriction. XDS policies are inventoried, not
translated. Object-level security is not generated. Treat all output as a draft: have a security specialist review
the role model, mappings, company context, synced kernel tables and SQL/TMDL, then test effective access in a
non-production environment before use.

The agent needs the F&O Studio metadata tools for F&O-specific table, extension, relation, label and writer analysis.
Without a development environment it can discuss general architecture, but must say that metadata checks were not
available. AxDB reconciliation also needs the VS Code extension and database access; it does not receive credentials.

Example prompts:

```text
Trace the source of the invoiced amount used in this report. Show the table fields, extension origin, joins, enum
labels and X++ writers, and tell me what metadata or database evidence is still needed.
```

```text
Plan a table-first Fabric Link dataset for the tables behind this report. Include inherited base tables, change
tracking eligibility, extension fields and starter SQL views. Do not assume the plan is deployed.
```

```text
Draft a reconciliation check for the BI total I provide against a read-only AxDB query. Show the query and wait for
my confirmation before it runs.
```

See [Agent Tools: Analysis](Agent-Tools-Analysis), [Agent Tools: Build and Data](Agent-Tools-Build-and-Data),
[Entity Relationship Diagram](Entity-Relationship-Diagram) and [Database Access](Database-Access).

## F&O Test Scenarios

Writes test cases a key user can run.

How it works:

1. Identifies the process and the changed behaviour (from the requirement, the design, or `xpp_diff_changes`).
2. Finds the forms and fields involved (`xpp_get_form_layout`) so steps use the client's labels and menu paths.
3. Covers the happy path, variations (setup, legal entity, dimensions), negative cases (validations) and regression
   of the standard process.

Output: a table per scenario with ID, title, preconditions and test data, steps (menu path, action, values) and
expected result; optionally a Task Recorder outline.

Example prompts:

```text
Write test scenarios for the new credit hold reason on customer groups, including negative cases.
```

```text
Write regression scenarios for sales order confirmation after the changes in this branch.
```

## F&O Fit-Gap Analyst

Classifies requirements against standard D365FO.

How it works: for each requirement, it searches Microsoft Learn (`xpp_search_docs`) and the standard application
(`xpp_find_examples`, `xpp_find_object`) for the feature, checks feature management and parameters, and estimates the
gap.

Output: a table with ID, requirement, fit (Standard, Configuration, Extension, ISV, Process change), how it's met
(feature, menu path, or the gap), evidence (doc link or element), complexity (Low, Medium, High) and notes; then a
summary and the gaps to design next.

Example prompts:

```text
Fit-gap these requirements:
1. Block sales orders for customers over their credit limit.
2. Print the customer's VAT number on the invoice.
3. Approve purchase requisitions above 10,000 by two managers.
```

## F&O Data Migration

Plans and troubleshoots data migration with data management. It may change data only with your permission and never
in production.

How it works:

1. Finds the entities per data area (`xpp_list_objects` on `AxDataEntityView`, or the entity list in the environment)
   and reads their fields, mandatory fields, natural keys and staging (`xpp_read_object`).
2. Orders the loads by dependency (setup before masters before open transactions), per legal entity.
3. For import errors, reads the error, finds its source (`xpp_find_message_source`; for "must be filled in" it lists
   the mandatory fields) and the staging record.

Output: a migration plan (entity per data area, keys, required fields, sequence, templates and validation steps), or
for errors, the cause and the corrected data.

Example prompts:

```text
Plan the migration of customers: groups, customers, addresses, contacts and open balances for USMF.
```

```text
The customer import fails with "Field 'Customer group' must be filled in." for 30 rows. What's wrong with the file?
```

See also [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration).

## F&O Release Notes

Explains a release to the people who use the system.

How it works:

1. Lists the changes (`xpp_diff_changes`, commit messages and linked work items) and reads enough of each to know the
   user-visible effect (forms, fields, validations, reports, security).
2. Groups them by business process and audience.

Output: release notes per process: what changed and why, who is affected, new or changed setup (menu path), and
training or communication notes. No technical jargon.

Example prompts:

```text
Write release notes for this branch for the accounts receivable team.
```

## A typical consultant flow

```text
F&O Functional Triage    "Users in USMF get 'Field 'Customer group' must be filled in.' when they create customers."
   -> (setup cause found)
F&O Setup Advisor        "Check the setup described above in the environment."
   -> Explain a record
F&O Data Investigator    "Investigate a record affected by the setup above."
```

If Triage finds a code defect, it hands off to F&O Support (a developer agent) with **Investigate in code**.

## Limitations

- Live checks need the Dynamics 365 ERP MCP server, which you set up separately. Without it, the agents fall back to
  the browser tools or describe what to check.
- Without a development environment, metadata-based checks (forms, fields, code behind a behaviour) are skipped; the
  agent says so.
- Read-only agents are read-only by instruction. Tell agents the environment type, and never give production write
  permission you don't intend.

## Related

- [Copilot Agents](Copilot-Agents)
- [Agents for Developers](Agents-for-Developers)
- [Find Message Source](Find-Message-Source)
- [Who Can Access](Who-Can-Access), [Analyze License](Analyze-License), [Segregation of Duties](Segregation-of-Duties)
- [Verify Changes in the Running App](Verify-Changes-in-Running-App)
