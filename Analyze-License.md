# Analyze License

**Analyze License** tells you which user license a security role, duty or privilege needs, which menu items and grants
drive that license, and where granting Read only would lower it. It works on the metadata of all packages, with no
environment, so you see the license effect of a security change before you deploy it. Visual Studio has no equivalent:
there you read the `ViewUserLicense` and `MaintainUserLicense` properties of each menu item by hand.

![License analysis of the TradeSalesClerk role](images/analyze-license.png)

## When to use it

- Before you add a duty or privilege to a role: check that the role's license does not go up.
- When a role needs a higher license than expected and you want to know exactly which menu item and grant cause it.
- When you design a role for a Team Members or Activity user and look for grants you can reduce to Read.
- To compare standard roles before you extend one (see
  [Scenario: Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)).

## Before you start

- An active D365FO configuration with its packages on disk (UDE, cloud-hosted or VHD). No sign-in or database.
- The role, duty or privilege can be in any model, standard or yours.

## The license model, as F&O Studio applies it

In D365FO the license a user needs is decided by the entry points (menu items) their roles reach and by the access they
get on them. Every menu item has two properties:

| Property | Used when the grant is |
| --- | --- |
| `ViewUserLicense` | Read only |
| `MaintainUserLicense` | anything more than Read: Update, Create, Correct, Delete or Invoke |

F&O Studio applies these rules:

1. It expands the object: a role into its sub-roles (recursively), duties and privileges, including everything that role
   extensions and duty extensions add; a duty into its privileges; a privilege into its entry points.
2. For every menu item entry point it merges the grants of all paths that reach it, and takes the license of each grant:
   Read only uses `ViewUserLicense`, any other grant uses `MaintainUserLicense`. A missing property counts as `None`.
3. **The highest license wins.** The object's license is the highest license of all its entry points.

Licenses are ranked from lowest to highest, and shown with these names:

| Metadata value | Shown as | Rank |
| --- | --- | --- |
| `None` (or not set) | None | 1 (lowest) |
| `Server` | None (server) | 2 |
| `SelfServe` | Self-serve | 3 |
| `Universal` | Team Members | 4 |
| `Activity` | Activity | 5 |
| `Enterprise` | Operations | 6 (highest) |

Only menu item entry points (display, output and action) count. Data entity permissions and table permissions of a
privilege are part of its access but do not change the license in this analysis.

### Example

A privilege `ContosoCustGroupMaintain` grants the display menu item `CustGroup` with Read, Update, Create and Delete.
Because the grant is more than Read, the privilege needs the menu item's `MaintainUserLicense`. A privilege
`ContosoCustGroupView` that grants Read only on the same menu item needs its `ViewUserLicense` instead. A role with both
privileges gets the merged grant (Read, Update, Create, Delete), so the maintain license applies.

## How to use it

### Start it

| From | How |
| --- | --- |
| [Security View](Security-View) | Right-click a role, duty or privilege > **Analyze License**, or the inline credit card button on the node. |
| [Application Explorer](Application-Explorer) or the D365FO project view | Right-click a role, duty or privilege (or an extension of one) > **Analyze License**. |
| [Element Designer](Element-Designer) | Title bar menu of a role, duty or privilege > **Analyze License**. |
| Dynamics 365 view | **Security** > **Analyze License…** |
| Command Palette | **F&O Studio: Analyze License** |

Run on an extension (for example a role extension), it analyzes the base element, which includes every extension.

Run without an element (Dynamics 365 view or Command Palette):

1. Pick **Role**, **Duty** or **Privilege**.
2. For a role, type part of a role name or label (leave it empty for the roles of your models), then pick the role.
   For a duty or privilege, pick it from the element picker.

### Read the result

The result opens in the security panel (one panel for all security results; a new result replaces the previous one).

- **Title:** `<Role|Duty|Privilege> <name>: <license>`.
- **Summary:** the number of entry points, duties and privileges reached.
- **Roles:** the roles included (the role itself and its sub-roles). Click one to analyze it.
- **Entry points by license:** how many entry points need each license, highest first.
- **What drives the license:** listed only when the license is Activity or Operations. One row per entry point that needs
  the top license (up to 60, the heading says "first 60 of N" when there are more):

| Column | Meaning |
| --- | --- |
| Menu item | The menu item; click it to open it. |
| Type | `MenuItemDisplay`, `MenuItemOutput` or `MenuItemAction`. |
| Grant | The merged grant, for example `Read,Update,Create,Delete`. |
| License | The license this grant needs. |
| View license / Maintain license | The menu item's two properties. |
| Via | Up to three paths that grant it, for example `Role X > Duty Y > Privilege Z [Read,Update]`. |

- **Read-only alternatives:** drivers granted more than Read whose view license is lower than the top license. Each line
  reads `<menu item>: <grant> needs Operations; Read only would need Team Members`. Up to 25 lines. Changing those
  grants to Read (in a separate View privilege, for example) lowers the license, provided no other driver remains.
- **Missing objects:** privileges, duties or sub-roles that are referenced but not in the metadata, with the path that
  references them (up to 20).

In the panel header, **Copy as Markdown** copies the result and **Export…** saves it as a `.md` file (default name
`license-<name>.md` in the first workspace folder).

## Options and settings

None. The analysis always uses the metadata of every package of the active configuration.

## How it works

- Command: `xpp.security.analyzeLicense` in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts) (`analyzeLicense`,
  `showLicense`); the panel is
  [src/security/securityPanel.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/securityPanel.ts).
- The extension calls the server's `security` language action with `op: 'license'`.
- [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs):
  `Expand` walks the role, duty or privilege over the cached security index; `LicenseOf` picks the view or maintain
  license per entry point; `License` ranks them, lists the drivers and computes the read-only alternatives.
- The same analysis is available to Copilot as the agent tool `xpp_analyze_security` with `op=license`
  (see [Agent Tools: Analysis](Agent-Tools-Analysis)). The **F&O Security & License** and **F&O Role Designer** agents
  use it.

## Limitations

- The result comes from metadata. It does not read user role assignments or license usage in an environment, and it is
  not a licensing statement: check Microsoft's licensing guide for contract decisions.
- Only menu item entry points decide the license. Data entity and table permissions, and entry points of other types,
  are not counted.
- The drivers list and read-only alternatives are shown only for Activity and Operations licenses.
- Changes to security files may need **Refresh Security** in the [Security View](Security-View) before the analysis sees
  them.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "... have no license of their own. Analyze a role, duty or privilege." | The command was run on another element type. | Run it on a role, duty or privilege, or use [Who Can Access](Who-Can-Access) for menu items, forms and tables. |
| "Role '<name>' not found." (or Duty, Privilege) | The name is not in the metadata, or the index is stale. | Check the name; click **Refresh Security**. |
| License shows `None` for a role with access | Its entry points are not menu items, or the menu items have no license properties. | Check **Entry points by license** and the menu items' properties. |
| **Missing objects** lists entries | A role or duty refers to a privilege, duty or sub-role that is not installed. | Fix the reference; [Find Security Gaps](Find-Security-Gaps) reports missing duties and privileges in your models. |
| The license did not change after you edited a privilege | Cached index. | Click **Refresh Security** in the Security view and run the analysis again. |

## Related

- [Security View](Security-View)
- [Who Can Access](Who-Can-Access)
- [Security Report](Security-Report)
- [Find Security Gaps](Find-Security-Gaps)
- [Add to Privilege](Add-to-Privilege)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [Scenario: Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)
