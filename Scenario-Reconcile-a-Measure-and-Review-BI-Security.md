# Scenario: Reconcile a measure and review BI security

Use this handover when a report measure needs an explicit comparison with F&O data and the proposed model needs a security review. Reconciliation checks selected values; the security generator creates a draft. Neither proves the production report or policy is correct.

## Reconcile a report value

1. Capture the BI/Fabric measure value and its filters: company, date range, currency, status and aggregation. Identify the corresponding F&O query with the reporting owner.
2. Ask `xpp_reconcile_data` to compare the values. Keep the suite focused and within the 50-check limit.
3. Before any query runs, inspect the **single confirmation for the whole suite**. It lists every query, not a separate confirmation per query. Approve only if the SQL and scope are appropriate.
4. The F&O side accepts read-only `SELECT` queries and runs them rolled back. Null results and no rows are failed checks rather than zero. Review reported variances and investigate likely causes such as company filtering, 1:N join fan-out, currency basis, UTC cutoffs, valid-time-state records, deleted rows or cancelled transactions.
5. Resolve the measure definition with its owner. Do not change data or infer a correction from a variance report alone.

The query connection and credentials stay in the VS Code extension; the query text is shown before the suite runs. See [Database Access](Database-Access) and [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

## Prepare a security handover

1. Confirm which F&O roles, tables and companies the reporting model is meant to cover.
2. Use `xpp_draft_bi_security` to produce the requested TMDL roles and/or Fabric Warehouse SQL. Pass the same table set, language and model mode as the semantic model where applicable.
3. Compare the output with the intended access matrix and review the generated role predicate, per-company table coverage, company bridge and synced kernel security data with a security specialist.
4. **Regenerate any Fabric SQL RLS script produced by v0.19.0.** Its role predicate did not correctly restrict users to the requested roles; v0.19.1 corrects this.
5. Treat the result as a draft. It does not configure F&O role assignments, deploy or attach security to Power BI/Fabric, generate object-level security, or translate XDS policies into BI predicates.
6. Test effective access through the target platform's actual security configuration in a non-production environment, including positive and negative company/role cases, before approving a release.

Keep the security review separate from measure reconciliation: a matching value does not show that the model is properly secured, and a draft predicate is not a security sign-off.

See [BI, Analytics and Microsoft Fabric / Synapse Link](BI-and-Fabric-Analytics), [Agent Tools: Analysis](Agent-Tools-Analysis), and [Security Model](Security-Model).
