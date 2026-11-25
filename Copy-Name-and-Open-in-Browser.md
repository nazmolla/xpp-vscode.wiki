# Copy Name and Open in Browser

Small commands that save typing and switching windows. **Copy Name** and **Copy X++ Reference** put an element's name, or the X++ that names it (`tableStr(CustTable)`, `fieldStr(CustTable, AccountNum)`), on the clipboard. **Open in Browser** opens a menu item, form or class in the Finance and Operations web client, and **Open Table Browser** opens a table in the table browser, like Visual Studio's startup object and its *Open table browser* command.

## When to use it

- You write X++ and need an element or field name spelled exactly: copy it from the tree or the designer.
- You write `tableStr`, `formStr`, `fieldStr` or `formControlStr` calls and want them right the first time.
- You changed a form or a class and want to try it in the web client without typing a URL.
- You want to look at a table's rows in the web client's table browser.

## Before you start

- Copy commands: nothing beyond the metadata on this machine.
- Open in Browser and Open Table Browser: the web client URL of your environment. F&O Studio takes it from the active configuration when it has one; otherwise from the setting `xpp.financeAndOperationsUrl`, and if that is empty it asks once and saves your answer.
- **Open in Browser** on a form needs the cross-reference database, to find the display menu item that opens the form.
- To see your latest changes in the browser, build and deploy them first ([Build Project and Model](Build-Project-and-Model), [Deploy to Environment](Deploy-to-Environment)).

## Copy Name

1. Right-click an element in the [Application Explorer](Application-Explorer) or the [D365FO Project](D365FO-Projects) view, or a node in the [Element Designer](Element-Designer).
2. Choose **Copy Name**.
3. The name is on the clipboard; the status bar shows *Copied <name>* for a few seconds.

In the designer, **Copy Name** copies the name of the right-clicked node: a field (`AccountNum`), a method (`validateWrite`), a data source, a control. It is not offered on folder nodes and event nodes.

## Copy X++ Reference

1. Right-click an element (or a designer node) and choose **Copy X++ Reference**.
2. The X++ expression is on the clipboard; the status bar shows *Copied <expression>*.

### Elements

| Element type | Copied |
|---|---|
| Table, view, data entity | `tableStr(CustTable)` |
| Class | `classStr(SalesFormLetter)` |
| Form | `formStr(CustTable)` |
| Base enum | `enumStr(SalesStatus)` |
| Extended data type | `extendedTypeStr(CustGroupId)` |
| Query | `queryStr(<Name>)` |
| Display, action, output menu item | `menuItemDisplayStr(CustTable)`, `menuItemActionStr(<Name>)`, `menuItemOutputStr(<Name>)` |
| Configuration key, license code | `configurationKeyStr(<Name>)`, `licenseCodeStr(<Name>)` |
| Menu, tile | `menuStr(<Name>)`, `tileStr(<Name>)` |
| Workflow approval, task, type | `workflowApprovalStr(<Name>)`, `workflowTaskStr(<Name>)`, `workflowTypeStr(<Name>)` |

In the Application Explorer and the project view, the command is shown for the element types in this table. In the designer of an **extension**, the root node copies the reference of the element it extends: the designer of `CustTable.ContosoExtensions` (table extension) copies `tableStr(CustTable)`.

### Designer nodes

On nodes inside an element (the [Element Designer](Element-Designer)), **Copy X++ Reference** copies the intrinsic for that member:

| Node | Copied |
|---|---|
| Field of a table, view, data entity or map | `fieldStr(CustTable, AccountNum)` |
| Index of a table, view, data entity or map | `indexStr(CustTable, AccountIdx)` |
| Value of a base enum | `SalesStatus::Invoiced` |
| Data source of a form | `formDataSourceStr(CustTable, CustTable)` |
| Field of a form data source | `formDataFieldStr(CustTable, CustTable, AccountNum)` |
| Control of a form | `formControlStr(CustTable, <Control>)` |

In an extension's designer, these use the base element's name, so a field of `CustTable.ContosoExtensions` copies `fieldStr(CustTable, <Field>)`.

Paste the result into code, for example:

```xpp
FormDataSource ds = _formRun.dataSource(formDataSourceStr(CustTable, CustTable));
str fieldName = fieldStr(CustTable, AccountNum);
```

## Open in Browser

