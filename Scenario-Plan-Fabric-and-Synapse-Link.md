# Scenario: Plan Fabric or Synapse Link

Use a table-first plan when preparing an external reporting feed. The F&O Studio planner resolves metadata and creates an implementation starting point; it does not provision, configure or verify a Microsoft Fabric or Azure Synapse Link connection.

## Plan from physical tables

1. Start with the source tables that the reporting requirement actually needs. For a posted-invoice example, ask the **F&O BI & Fabric Analyst** to inspect standard tables such as `CustInvoiceJour` and `CustInvoiceTrans` and verify their roles and fields against the active metadata.
2. Call `xpp_plan_fabric_link` with the table list, the desired target (`fabric` or `synapse`) and `includeViews` if you want starter SQL views. Prefer physical tables as the planning basis; an entity, form, aggregate measurement or model can be used as a discovery input, but it does not replace checking the resolved tables.
3. Review every resolved table, inherited base table and custom extension field. Confirm `AllowRowVersionChangeTracking` eligibility: a metadata eligibility result is a planning check, not a configured Link.
4. If the tool emits starter views, inspect table aliases, columns, join conditions, company joins and any TODO. In v0.19.1 entity-view joins come from metadata relations, with `DATAAREAID` between per-company tables; unresolved joins are emitted as `ON 1 = 0` with a TODO rather than a potentially row-multiplying join.
5. Export a reporting data dictionary for the selected tables. Ask the data-platform owner to decide the actual synchronization options, retention, capacity, refresh, ownership and monitoring.
6. Configure the chosen Link using its supported Microsoft workflow, then independently verify the synchronized tables and refresh behavior in the target service before building reports on them.

## If starting from an existing entity or measurement

An entity or Entity Store measurement can be supplied as an input to discover physical tables. Review the returned table list and the inheritance/base-table requirements before planning. For migration assessment, keep BYOD data entities separate from Entity Store aggregate measurements; see [Scenario: Assess BYOD and Entity Store migration](Scenario-Assess-BYOD-and-Entity-Store-Migration).

## Boundaries

The planner does not create Fabric capacity, a Lakehouse/Warehouse, a Synapse Link profile, or security assignments. Starter SQL is not executed or runtime-validated by this workflow. Confirm all generated joins and business filters with the data owner before using them.

See [BI, Analytics and Microsoft Fabric / Synapse Link](BI-and-Fabric-Analytics), [Agent Tools: Analysis](Agent-Tools-Analysis), and [Entity Relationship Diagram](Entity-Relationship-Diagram).
