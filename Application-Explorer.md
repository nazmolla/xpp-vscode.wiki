# Application Explorer

The **Application Explorer** lists every element of every model in the active D365FO configuration, standard and your own, grouped the way Visual Studio's Application Explorer groups them. It is the starting point for browsing standard code, opening designers, creating extensions and running most element commands from the right-click menu. It has the same two layouts as Visual Studio: the **classic view** (elements by type across all models) and the **model view** (elements by model).

![Application Explorer in the classic view, filtered on CustGroup](images/aot.png)

## When to use it

- Browse what exists: all tables of a module, all extensions of a form, all security privileges of a model.
- Find an element when you know part of its name (filter), then open its designer or code.
- Start an action on an element: create an extension or a Chain of Command class, find references, view the ERD, browse table data, compare, copy its name.
- Look at one model only (model view), for example your own model, to see what it contains.
- Run model-level actions: update a model's parameters, view its dependencies, run upgrade readiness.

If you already know the element name, [Open Element](Open-Element) (`Ctrl+Alt+O`) is faster.

## Before you start

- F&O Studio needs D365FO metadata on this machine: a unified developer environment (UDE) that you connected with [Connect to Environment](Connect-to-Environment), or a cloud-hosted / VHD environment ([Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments)).
- Without metadata the view shows *No D365FO metadata found on this machine.* with a **Connect to Environment** link.
- A D365FO project is **not** required. The Application Explorer works without one. Commands that add elements to a project (Add to Project, Create Extension, Duplicate…) use the project when one is open ([D365FO Projects](D365FO-Projects)).

## Where to find it

Open the **F&O Studio** icon in the activity bar. The side bar has four views: **Application Explorer**, **D365FO Project**, **Security** (collapsed) and **Dynamics 365**. The Application Explorer is the first one.

The title bar of the view has these buttons:

| Button | Command | What it does |
|---|---|---|
| Filter | **Filter Application Explorer…** | Asks for part of an element name and filters the tree. Shown when no filter is active. |
| Clear filter | **Clear Filter** | Removes the filter. Shown instead of Filter while a filter is active. |
| Model view | **Switch to Model View (Elements by Model)** | Switches to the model view. Shown in the classic view. |
| Classic view | **Switch to Classic View (Elements by Type)** | Switches back. Shown in the model view. |
| Open element | **Open Element…** | Opens the [Open Element](Open-Element) picker. |
| Search code | **Search Code in All Packages** | See [Search Code](Search-Code). |
| Build | **Build Model** | See [Build Project and Model](Build-Project-and-Model). |
| Refresh | **Refresh Application Explorer** | Reads the models and element lists from disk again. |
| Collapse all | (VS Code) | Collapses the whole tree. |

The view's description, next to its title, shows the current layout and filter, for example `Classic view · filter: CustGroup`.

## Classic view and model view

### Classic view (elements by type)

The classic view is Visual Studio's default layout. The top level is a list of categories. Each category holds element types, and each type lists the elements of **all** models:

```
Data Types
  Base Enums
  Base Enum Extensions
  Extended Data Types
  Extended Data Type Extensions
Data Model
  Tables
    CustGroup            Application Suite
    CustTable            Application Suite
    ...
  Table Extensions
    CustTable.ContosoExtensions   Contoso Extensions
Code
  Classes
  Macros
User Interface
  Forms
  ...
```

Next to each element, the description shows the display names of the models that contain it. An element that exists in two models (for example a custom model that holds a copy) shows both.

### Model view (elements by model)

The model view lists the models first, by display name, then the same categories and types inside each model. Only categories and types that the model has are shown.

![Application Explorer in the model view](images/aot-model-view.png)

- Your own (custom) models come first, with a package icon. Standard models have a library icon.
- When the display name differs from the model name, the model name is shown next to it. For example the model `Foundation` is listed as **Application Suite** with `Foundation` as its description.
- The tooltip of a model shows its display name, model name, package, folder and whether it is a custom model.

### Categories and element types

The categories and their element types follow Visual Studio's order:

