# Find Security Gaps

**Find Security Gaps** checks the security of the models you pick and lists what is missing or too broad: menu items no
privilege grants, privileges and duties nobody gets, over-granting, license upgrades hidden in View privileges,
references to objects that do not exist, and data entities without permissions. It runs on the metadata, so you find
these problems before a user reports "I cannot open this form" after a deployment. Visual Studio's best practice checks
cover part of this per element; this check looks across the whole security chain.

![Find Security Gaps with no gaps found](images/security-gaps.png)

## When to use it

- After you add menu items, privileges, duties, role extensions or data entities to a model.
- Before a deployment: the [Pre-Deploy Checklist](Pre-Deploy-Checklist) runs this check and treats errors as blocking.
- When you review someone else's security changes (see [Review My Changes](Review-My-Changes)).

## Before you start

- An active D365FO configuration with its packages on disk (UDE, cloud-hosted or VHD). No sign-in or database.
- The models you want to check. By default your models (the models in the custom metadata folder) are selected.

## How to use it

1. Start the check:
   - [Security View](Security-View) title bar: the checklist button (**Find Security Gaps**);
   - Dynamics 365 view: **Security** > **Find Security Gaps…**;
   - Command Palette: **F&O Studio: Find Security Gaps**.
2. Pick the models to check. The list shows every model; your models are already selected. You can select several.
3. The result opens in the security panel, titled `Security gaps: <models>`.

Findings are grouped by severity: **Errors**, **Warnings** and **Information**, each with its count. Each group is a
table:

| Column | Meaning |
| --- | --- |
| Object | The element with the problem; click it to open it. |
| Type | Its element type. |
| Check | The finding kind (see below). |
| Message | What is wrong and what it means for users. |

Rows have a red, yellow or blue bar for errors, warnings and information. When nothing is found the panel says "No gaps
found."

**Copy as Markdown** and **Export…** in the panel header copy or save the result (default file name
`security-gaps.md`).

## The checks

Only elements in the selected models are checked. References are resolved against every package, so a menu item of your
model granted by a privilege in another model counts as granted.

| Check | Severity | Object | Finds | Message |
| --- | --- | --- | --- | --- |
| `UngrantedMenuItem` | Error | Menu item | A display, output or action menu item that no privilege (in any package) has as an entry point. | No privilege grants this menu item: users without System administrator cannot open it. |
| `MissingEntryPoint` | Error | Privilege | A menu item entry point that names a menu item that does not exist. | Entry point `<type> <name>` does not exist. |
| `MissingPrivilege` | Error | Duty | A duty that lists a privilege that does not exist. | Privilege `<name>` does not exist. |
| `MissingDuty` | Error | Role | A role of the selected models, or a role extension of the selected models, that adds a duty that does not exist. Standard roles are checked only for duties your role extensions add. | Duty `<name>` does not exist (added by `<extension>`). |
| `OrphanPrivilege` | Warning | Privilege | A privilege that is in no duty and no role (duty and role extensions count). | The privilege is in no duty or role, so nobody gets it. |
| `EmptyPrivilege` | Warning | Privilege | A privilege with no entry points, no data entity permissions and no table permissions. | The privilege grants nothing. |
| `OverGrant` | Warning | Privilege | A privilege whose name ends with `View` and grants Create or Delete on a display menu item. | A View privilege grants `<grant>` on `<menu item>`; View privileges should grant Read only. |
| `LicenseUpgrade` | Warning | Privilege | A privilege whose name ends with `View` and grants more than Read on a menu item whose maintain license is higher than its view license. | Granting `<grant>` on `<menu item>` needs `<maintain license>` instead of `<view license>`. |
| `OrphanDuty` | Warning | Duty | A duty that is in no role (role extensions count). | The duty is in no role. The message suggests finding the standard roles that do this job and adding the duty with a role extension. |
| `UnsecuredEntity` | Warning | Data entity | A data entity of the selected models that no privilege (in any package) has a data entity permission on. | No privilege has permissions on this data entity: only System administrator can use it in data management, OData or Excel. |
| `OverGrant` | Information | Privilege | An action menu item entry point granted Create, Update or Delete. | Action menu item `<name>` is granted `<grant>`; actions need Invoke (or Delete for delete actions) only. |

Within a severity, findings are sorted by object name.

### Example

Your model `ContosoExtensions` has a display menu item `ContosoOrderStatus` and a privilege `ContosoOrderStatusView`
that grants it with Read, Update, Create and Delete, and the privilege is in no duty. The check reports:

- Warning `OrphanPrivilege` on `ContosoOrderStatusView`: nobody gets the privilege.
- Warning `OverGrant` on `ContosoOrderStatusView`: a View privilege grants Create and Delete.
- Warning `LicenseUpgrade` on `ContosoOrderStatusView`, if the menu item's maintain license is higher than its view
  license.

The menu item itself is not reported as ungranted, because a privilege grants it. Fix it by setting the View privilege
to Read, creating a `ContosoOrderStatusMaintain` privilege for the other grants, and adding both to duties that roles
have.

## Options and settings

None. The models are picked each time.

## How it works

- Command `xpp.security.findGaps` in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts) (`findGaps`). It
  calls the server's `security` language action with `op: 'gaps'` and the picked models.
- [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)
  (`Gaps`) runs the rules above over the cached security index of all packages. Models are matched by model folder name.
- The [Pre-Deploy Checklist](Pre-Deploy-Checklist) calls the agent tool `xpp_analyze_security` with `op=gaps` on the
  project's model and fails its Security step when there is at least one Error.
- Copilot agents run the same check with `xpp_analyze_security` `op=gaps`; without `models` the tool checks your custom
  models (see [Agent Tools: Analysis](Agent-Tools-Analysis)).

## Limitations

- The `OverGrant` (display) and `LicenseUpgrade` rules rely on the naming convention: they look only at privileges whose
  name ends with `View`.
- Not checked: privileges or sub-roles added directly to a role that do not exist (Analyze License lists them under
  **Missing objects**), tables or data entities named in permissions that do not exist, and forms or services without a
  menu item.
- Duties added to standard roles are found through role extensions, but a duty that only a role in another, unselected
  model contains still counts as placed.
- Metadata only; security configured in the environment (for example roles built in the security configuration form) is
  not seen.
- Recent edits may need **Refresh Security** in the [Security View](Security-View).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `UngrantedMenuItem` on a menu item you granted | The privilege was saved after the index was built. | Click **Refresh Security** and run the check again. |
| `MissingDuty` naming a standard duty | The duty does not exist in this application version (renamed or removed). | Check the name with [Open Element](Open-Element); see [Upgrade Readiness](Upgrade-Readiness) after a version update. |
| `UnsecuredEntity` on an entity used only by batch code | No privilege grants it; at runtime only System administrator can use it in data management, OData or Excel. | Add a privilege with data entity permissions if users or integrations need it. |
| Pre-Deploy Checklist fails on Security | At least one Error finding in the model. | Run **Find Security Gaps** on the model and fix the errors. |

## Related

- [Security View](Security-View)
- [Add to Privilege](Add-to-Privilege)
- [Analyze License](Analyze-License)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Review My Changes](Review-My-Changes)
- [Segregation of Duties](Segregation-of-Duties)
