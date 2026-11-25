# Who Can Access

**Who Can Access** lists the privileges, duties and roles that reach a menu item, form, table or data entity, with the
grant each privilege gives. It answers "which roles can open this?" from the metadata of all packages, before you
deploy. In Visual Studio you would search the privileges for the menu item by hand and then walk up to their duties and
roles.

![Who Can Access the CustGroup menu item](images/who-can-access.png)

## When to use it

- You added a menu item and want to check which roles reach it (or that none does yet).
- A user cannot open a form and you want to know which roles would give them access.
- You plan to change a standard privilege through an extension and want to know which roles it affects.
- You need to know which roles can read or change a table or data entity directly.

## Before you start

- An active D365FO configuration with its packages on disk (UDE, cloud-hosted or VHD). No sign-in or database.
- The element can be standard or yours.

## How to use it

### Start it

| From | How |
| --- | --- |
| [Application Explorer](Application-Explorer) or the D365FO project view | Right-click a menu item, form, table or data entity (or an extension of one) > **Who Can Access**. |
| [Element Designer](Element-Designer) | Title bar menu of a menu item, form, table or data entity > **Who Can Access**. |
| [Security View](Security-View) | Right-click an entry point, data entity or table under a privilege > **Who Can Access**, or its inline person button. |
| Dynamics 365 view | **Security** > **Who Can Access…** |
| Command Palette | **F&O Studio: Who Can Access** |

From the Dynamics 365 view or the Command Palette, an element picker opens, limited to display, output and action menu
items, forms, tables and data entities. Run on an extension (for example a table extension), it analyzes the base
element.

### What is searched for each element type

| Element | Access found through |
| --- | --- |
| Menu item (display, output, action) | Privileges with that menu item as an entry point. |
| Form | Privileges with an entry point on any menu item that opens the form. |
| Table | Privileges with a table permission on it, plus privileges with an entry point on a menu item that opens a form with the table as a data source. |
| Data entity | Privileges with a data entity permission on it. |

For each privilege found, F&O Studio lists the duties that contain it and the roles that get it: roles that have the
privilege directly, roles that have one of those duties, and, going up, every role that has one of those roles as a
sub-role. Role and duty extensions are included.

### Read the result

The result opens in the security panel:

- **Title:** `Who can access <type> <name>`.
- **Summary:** `N privilege(s) grant access, in M role(s).`
- **Menu items:** the menu items considered (for a form or table, every menu item that opens it), with type, view license
  and maintain license. Click a name to open it.
- **Privileges:**

| Column | Meaning |
| --- | --- |
| Privilege | Click to open it in the designer. |
| Model | The privilege's model. |
| Grant | What the privilege grants: `<menu item>: Read,Update,...` for entry points, `table: <grant>` for table permissions, `entity: <grant>` for data entity permissions. |
| Duties | The duties that contain the privilege; click one to open it. |
| Roles | The roles that get it; click one to run [Analyze License](Analyze-License) on it. |

- **Through forms** (tables only): the forms that have the table as a data source, up to 200. Click one to open it.

When no privilege grants access, the panel says: "No privilege grants access. Use Add to Privilege on its menu item."
See [Add to Privilege](Add-to-Privilege).

**Copy as Markdown** and **Export…** in the panel header copy or save the result (default file name
`access-<name>.md`).

### Example

Who Can Access on the table `CustGroup` lists the menu items that open forms with `CustGroup` as a data source (such as
the `CustGroup` display menu item), the privileges that grant those menu items or have a table permission on
`CustGroup`, and the roles that reach them. Click a role to see what license it needs.

## Options and settings

None.

## How it works

- Command `xpp.security.whoCanAccess` in
  [src/security/index.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/index.ts) (`whoCanAccess`); the
  supported types are `AccessTypes` in
  [src/security/securityView.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/security/securityView.ts).
- The extension calls the server's `security` language action with `op: 'access'`.
- [server/Ported/Tools/SecurityAnalysis.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/SecurityAnalysis.cs)
  (`WhoCanAccess`) searches the cached security index: the privileges' entry points, data entity permissions
  (`DataEntityPermissions`) and table permissions (`DirectAccessPermissions`); reverse maps give the duties and roles,
  and parent roles are added through sub-roles.
- For tables, `FormsUsingTable` scans the `DataSources` of every form once and caches the table-to-forms map until form
  folders change.
- A display menu item without an `ObjectType` is treated as opening a form.
- Copilot uses the same analysis through `xpp_analyze_security` with `op=access`
  (see [Agent Tools: Analysis](Agent-Tools-Analysis)).

## Limitations

- Metadata only: it does not tell you which users have the roles. The **F&O Security & License** agent can read role
  assignments from a live environment (see [Copilot Agents](Copilot-Agents)).
- Access to a table through forms is found from form data sources only. Access through code, other forms' data methods or
  queries is not traced.
- Forms are reached only through menu items whose object is the form; a form opened from code or through another form is
  not listed.
- Grants of the system administrator role, which reaches everything at runtime, are not modelled.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Who Can Access works on menu items, forms, tables and data entities." | Run on another element type. | Run it on one of these types; for roles, duties and privileges use [Analyze License](Analyze-License). |
| "No privilege grants access." for a new menu item | No privilege has it as an entry point. | Use [Add to Privilege](Add-to-Privilege), then put the privilege in a duty or role. |
| A privilege you just created is missing | Cached security index. | Click **Refresh Security** in the [Security View](Security-View) and run it again. |
| A table shows no roles but users can see its data | The table is reached through a form not opened by a menu item, through code, or through a data entity. | Run it on the data entity or the form's menu item. |

## Related

- [Analyze License](Analyze-License)
- [Security View](Security-View)
- [Add to Privilege](Add-to-Privilege)
- [Find Security Gaps](Find-Security-Gaps)
- [Find All References](Find-All-References)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
