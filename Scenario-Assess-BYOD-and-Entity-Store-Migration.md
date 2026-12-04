# Scenario: Assess BYOD and Entity Store migration

Use the migration assessor to inventory the two older F&O reporting paths without conflating them. This is a planning exercise: it provides complexity and effort heuristics, not an automated migration or a recommendation to replace a working feed.

## Keep the two tracks separate

1. Gather the existing BYOD entity list and the Entity Store / Power BI Embedded aggregate-measurement list from the team that owns the reports.
2. Run `xpp_assess_bi_migration` with the relevant `entities` and `measurements` (and `models` when useful). For example, metadata names such as `CustCustomerV3Entity` and `QMSCAPACaseMeasure` can be used as starting inputs when present in the selected version's metadata.
3. Review **Track A: BYOD Migration** separately from **Track B: Entity Store Migration**. Track A concerns data entities; Track B concerns aggregate measurements and dimensions used by Power BI Embedded workspaces in F&O.
4. Read the complexity and effort estimates as heuristics. Confirm actual feed schedules, consumers, transformations, data retention and operational ownership with the relevant team.
5. When database access is available, review and explicitly confirm any suggested AxDB usage-verification query before running it. A metadata inventory or a local usage check alone does not prove that no downstream consumer depends on a feed.
6. For a candidate replacement, use `xpp_plan_fabric_link` to resolve its physical tables, inheritance and Link eligibility. Then ask the reporting owner to validate a proposed target architecture and the migration sequence.

## What this assessment does not do

It does not migrate BYOD packages, replace Entity Store measurements, configure Fabric/Synapse Link, move historical data, rewrite downstream reports or verify parity. Keep both paths available until the responsible owners have tested and signed off the replacement.

See [BI, Analytics and Microsoft Fabric / Synapse Link](BI-and-Fabric-Analytics), [Agent Tools: Analysis](Agent-Tools-Analysis), and [Scenario: Plan Fabric or Synapse Link](Scenario-Plan-Fabric-and-Synapse-Link).
