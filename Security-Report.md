# Security Report

**Security Report…** writes one document about a set of roles: the license each role needs and why, its read-only
alternatives, its segregation of duties conflicts, its duties and every entry point it grants. It comes as Markdown, for
a sign-off document, or as CSV, for Excel. Use it to hand security design to a client, an auditor or a functional lead
without screenshots of the Application Explorer. Visual Studio has no equivalent.

## When to use it

- Sign-off of the roles you built or extended, before they go to test or production.
- A review with the functional team of what each role can do and which license it costs.
- A comparison in Excel of the entry points and grants of several roles.
- Documentation of all roles of a model, including the standard roles the model extends.

## Before you start

- An active D365FO configuration with its packages on disk (UDE, cloud-hosted or VHD). No sign-in or database.
- For CSV, a place to save the file. Markdown opens in an editor tab; save it where you want.

## How to use it

### Start it

| From | How |
| --- | --- |
| [Security View](Security-View), on a role | Right-click a role > **Security Report…**. If several roles are selected (Ctrl+click), the report covers the role you clicked and the selected roles. |
| [Security View](Security-View) title bar | The file button (**Security Report…**). |
| Dynamics 365 view | **Security** > **Security Report…** |
| Command Palette | **F&O Studio: Security Report…** |

### Choose the roles

When not started on a role, a picker asks for the scope:

| Option | Roles in the report |
| --- | --- |
| **Selected roles (N)** | The roles selected in the Security view. Shown only when roles are selected. |
| **Roles of model…** | Pick a model: every role of that model, plus every standard role the model extends with a role extension, sorted by name. |
| **Pick roles…** | Type part of a role name or label (empty: roles of your models), then select one or more roles. |

### Choose the format

| Format | Description in the picker | Result |
| --- | --- | --- |
| **Markdown** | sign-off document | Opens in a new untitled editor, with the Markdown preview to the side. Save it with **File > Save As**. |
| **CSV** | for Excel | A save dialog opens, proposing `security-report.csv`, `security-report-<model>.csv` or `security-report-<role>.csv` in the first workspace folder. The file is UTF-8 with a byte order mark so Excel reads it correctly. A notification offers **Open**. |

## What the Markdown report contains

```markdown
# Security report: model ContosoExtensions

Generated 2026-11-25 10:30 from the metadata (all packages). Licenses follow the menu items'
ViewUserLicense (Read) and MaintainUserLicense (other grants).

| Role | License | Duties | Privileges | Entry points |
|---|---|---|---|---|
| ContosoOrderClerk | Activity | 4 | 12 | 37 |
| ContosoOrderSupervisor | ... | ... | ... | ... |

## ContosoOrderClerk (<role label>)

**License:** Activity (Activity: 5, Team Members: 20, None: 12 entry points)

Menu items that require it (first 5 of 5):
- <menu item> [Read,Update] via Role ContosoOrderClerk > Duty <duty> > Privilege <privilege> [Read,Update]

Read-only alternatives:
- <menu item>: Read,Update needs Activity; Read only would need Team Members

Segregation of duties: no conflicts with the default rules.

Duties: <duty>, <duty>, ...

| Entry point | Type | Grant | License |
|---|---|---|---|
| ContosoOrderStatus | MenuItemDisplay | Read | Team Members |
```

In detail:

1. **Title and note.** `Security report`, with `: model <name>` when you picked a model, the date and time it was
   generated, and how licenses are computed.
2. **Summary table.** One row per role: license, number of duties, privileges and entry points it reaches. A role that
   is not found has the row `<role> | not found`.
3. **One section per role**, headed by the role name and its label as stored in the metadata:
   - **License** with the number of entry points per license (see [Analyze License](Analyze-License) for the rules).
   - **Menu items that require it**: the entry points that drive an Activity or Operations license, up to 25, each with
     its grant and the paths that grant it.
   - **Read-only alternatives**: up to 10 grants that would lower the license if they were Read only.
   - **Segregation of duties**: the conflicts with the built-in rules, each as
     `**<severity>** <rule>: <first duty> + <second duty> (<reason>)`, or "no conflicts with the default rules".
   - **Duties**: every duty the role reaches (including sub-roles and role extensions), sorted.
   - **Entry points table**: every entry point the role reaches, sorted by name, with type, merged grant and the license
     that grant needs. Up to 400 rows; a last row says how many more there are.

## What the CSV contains

One header row and one row per entry point of each role:

| Column | Content |
| --- | --- |
| Role | The role name. |
| License | The role's license. |
| Duty or role path | The first path that grants the entry point, for example `Role TradeSalesClerk > Duty <duty> > Privilege <privilege> [Read]`. |
| Privilege | Empty; the privilege is the last step of the path. |
| Entry point type | `MenuItemDisplay`, `MenuItemOutput` or `MenuItemAction`. |
| Entry point | The menu item name. |
| Grant | The merged grant, for example `Read,Update,Create,Delete`. |
| Entry point license | The license this grant needs. |

Roles that are not found are left out of the CSV. Values with commas, quotes or line breaks are quoted.

## Options and settings

None. The report always uses the built-in segregation of duties rules, even when `xpp.security.sodRulesFile` is set; run
[Segregation of Duties](Segregation-of-Duties) to check your own rules.

## How it works

- Command `xpp.security.report` in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts) (`report`). CSV is
  saved by `exportText` in
  [src/security/securityPanel.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/securityPanel.ts).
- The extension calls the server's `security` language action with `op: 'report'`, the roles or the model, and the
  format.
- [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)
  (`Report`) runs `License`, `Expand` and `SegregationOfDuties` (built-in rules) for each role over the cached security
  index and writes the text. With a model and no roles, it takes the roles whose model is that model or that the model
  extends.
- Copilot agents produce the same report with `xpp_analyze_security` `op=report` (`roles` or `model`, `format`
  `markdown` or `csv`); see [Agent Tools: Analysis](Agent-Tools-Analysis).

## Limitations

- Metadata only: no users, no role assignments, nothing from the environment.
- Role labels are written as stored (a label ID such as `@SYS12345` is not translated in the report).
- Up to 25 license drivers, 10 read-only alternatives and 400 entry points per role in the Markdown report. The CSV has
  every entry point.
- Data entity and table permissions are not listed in the report.
- Segregation of duties uses the built-in rules only.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Give roles, or a model whose roles (or role extensions) to report." | The picked model has no roles and extends none. | Pick another model, or pick roles. |
| A role row says `not found` | The role name is not in the metadata, or the index is stale. | Check the name; click **Refresh Security** in the [Security View](Security-View). |
| Conflicts from your rules file are missing | The report uses the built-in rules. | Run **Check Segregation of Duties** for your rules and attach its export. |

## Related

- [Analyze License](Analyze-License)
- [Segregation of Duties](Segregation-of-Duties)
- [Security View](Security-View)
- [Find Security Gaps](Find-Security-Gaps)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [Scenario: Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)
- [Scenario: Prepare and ship a release](Scenario-Prepare-and-Ship-a-Release)