| Category | Element types |
|---|---|
| Data Types | Base Enums, Base Enum Extensions, Extended Data Types, Extended Data Type Extensions |
| Data Model | Tables, Table Extensions, Views, View Extensions, Queries, Query Extensions, Data Entities, Data Entity Extensions, Composite Data Entities, Aggregate Data Entities, Maps, Map Extensions, Table Collections |
| Code | Classes, Macros |
| User Interface | Forms, Form Extensions, Tiles, Tile Extensions, Menus, Menu Extensions, Display / Action / Output Menu Items and their extensions, Form Parts, Info Parts, Cues, Cue Groups |
| AI | Skills |
| Analytics | Aggregate Dimensions, Aggregate Measurements, KPIs, Calculated Measure Templates, Calculated Measure Templates (Other Period) |
| Reports | Reports, Report Embedded Images, Report Data Sources, Report Layout Templates, and the list, matrix, pie/doughnut chart, table and XY chart style templates |
| Business Process and Workflow | Workflow Categories, Workflow Approvals and extensions, Workflow Tasks and extensions, Workflow Automated Tasks, Workflow Types and extensions, and the due date calculation, hierarchy, participant and queue assignment providers |
| Label Files | Label Files |
| Resources | Resources |
| Configuration | Configuration Keys, Configuration Key Groups, License Codes |
| Security | Security Roles and extensions, Security Duties and extensions, Security Privileges, Security Policies, Direct Access Permissions |
| References | References |
| Services | Services, Service Groups |

A category that holds only its own type (Label Files, Resources, References) is shown as that type directly, as in Visual Studio. Element type folders that F&O Studio does not know yet still appear, under a category named **Other**.

## How to use it

### Open an element

Click an element:

- A **class** opens in the [X++ Code View](XPP-Code-View).
- A **label file** opens in the [Label Editor](Label-Editor).
- Any other element opens in the [Element Designer](Element-Designer).

This matches Visual Studio, where classes open in the code editor and other elements in their designer. Elements with code (tables, forms, views, data entities, queries, maps) also have an inline **View Code** button.

### Filter the tree

1. Click the filter button, or run **F&O Studio: Filter Application Explorer…**.
2. Type part of an element name, for example `CustGroup`, and press Enter.
3. The tree shows only categories, types (and, in the model view, models) with at least one matching element, expanded.

Details:

- The match is a case-insensitive "contains" match on the element name. `custgroup` finds `CustGroup`, `CustGroupCategory` and `CredManCreditLimitCustGroupLine`.
- Each type node lists at most 2,000 matching elements; the rest are summarized as *N more… refine the filter*.
- The filter applies to both views. Switching views keeps it.
- **Clear Filter** shows everything again. An empty filter also clears it.

### Locate an element

**Locate in Application Explorer** selects an element in the tree, like Visual Studio's command of the same name. It is on:

- the right-click menu of an element in the D365FO Project view;
- the right-click menu of the root node in the [Element Designer](Element-Designer);
- the right-click menu of an X++ code view editor.

If a filter would hide the element, the filter is cleared first. If the element is not found you get *<name> is not in the Application Explorer.*

### Select several elements

The tree supports multi-select (`Ctrl`+click, `Shift`+click). Multi-selection is used for drag and drop into the project view; see [Drag and Drop](Drag-and-Drop).

## Right-click actions on elements

![Context menu of table CustGroup](images/aot-context-menu.png)

What the menu offers depends on the element type and on whether the element belongs to one of your models. The same actions (except **Add to Project**) are on the element nodes of the [D365FO Project](D365FO-Projects) view.

### Open and navigate

| Action | Shown for | Details |
|---|---|---|
| **Open Designer** | All elements | [Element Designer](Element-Designer) |
| **View Code** | Classes, tables, forms, views, data entities, queries, maps | [X++ Code View](XPP-Code-View) |
| **Open Form Layout…** | Forms | [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions) |
| **Open Report Designer** | Reports | [Report Designer](Report-Designer) |
| **Go to Base Object** | Extension elements (table, form, enum, EDT, data entity, view, map, menu, query, duty, role, menu item, tile and workflow extensions) | Opens the extended element, taken from the extension name: `CustTable.ContosoExtensions` opens `CustTable` |
| **Open to the Side** | All elements | Opens the designer (or, for a class, the code) in the editor group beside the current one |

### Project and model

| Action | Shown for | Details |
|---|---|---|
| **Add to Project** | All elements (inline button on your own elements) | Adds the element to the open project. See below. |
| **Duplicate…** | All elements | Copies the element under a new name into your model. See below. |
| **Update Model Parameters…** | Model nodes of your own models | [Models and Model Dependencies](Models-and-Model-Dependencies) |
| **View Model Dependencies…** | All model nodes | [Models and Model Dependencies](Models-and-Model-Dependencies) |

### Extend

| Action | Shown for | Details |
|---|---|---|
| **Create Extension** | Tables, forms, enums, EDTs, data entities, security duties, security roles | [Create Extension](Create-Extension) |
| **Create Code Extension** | Classes, tables, forms, data entities, views, maps | [Create Code Extension](Create-Code-Extension) |
| **Add to Privilege…** | Display, action and output menu items | [Add to Privilege](Add-to-Privilege) |

