# Security View

The **Security** view lists the security roles of your models and the standard roles your models extend, each with the user license it needs. You expand a role down to its sub-roles, duties, privileges and finally the entry points, data entities and tables it grants, with the grant and the license of each entry point. It replaces the round trip through the Application Explorer's Security nodes in Visual Studio, where a role's license and its effective access are not shown at all.

![Security view with your roles and their licenses](images/security-view.png)

## When to use it

- You changed a role, duty or privilege and want to see what a role now grants and which license it needs.
- You want to know which duties and privileges a role extension of your model adds to a standard role.
- You look for a standard role by name or label (for example every role with "clerk" in its label) to reuse it.
- You start one of the other security analyses from a role, duty, privilege or entry point:
  [Analyze License](Analyze-License), [Who Can Access](Who-Can-Access),
  [Segregation of Duties](Segregation-of-Duties) and the [Security Report](Security-Report).

## Before you start

- An active D365FO configuration (see [Select Environment](Select-Environment)). The view reads the metadata of every
  package of that configuration on disk. It works the same on unified developer environments (UDE), cloud-hosted
  environments and VHDs.
- No sign-in, no database and no deployed environment are needed. The view shows what the installed code says, not which
  users have which roles.
- "Your models" are the models in the custom metadata folder of the active configuration (the folder new elements are
  saved to).

## How to use it

### Open the view

The **Security** view is in the F&O Studio side bar, below **D365FO Project**. It starts collapsed: click its title to
expand it. The view has two groups:

| Group | What it lists |
| --- | --- |
| **Your roles** | Roles that belong to one of your models, plus standard roles that one of your models extends with a role extension. Each role shows its user license. Up to 500 roles. |
| **All roles** | Every role in every package, by name. Up to 2,000 roles; use the filter to narrow the list. No license is computed here, to keep the list fast. |

Nothing loads until you expand a group. The first expand reads the security metadata of all packages, which can take up
to a minute (the group's tooltip says so). After that the data is cached and later expands are fast.

### Read a role

Each role node shows:

- the role name, with a shield icon;
- in **Your roles**, its license (`Team Members`, `Activity`, `Operations`, `Self-serve`, `None`...) and `ext` when one
  of your models extends it. The shield is coloured by license: orange for Operations, yellow for Activity, green for
  Team Members;
- a tooltip with the label, the name and type, the model, the license and "Extended by your models" when that applies.

If your models have no roles and extend none, **Your roles** shows "Your models have no roles and extend none."

### Expand down to the grants

Expanding a node shows one level of the hierarchy:

| Node | Children |
| --- | --- |
| Role | Sub-roles (description `sub-role`), then duties, then privileges added directly to the role. Items added by a role extension say `(added by <extension name>)`. |
| Duty | Its privileges, including privileges added by duty extensions. |
| Privilege | Its entry points (menu items, with the grant and the license that grant needs, for example `Read,Update - Operations`), its data entity permissions and its table permissions (with the grant). |

Duties and privileges show their label when it differs from the name. A node with no children shows "Empty".

Entry points (menu items), data entities and tables are leaves. Clicking one opens it the way the
[Application Explorer](Application-Explorer) does.

### Filter the roles

1. Click **Filter Roles…** (the filter icon in the view's title bar).
2. Type part of a role name or label and press Enter.

The filter applies to **All roles**: the group opens by itself, its description says `matching '<text>'` and the view's
description shows `filter: <text>`. Labels are matched in en-US. To remove the filter, click **Clear Role Filter** (the
filled filter icon that replaces the filter button while a filter is set).

### Actions in the view

Title bar of the view:

| Button | Command |
| --- | --- |
| Filter icon | **Filter Roles…** / **Clear Role Filter** |
| Checklist icon | **Find Security Gaps** ([Find Security Gaps](Find-Security-Gaps)) |
| Law icon | **Check Segregation of Duties** ([Segregation of Duties](Segregation-of-Duties)) |
| File icon | **Security Report…** ([Security Report](Security-Report)) |
| Refresh icon | **Refresh Security** |
| `...` menu | **Edit Segregation of Duties Rules** |

Right-click menu of a node:

| Node | Commands |
| --- | --- |
| Role | **Open Designer**, **Analyze License**, **Check Segregation of Duties**, **Security Report…** |
| Duty, privilege | **Open Designer**, **Analyze License** |
| Menu item, data entity, table | **Open Designer**, **Who Can Access** |

**Analyze License** (on roles, duties and privileges) and **Who Can Access** (on entry points, data entities and tables)
are also inline buttons that appear when you hover the node.

The view allows multi-select (Ctrl+click). When you select several roles and run **Security Report…** on one of them,
the report covers all selected roles (see [Security Report](Security-Report)).

### Refresh

The cache is rebuilt automatically when security, menu item or data entity files are added to or removed from a
package. Editing an existing file does not always change what the cache checks, so after you change a role, duty or
privilege, click **Refresh Security** to reread the metadata. Refresh also clears the expanded nodes.

## Options and settings

The view has no settings of its own. [Segregation of Duties](Segregation-of-Duties) uses `xpp.security.sodRulesFile`.

## How it works

- The view is
  [src/security/securityView.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/securityView.ts)
  (`SecurityTreeProvider`); the commands are registered in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts).
- Every request goes to the F&O Studio server's `security` language action with an `op`: `roles` (the two groups, with
  `customOnly` and `withLicense` for **Your roles**), `children` (one level below a node) and `refresh`.
- On the server,
  [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)
  builds one index from the XML files of every package: `AxSecurityRole`, `AxSecurityRoleExtension`, `AxSecurityDuty`,
  `AxSecurityDutyExtension`, `AxSecurityPrivilege`, the three menu item types and the data entity names. Role and duty
  extensions are merged into their base role or duty, and the index remembers which extension added what.
- The index is cached in the server process. Its cache key is the number of these folders and their last write times;
  **Refresh Security** forces a rebuild.
- The license of each role is computed as described in [Analyze License](Analyze-License).
- Labels are resolved from the en-US label files.
- Clicking an entry point, data entity or table uses the same open command as the Application Explorer.

## Limitations

- The view reads metadata only. It does not show users, user role assignments or anything from a running environment.
  Ask the **F&O Security & License** agent for live data (see [Copilot Agents](Copilot-Agents)).
- **All roles** stops at 2,000 roles and **Your roles** at 500.
- Role licenses are shown only in **Your roles**. For any other role, run [Analyze License](Analyze-License) on it.
- Labels are shown in en-US.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Expanding a group takes a long time | The first load reads the security metadata of all packages. | Wait; the next expands use the cache. |
| A change to a role does not show | The cache did not notice an edit of an existing file. | Click **Refresh Security**. |
| "Your models have no roles and extend none." | No role and no role extension is in a model of the custom metadata folder. | Expected; use **All roles** to browse standard roles. |
| "No roles match '<text>'." | The filter matches no role name or en-US label. | Change or clear the filter. |
| A node shows an error message | The server request failed (for example the server is not running). | Expand the node again; the failed result is not cached. Check the F&O Studio output. |

## Related

- [Analyze License](Analyze-License)
- [Who Can Access](Who-Can-Access)
- [Find Security Gaps](Find-Security-Gaps)
- [Segregation of Duties](Segregation-of-Duties)
- [Security Report](Security-Report)
- [Add to Privilege](Add-to-Privilege)
- [Element Designer](Element-Designer)
- [Scenario: Design a security role and reduce license cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)
