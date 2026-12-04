# Scenario: Trace a BI measure to its F&O source

Use this workflow when a report's invoice or sales measure needs an evidence-based source mapping. It follows local metadata and X++ first; an optional, user-confirmed AxDB query checks a narrowly scoped result. It does not decide the business definition from a column name alone.

## Starting point

Suppose a report shows a customer-invoice value that needs to be traced. You know the report's stated measure and filters, but not yet which posted source table, fields or business logic it uses. Use standard metadata names such as `CustInvoiceJour` and `CustInvoiceTrans`; do not include customer records or identifiers in documentation or prompts.

## Trace the source

1. In the ERD or **Browse Table Data**, choose **Trace Origin** on a relevant starting table, or open the **F&O BI & Fabric Analyst** and describe the measure, filters, company/currency basis and date basis.
2. Ask the agent to inspect `CustInvoiceJour` and, if relevant to the stated definition, `CustInvoiceTrans` with `xpp_describe_data_model`. Have it verify actual fields and labels from the connected metadata rather than assume them.
3. Follow the relations and identify whether relevant fields come from a table extension or inherited table. Use the ERD and **Data Dictionary…** to make the source mapping reviewable.
4. Treat the listed X++ writers as candidates. Read the indicated methods with `xpp_read_object`; trace the posting or calculation path and note any logic that affects status, currency conversion, date cutoffs or cancellation.
5. If a data check is needed and the right database access is configured, ask for a narrow read-only AxDB query. Review the SQL confirmation and result; keep company, date and row limits explicit. This checks data in that environment, not the general KPI definition.
6. Record the evidence for the reporting owner: measure definition, source table/field, relation or extension origin, method path, filters, company and currency basis, and any unresolved questions.

## What to expect

The metadata tools return table/entity descriptions and X++ writer candidates; they do not infer every report's DAX or prove its aggregation logic. Confirm the measure with its owner and compare with the report definition. If it is ready for external reporting, continue with [Scenario: Plan Fabric or Synapse Link](Scenario-Plan-Fabric-and-Synapse-Link).

See [BI, Analytics and Microsoft Fabric / Synapse Link](BI-and-Fabric-Analytics), [Agent Tools: Analysis](Agent-Tools-Analysis), and [Entity Relationship Diagram](Entity-Relationship-Diagram).