### References and analysis

| Action | Shown for | Details |
|---|---|---|
| **Find References** | Element types indexed by the cross-reference database (classes, tables, forms, enums, EDTs, views, queries, data entities, maps, menus, menu items, table and enum extensions, reports, roles, duties, privileges, tiles, configuration keys) | [Find All References](Find-All-References) |
| **View References**, **View Dependencies** | Same types | [Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams) |
| **View Hierarchy** | Classes, tables | [Hierarchy and Reference Diagrams](Hierarchy-and-Reference-Diagrams) |
| **View Entity Relationship Diagram (ERD)** | Tables | [Entity Relationship Diagram](Entity-Relationship-Diagram) |
| **Browse Table Data** | Tables | [Browse Table Data](Browse-Table-Data) |
| **Find Similar Standard Implementations** | All elements | [Find Similar Implementations](Find-Similar-Implementations) |
| **Analyze Performance** | Classes, tables, forms, data entities | [Analyze Performance](Analyze-Performance) |
| **Who Can Access** | Menu items, forms, tables, data entities | [Who Can Access](Who-Can-Access) |
| **Analyze License** | Roles, duties, privileges | [Analyze License](Analyze-License) |
| **Check Segregation of Duties** | Roles | [Segregation of Duties](Segregation-of-Duties) |
| **Telemetry Queries (Application Insights KQL)** | Forms | [Telemetry Queries](Telemetry-Queries) |
| **Show Extensions and Handlers…** | Elements with code, and extensible elements | [Implementations and Chain of Command](Implementations-and-Chain-of-Command) |
| **Show Feature Usage** | Classes | Lists where a feature class is used ([Wizard: Feature Management](Wizard-Feature-Management)) |
| **Upgrade Readiness** | Model nodes of your own models | [Upgrade Readiness](Upgrade-Readiness) |
| **Standard Code Drift of Wrapped Methods…** | Model nodes of your own models | [Standard Code Drift](Standard-Code-Drift) |

### Run and test

| Action | Shown for | Details |
|---|---|---|
| **Open Table Browser** | Tables | [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser) |
| **Open in Browser** | Menu items, classes, forms | [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser) |
| **Run Tests** | Classes; unified developer environments only | [Run Tests](Run-Tests) |
| **Generate SysTest Class**, **Generate SysTest Class with Test Data (ATL)** | Classes | [Generate SysTest Class](Generate-SysTest-Class) |
| **Try Data Entity (OData)…** | Data entities | [Try Data Entity (OData)](Try-Data-Entity-OData) |
| **Try Service Operation…** | Services | [Try Service Operation](Try-Service-Operation) |
| **Synchronize Table(s) with the Database** | Tables; cloud-hosted and VHD environments only | [Synchronize Database](Synchronize-Database) |

### Compare, history, copy

| Action | Shown for | Details |
|---|---|---|
| **Compare Code…** | Elements with code | [Compare Code and Metadata](Compare-Code-and-Metadata) |
| **Compare Metadata…** | All elements | [Compare Code and Metadata](Compare-Code-and-Metadata) |
| **View History** | Elements of your own models | [Element History](Element-History) |
| **Copy Name** | All elements | [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser) |
| **Copy X++ Reference** | Elements with a naming intrinsic (`tableStr`, `classStr`, `formStr`...) | [Copy Name and Open in Browser](Copy-Name-and-Open-in-Browser) |

### Change and delete (your own models only)

| Action | Shown for | Details |
|---|---|---|
| **Rename…** | Elements of your own models, except extensions | [Rename and Refactoring](Rename-and-Refactoring) |
| **Delete** | Elements of your own models | See below |

### Add to Project

**Add to Project** adds the element to the open D365FO project, as Visual Studio does when you drag an element into Solution Explorer.

1. Right-click an element of your model and choose **Add to Project** (or click the `+` inline button).
2. If no project is open, F&O Studio runs **Open D365FO Project…** first.
3. The element is added to the `.rnrproj` and the project view refreshes: *Added <name> to the project.*

A D365FO project belongs to one model. Adding an element of another model fails with a message that the element belongs to model X while the project targets model Y. To change a standard element, create an extension instead.

### Duplicate…

**Duplicate…** is Visual Studio's Duplicate: a copy of the element in your model.

1. Right-click the element and choose **Duplicate…**.
2. The target model is the open project's model. Without a project you pick one of your models.
3. Enter the name. The default is `<Name>Copy`. For an extension the name must be `<Base>.<Suffix>` with a new suffix (default `<Base>.<Model>`).
4. The copy is created, added to the project (when one is open) and opened.

### Delete

