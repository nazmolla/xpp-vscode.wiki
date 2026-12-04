# BI, Analytics and Microsoft Fabric / Synapse Link

F&O Studio's v0.19.0–0.19.1 BI suite connects local Finance and Operations metadata to reporting analysis and Fabric planning. It helps teams trace a number to the metadata and X++ that produce it, plan table-first synchronization, assess older BI paths, create semantic-model starting files, export a data dictionary, reconcile reported values against AxDB, and prepare a security draft.

**The planning and generation tools inspect metadata or produce draft files. They do not provision Fabric, configure Fabric Link or Synapse Link, publish a Power BI model, deploy access policies, or prove that a KPI definition is correct.**

## Start with the BI & Fabric Analyst

Use the read-only **F&O BI & Fabric Analyst** Copilot agent for an evidence-led walkthrough. It can use the tools below when F&O Studio is connected to an environment with local metadata. Live-data checks need separately configured database access: `xpp_query_data` asks for confirmation per query, while `xpp_reconcile_data` shows one confirmation listing all queries in its suite. See [Database Access](Database-Access).

Quick entry points:

- In the ERD, choose **Trace Origin** to start with the selected table.
- In **Browse Table Data**, choose **Trace Origin** to ask about the browsed table.
- Ask the agent *“Where does this report measure come from?”* and provide the measure definition, its filters, and the report source if known.

The agent should separate metadata evidence, X++ writer candidates and any AxDB observations. A table name or writer list alone does not establish a report's business definition; inspect the relevant methods and confirm filters, company, currency, date and aggregation rules.

## Six BI MCP tools

The tools are read-only with respect to metadata. They are available to MCP agents; measure reconciliation is a separate VS Code language-model tool, `xpp_reconcile_data`.

| Tool | Use |
|---|---|
| `xpp_describe_data_model` | Describe a table, view or data entity, including effective fields, extension origin, labels and HelpText, enums, keys, inheritance, relations, Link eligibility and (for tables) top X++ writers. |
| `xpp_generate_data_dictionary` | Export a localized Markdown or CSV data dictionary for tables, entities or a model. |
| `xpp_plan_fabric_link` | Resolve requested tables, entities, forms, measurements or models into physical tables; check inheritance and row-version-change-tracking eligibility; optionally produce starter SQL views. |
| `xpp_assess_bi_migration` | Assess BYOD entities and Entity Store / Power BI Embedded aggregate measurements as separate tracks, with complexity and effort heuristics. |
| `xpp_generate_semantic_model` | Generate standard PBIP/TMDL starting files from tables, entities or measurement blueprints, with a relationship summary and Direct Lake or Import mode. |
| `xpp_draft_bi_security` | Draft Power BI TMDL roles and/or Fabric Warehouse SQL row-level security from selected F&O roles and data; list matching XDS policies for human review. |

For exact inputs, output notes and important limits, see [Agent Tools: Analysis](Agent-Tools-Analysis). The reconciliation tool is documented in [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

## A practical workflow

1. **Trace the number.** Start with the table, view or entity used by a report. Use `xpp_describe_data_model`, follow the relevant relations and extension fields, then read the named X++ writer methods. See [Scenario: Trace a BI measure to its F&O source](Scenario-Trace-a-BI-Measure-to-FnO-Source).
2. **Plan synchronization.** Prefer identifying physical tables first. Run `xpp_plan_fabric_link` for Link to Microsoft Fabric or Synapse Link, then review the resolved tables and eligibility findings. See [Scenario: Plan Fabric or Synapse Link](Scenario-Plan-Fabric-and-Synapse-Link).
3. **Assess existing feeds.** Keep BYOD data entities separate from Entity Store aggregate measurements. Treat effort as an estimate and verify active usage and downstream dependencies. See [Scenario: Assess BYOD and Entity Store migration](Scenario-Assess-BYOD-and-Entity-Store-Migration).
4. **Build a reporting handover.** Export a data dictionary, generate a semantic-model starting point if useful, and reconcile selected measures against read-only AxDB queries. See [Scenario: Reconcile a measure and review BI security](Scenario-Reconcile-a-Measure-and-Review-BI-Security).
5. **Review and validate.** Have reporting and security owners review all generated SQL, TMDL and metadata assumptions. Configure and test the actual Link, model and access controls through their supported tools and in a non-production environment.

## ERD and Browse Data shortcuts

The ERD offers **Copy SQL Join**, **Data Dictionary…** and **Trace Origin**. Its SQL is a scaffold: inspect joins and company filters before use. Browse Table Data also offers **Trace Origin**. These UI actions complement the MCP workflow; they do not themselves validate a measure or connect a report to Fabric.

## Security and release caveats

- **Regenerate every Fabric SQL RLS script generated by v0.19.0.** Its role predicate did not correctly restrict users to the requested roles. v0.19.1 corrects the predicate to require an enabled, currently valid assignment of a requested role (or a role containing it) and apply the company restriction.
- A generated RLS/TMDL result is a **draft**, not effective F&O security. It does not configure F&O assignments, secure a live Power BI/Fabric model, or generate object-level security.
- XDS (`AxSecurityPolicy`) is inventoried for review, **not translated** into BI predicates. Review role inheritance, company context, synced kernel tables, data coverage and generated policy text with a security specialist; test effective access in non-production.
- Reconciliation presents all query text in **one confirmation before the suite runs**. It accepts read-only `SELECT` queries, rolled back; a null result or no rows is a failed check, not zero. More than 50 checks are refused.
- Generated plans, starter views and TMDL are starting points, not proof of deployment or runtime behavior.

See also [Security Model](Security-Model), [Database Access](Database-Access), and [Entity Relationship Diagram](Entity-Relationship-Diagram).
