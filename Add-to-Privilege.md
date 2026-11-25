# Add to Privilege

Add to Privilege puts a menu item into a security privilege of your model, as an entry point with the access you
choose. You can create a new View or Maintain privilege for it in the same step. Every new menu item needs this before
users without the System administrator role can open it. In Visual Studio you open or create the privilege and drag
the menu item onto its Entry Points node, then set the Grant properties.

## When to use it

- You created a display, output or action menu item and users must get access to it.
- You follow the usual pattern of one `View` privilege (read access) and one `Maintain` privilege (full access) per
  menu item.
- You want to add a menu item to a privilege that already exists in your model.

## Before you start

- The menu item exists (in any model, standard or yours).
- The privilege must be in one of your models. Standard privileges cannot be changed; to change access to standard
  objects, create your own privilege, or a role or duty extension.
- The new privilege is created in your project's model, or a model you pick.

## How to use it

1. Start the command:
   - Right-click a menu item in **Application Explorer** or the **D365FO Project** view and choose
     **Add to Privilege…**.
   - Right-click the root node of a menu item in the [Element Designer](Element-Designer) and choose
     **Add to Privilege…**.
   - Run **F&O Studio: Add to Privilege…** from the Command Palette, type part of the menu item's name (at least 3
     characters) and pick it.
2. Choose where it goes:
   - **New privilege…**
   - **Existing privilege of your models…**
3. For a new privilege:
   1. Pick the kind: **View** or **Maintain**.
   2. Confirm or change the name. The default is the menu item's name followed by the kind, for example
      `ContosoOrderStatusView` or `ContosoOrderStatusMaintain`. Names use letters, digits and `_`, starting with a
      letter.
   3. If a privilege with that name already exists in your models, the menu item is added to it. If it exists in a
      standard model, the command stops.
4. For an existing privilege:
   1. Type part of its name (at least 3 characters).
   2. Pick it from the privileges of your models that match. Standard privileges are not listed.
5. Choose the access the privilege grants. The list is **Read**, **Update**, **Create**, **Correct**, **Delete** and
   **Invoke**; you can pick several. The defaults:

   | Menu item | Privilege name | Preselected |
   |---|---|---|
   | Display | ends with `Maintain` | Read, Update, Create, Delete |
   | Display | anything else | Read |
   | Output or action | any | Invoke |

6. F&O Studio creates or updates the privilege and adds it to the active project. A message confirms, for example
   `Display Menu Items ContosoOrderStatus is in privilege ContosoOrderStatusMaintain (Read,Update,Create,Delete).`
7. Click **Open Privilege** to open it in the [Element Designer](Element-Designer).

## What is written

The privilege gets one entry point:

| Property | Value |
|---|---|
| Name | The menu item's name |
| Object Type | `MenuItemDisplay`, `MenuItemOutput` or `MenuItemAction` |
| Object Name | The menu item's name |
| Grant | The access you picked |

If the privilege already has an entry point with that name, it is updated with the new grant instead of being added
twice.

A new privilege contains only this entry point. Set its label and description in the Element Designer.

## After adding the privilege

A privilege gives access only when it reaches a user through a duty or a role. Add the new privilege to a duty or role
of your model (or to an extension of a standard duty or role). Then check the result:

- [Security View](Security-View) shows roles, duties and privileges of your models.
- [Who Can Access](Who-Can-Access) shows the privileges, duties and roles that reach the menu item.
- [Find Security Gaps](Find-Security-Gaps) reports menu items that no privilege grants.
- [Analyze License](Analyze-License) shows the license the new access needs.

## Options and settings

There are no settings. The model is the active project's model; without a project you pick one of your models.

## How it works

1. [src/productivity/addToPrivilege.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/addToPrivilege.ts)
   gets the menu item from the tree node or a picker and asks the questions.
2. It looks up privileges with the bridge action `find_object` (exact match for a new name, partial match for an
   existing one) and keeps only privileges of your models.
3. It sends `create_object` (new privilege, type `AxSecurityPrivilege`, with the entry point) or `update_object`
   (existing privilege, entry point added or updated) to the metadata server, which saves the privilege through the
   metadata API ([MetaModelBridge.Security.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.Security.cs)).
4. It calls `add_to_project` when a project is active and refreshes the trees.

You can get the same result with [Drag and Drop](Drag-and-Drop): drop a menu item onto a privilege of your model.

## Limitations

- Menu items only. Service operations and other entry point types are not handled by this command.
- It does not add the privilege to a duty or a role.
- It does not change standard privileges.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Only menu items can be added to a privilege.` | The element is not a menu item. | Run it on a display, output or action menu item. |
| `Privilege <name> exists in <model>, which is not one of your models.` | The name of the new privilege is taken by a standard privilege. | Choose another name, for example with your prefix. |
| `None of your models has a privilege matching '<text>'.` | No privilege of your models matches. | Create a new privilege instead, or check the name. |
| Users still cannot open the menu item | The privilege is not in a duty or role assigned to them. | Add it to a duty or role, deploy, and assign the role. |

## Related

- [Security View](Security-View)
- [Who Can Access](Who-Can-Access)
- [Find Security Gaps](Find-Security-Gaps)
- [Analyze License](Analyze-License)
- [Element Designer](Element-Designer)
- [Drag and Drop](Drag-and-Drop)
- [New Element](New-Element)
- [Scenario: Design a Security Role and Reduce License Cost](Scenario-Design-a-Security-Role-and-Reduce-License-Cost)