**Delete** removes the element's metadata from its model. It is only shown for elements of your own models.

1. Right-click the element and choose **Delete**.
2. Confirm *Delete <type> '<name>' from its model? The metadata file is removed.*
3. If the element is still referenced by other elements, F&O Studio shows the server's message about those references and offers **Delete Anyway**.
4. The element is also removed from the project, and both trees refresh.

To take an element out of the project but keep it in the model, use **Exclude from Project** in the project view.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.financeAndOperationsUrl` | empty | Web client URL for **Open in Browser** and **Open Table Browser** when the environment's configuration has none |
| `xpp.git.baseBranch` | empty | Used by the change marks in the project view, not by the Application Explorer |

The Application Explorer has no settings of its own. The view (classic or model) and the filter are kept while the window is open; a new window starts in the classic view without a filter.

## How it works

- The tree is built by `AotTreeProvider` in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts). It does not call the metadata server: it reads the folders of the active configuration directly, which makes it fast and keeps it working while the server starts.
- **Models.** The active configuration (registry `CurrentMetadataConfig` and its XPPConfig JSON, see [Select Environment](Select-Environment)) gives the custom metadata folder (`ModelStoreFolder`) and the reference package folders. For each package folder, each `Descriptor\<Model>.xml` is a model; its `DisplayName` gives the display name. Models in the custom folder are custom. Custom roots are read first, so a custom model wins over a same-named reference copy.
- **Cloud-hosted and VHD environments** keep all packages in one folder. There, a package is standard when every model in it has a `Publisher` that starts with `Microsoft`; the others are your models.
- **Elements.** Each element is a file `<package>\<model>\<AxType>\<Name>.xml`. A type node lists the `.xml` file names of that type folder, per model (model view) or merged across all models (classic view), sorted by name.
- **Caching.** The model list and each type's element list are read once and cached. **Refresh Application Explorer** (also **Refresh Models** in the Dynamics 365 view) clears the cache. Creating, duplicating, importing or deleting elements through F&O Studio refreshes it, and so does switching environment.
- **Context menus.** Each element node carries a context value with flags such as `code`, `form`, `extensible`, `coc`, `browser`, `table`, `refs`, `hier`, `class`, `menuitem`, `ext`, `xstr` and `custom`. The `view/item/context` menus in [package.json](https://github.com/nazmolla/xpp-vscode/blob/main/package.json) show each action when its flag is present.
- **Clicking** runs `vscode.open` on the code view URI `xpp:/AxClass/<Name>.xpp` for classes and **Open Designer** for everything else.
- **Actions** that change metadata (Add to Project, Duplicate…, Delete, Create Extension) go to the F&O Studio metadata server through bridge actions such as `add_to_project`, `duplicate_object` and the agent tool `xpp_delete_object`; the server uses Microsoft's metadata API. See [Metadata Server](Metadata-Server) and [Bridge Protocol](Bridge-Protocol).
- The action handlers are in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts) and [src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts).

## Limitations

- Elements are listed from the files on disk. An element that another tool writes while the view is open shows up after **Refresh Application Explorer**.
- The filter matches element names only, not labels or properties. Use [Search Code](Search-Code) for code and [Open Element](Open-Element) for ranked name search.
- There are no element sub-nodes (fields, methods) in the tree. Open the element in the [Element Designer](Element-Designer) to see them.
- Write actions (Rename…, Delete, View History) are offered only on your own models. Standard elements are read-only; extend them instead.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *No D365FO metadata found on this machine.* | No active configuration, or its folders are missing | Run [Connect to Environment](Connect-to-Environment) or [Select Environment](Select-Environment) |
| A new element is missing | The element lists are cached | Click **Refresh Application Explorer** |
| Your model is listed as standard (library icon) on a VHD | Every model in its package has a publisher starting with `Microsoft` | Set your own publisher with **Update Model Parameters…** or Visual Studio's model management |
| *N more… refine the filter* | More than 2,000 matches in one type | Type a longer filter |
| **Add to Project** fails: *belongs to model …, but the active project targets model …* | Projects hold elements of one model | Create an extension in your model, or open a project for that model |
| *<name> is not in the Application Explorer.* after **Locate in Application Explorer** | The element's file is not in any model folder of the active configuration | Check the environment; refresh the view |

## Related

- [Open Element](Open-Element)
- [D365FO Projects](D365FO-Projects)
- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Drag and Drop](Drag-and-Drop)
- [Element Designer](Element-Designer)
- [X++ Code View](XPP-Code-View)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
- [Scenario: Onboard to an Existing Codebase](Scenario-Onboard-to-an-Existing-Codebase)