**Open in Browser** opens an element in the web client of the active environment, in your default browser.

| Element | URL opened (after the web client address) |
|---|---|
| Display menu item | `/?mi=<Name>` |
| Output menu item | `/?mi=output:<Name>` |
| Action menu item | `/?mi=action:<Name>` |
| Class | `/?mi=SysClassRunner&cls=<Name>` (the class runner, as Visual Studio's startup object does) |
| Form | The display menu item that opens it (see below) |

Steps:

1. Right-click a menu item, class or form in the Application Explorer, the project view or the designer root, and choose **Open in Browser**.
2. For a **form**, F&O Studio looks in the cross-reference database for display menu items that open it. One is used directly; with several, you pick one (**Display menu items that open <form>**). With none: *No display menu item opens <form>. Create one, then open it in the browser.*
3. The browser opens the URL, for example `https://yourenv.operations.dynamics.com/?mi=CustTable`.

To add a company to the URL (`&cmp=USMF`) or open another page, edit the URL in the browser.

From the Command Palette or the Dynamics 365 view (**View and run** > **Open in Browser…**) there is no element to open; you get *Right-click a form, menu item, class or table in Application Explorer and choose Open in Browser.*

## Open Table Browser

**Open Table Browser** opens a table in the web client's table browser: `/?mi=SysTableBrowser&tableName=<Name>`.

- Right-click a table (Application Explorer, project view or designer root) and choose **Open Table Browser**.
- From the Command Palette or the Dynamics 365 view (**View and run** > **Open Table Browser…**), enter the table name in **Open table browser**.

On tables, **Open Table Browser** replaces **Open in Browser**.

To look at rows inside VS Code instead, with enum names and a company filter, use [Browse Table Data](Browse-Table-Data).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.financeAndOperationsUrl` | empty | Web client URL (for example `https://yourenv.operations.dynamics.com`) for Open in Browser and Open Table Browser, used when the selected environment's configuration has none. Filled in the user settings the first time F&O Studio asks for it. |

## How it works

- **Copy Name** and **Copy X++ Reference** are registered in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts) and write to the clipboard through `vscode.env.clipboard`. The expressions come from `intrinsicReference` in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts); the designer computes them for each node and passes them with the right-click context.
- **Open in Browser** and **Open Table Browser**: `openInBrowser` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts). The web client address is:
  1. the web client URL of the active configuration, unless you selected a unified environment whose metadata is not on this machine (its configuration would name another environment's web client);
  2. else `xpp.financeAndOperationsUrl`;
  3. else a prompt (**Finance and operations URL**, an `https` URL), saved to `xpp.financeAndOperationsUrl` in your user settings.
- For a form, the display menu item is found with the bridge action `where_used` on the form (cross-reference database), keeping references from display menu items.
- The URL is opened with `vscode.env.openExternal`, so your default browser and its sign-in are used.

## Limitations

- Open in Browser does not add a company (`cmp`) or other parameters.
- Classes open through `SysClassRunner`, which starts the class through its `main` method; a class without one does not run.
- Forms need a display menu item that references them and an up-to-date cross-reference database.
- Elements you changed run in the browser only after they are built and deployed to that environment.
- Copy X++ Reference has no intrinsic for some element types (for example security privileges and duties, and extension elements in the trees); the command is not shown for them.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *No display menu item opens <form>. Create one, then open it in the browser.* | No display menu item references the form, or the cross-reference database is out of date | Create a menu item, or build with cross references (`xpp.build.crossReference`) |
| The browser opens another environment | `xpp.financeAndOperationsUrl` points elsewhere, or the configuration's web client is another environment | Fix the setting; [Select Environment](Select-Environment) |
| *<type> can't be opened in the browser.* | The element type has no web client URL | Use a menu item that opens it |
| **Copy X++ Reference** is missing | The element type has no naming intrinsic | Use **Copy Name** |
| The page says the menu item does not exist | It is not deployed to that environment yet | Build and deploy |

## Related

- [Application Explorer](Application-Explorer)
- [Element Designer](Element-Designer)
- [Browse Table Data](Browse-Table-Data)
- [Event Handlers](Event-Handlers)
- [Deploy to Environment](Deploy-to-Environment)
- [Verify Changes in the Running App](Verify-Changes-in-Running-App)
- [Settings Reference](Settings-Reference)
