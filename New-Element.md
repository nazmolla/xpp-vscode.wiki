# New Element

**New Element…** creates an X++ element in your model, adds it to your project and opens it. It is the F&O Studio equivalent of Visual Studio's Solution Explorer **Add > New Item**. One picker lists every plain element type, every extension type and all the wizards, so you start every new piece of metadata from the same place.

![New Element picker grouped by Code, Data model and Data types](images/new-element.png)

## When to use it

- You need one new element: a class, table, EDT, enum, form, menu item, query, view, tile, menu, security object, configuration key, service or service group.
- You need an extension of a standard element (table, form, enum, EDT, data entity, duty or role extension).
- You need a Chain of Command class for a class, table, form, data entity, view or map.
- You want a complete standard pattern (batch job, report, approval workflow, custom service, table with form, data entity, business event, number sequence, feature). The picker starts the matching wizard.

## Before you start

- F&O Studio is connected to an environment with metadata (see [Connect to Environment](Connect-to-Environment)). The metadata server must be running, because the name check and the creation go through it.
- A D365FO project is open (see [D365FO Projects](D365FO-Projects)). Without a project, F&O Studio asks which of your custom models gets the element, and the element is not added to a project.
- The target model is one of your own models. Elements are never created in Microsoft's models.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Project view title bar | The `+` button (shown when a project is open) |
| Project view folder | The inline `+` on a folder, or right-click the folder > **New Element…**. The folder's element type is preselected when the picker knows that type. |
| Project view, empty project | The hint node **No elements yet: New Element…** |
| Dynamics 365 view | **Create > New Element…** |
| Command Palette | **F&O Studio: New Element…** |
| Open Element picker | When no element matches the name you typed, the picker offers **New Element named '...'…** |

### Steps

1. Run **New Element…**.
2. Pick the type in the **New Element** picker. Type to filter; the filter also matches the description line. Your last five choices are listed first under **Recently used**.
3. What happens next depends on the type:
   - **Plain element:** enter the name (see below). For an **Extended Data Type** you also pick the base type.
   - **Extension type** (for example Table Extension): enter part of the name of the element to extend, pick it from the matches, then name the extension. This is the same flow as [Create Extension](Create-Extension).
   - **Code extension (Chain of Command):** runs [Create Code Extension](Create-Code-Extension).
   - **Wizards:** runs the wizard (see the table below).
4. F&O Studio creates the element in the model, adds it to the project and opens it: a class opens in the [X++ code view](XPP-Code-View), any other element in the [Element Designer](Element-Designer).

### The name prompt

The input box is titled `New <type> in <model>` and asks for a **Name with your prefix**. While you type, it checks:

- The name is 3 to 61 characters of letters, digits and `_`, starting with a letter. Otherwise: *Letters, digits and _, starting with a letter.*
- No element of the same type has the name yet, in any model. A quarter of a second after you stop typing, it searches the metadata and shows, for example, *CustGroup already exists in ApplicationSuite.* You cannot accept a name that is taken.

Press Enter to create the element, or Escape to cancel. Nothing is created until you accept.

### Extended data type base types

For **Extended Data Type**, a second picker titled `New extended data type <Name>: base type` asks for the base type: `String`, `Int`, `Int64`, `Real`, `Date`, `UtcDateTime`, `Enum`, `Time`, `Guid` or `Container`.

## Element types in the picker

The picker groups types as follows. The description is the line shown under each entry.

### Code

| Entry | Creates |
|---|---|
| Class | X++ class with an empty declaration: `class <Name> { }` |
| Code extension (Chain of Command) | final class wrapping a class, table or form ([Create Code Extension](Create-Code-Extension)) |

### Data model

| Entry | Description in the picker |
|---|---|
| Table | table with fields, indexes and relations |
| Table Extension | add fields, indexes and field groups to a table |
| View | view over tables |
| Query | reusable query for forms, reports and batch jobs |
| Data Entity Extension | add fields to a data entity (and its staging table) |

### Data types

| Entry | Description in the picker |
|---|---|
| Base Enum | enumeration |
| Extended Data Type | extended data type: string, integer, real, date… |
| Base Enum Extension | add values to an extensible enum |
| Extended Data Type Extension | change label, help text or size of an EDT |

### User interface

| Entry | Description in the picker |
|---|---|
| Form | form |
| Form Extension | add controls and data sources to a form |
| Display Menu Item | opens a form |
| Output Menu Item | runs a report |
| Action Menu Item | runs a class |
| Menu | menu |
| Tile | workspace tile |

### Reports, security, configuration and services

| Entry | Description in the picker |
|---|---|
| Report | empty report: add datasets and designs in the designer |
| Security Privilege | grants menu items and data entities |
| Security Duty | groups privileges |
| Security Role | groups duties |
| Security Duty Extension | add privileges to a standard duty |
| Security Role Extension | add duties to a standard role |
| Configuration Key | switches a feature on or off |
| Service | service with operations |
| Service Group | publishes services |

### Wizards

Wizards have a sparkle icon. Each one creates a set of elements in the project's model.

| Entry | Description in the picker | Page |
|---|---|---|
| Batch job (SysOperation) | contract, service, controller, menu item, privilege | [Wizard Batch Job](Wizard-Batch-Job) |
| Report (wizard) | temporary table, data provider, contract, controller, design | [Wizard Report](Wizard-Report) |
| Approval workflow | workflow type, approval, handlers, menu items | [Wizard Approval Workflow](Wizard-Approval-Workflow) |
| Custom service | service class, contracts, service group, privilege | [Wizard Custom Service](Wizard-Custom-Service) |
| Table with form | key EDT, table, list form, menu item, View/Maintain privileges | [Wizard Table with Form](Wizard-Table-with-Form) |
| Form from pattern | a form with every control its pattern requires, your fields mapped into it | [Wizard Form from Pattern](Wizard-Form-from-Pattern) |
| Data entity | entity, staging table, View/Maintain privileges | [Wizard Data Entity](Wizard-Data-Entity) |
| Business event | contract, event class, table trigger | [Wizard Business Event](Wizard-Business-Event) |
| Number sequence | EDT, module reference, parameters method, table default | [Wizard Number Sequence](Wizard-Number-Sequence) |
| Feature (Feature management) | IFeatureMetadata class with isEnabled() | [Wizard Feature Management](Wizard-Feature-Management) |

**Report** and **Report (wizard)** are different. **Report** creates an empty report, as Visual Studio's Add New Item does; you then add datasets and designs in the [Report Element Designer](Report-Element-Designer). **Report (wizard)** creates the whole chain: data provider, contract, controller, menu item and privilege.

## Example: a new enum

1. Click `+` on the project view.
2. Type `enum` and pick **Base Enum**.
3. Type `ContosoOrderStatus`. The box stays clear because no enum has that name.
4. Press Enter. The enum is created in your model, added to the project and opened in the Element Designer, where you add its values.

## Example: a new EDT

1. Run **F&O Studio: New Element…**.
2. Pick **Extended Data Type**.
3. Type `ContosoVehicleId` and press Enter.
4. Pick `String` as the base type.
5. The EDT opens in the designer. Set `Extends`, `Label` and `StringSize` in the [Properties grid](Properties-Grid-and-Pickers).

## Options and settings

New Element has no settings of its own.

| Setting | Default | Effect |
|---|---|---|
| `xpp.project` | (empty) | The D365FO project of the workspace, set by **Open D365FO Project**. Its model receives new elements; without a project you pick a custom model. |

## How it works

1. The picker is built in [src/scaffolding/newElement.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/newElement.ts). Each entry is a "kind": an element type, a group, a description and, for wizards and the code extension, the command to run instead.
2. The last five kinds you used are stored in VS Code's global state (key `xpp.newElement.recent`).
3. When the command comes from a project folder, the folder's element type is passed in and the picker is skipped for plain types.
4. For extension types, F&O Studio looks up the base type (for example `AxTableExtension` extends `AxTable`, table in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts)), asks for the base element, then runs `xpp.createExtension`.
5. The target model is the project's model, or a model you pick from your custom models (`targetModel` in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts)).
6. The name check uses the `find_object` bridge action with an exact match.
7. Creation is the `create_object` bridge action on the metadata server. The server creates the element through Microsoft's metadata API (never by writing XML), refuses names that already exist (*... already exists (model ...). Nothing was changed*), and reloads the metadata so the new element is visible right away.
8. `add_to_project` adds the element to the `.rnrproj` the way Visual Studio saves it, then the trees refresh.

## Limitations

- New Element creates an empty element. Fields, methods, controls and properties are added afterwards in the designer or the code view.
- Only the types in the picker are offered. Other types (for example workflow elements, maps, labels) are created by the wizards, by Copilot, or not at all.
- The `Report` entry gives an empty report; use **Report (wizard)** for a working report.
- Elements go only to your own models.

## Forthcoming: resources, controls and XDS metadata

**Unreleased; not available in v0.19.1.** The following work is forthcoming; do not assume
these entries or tools are available in the version you have installed. Check the release notes before trying them.

- Planned manual resources include individual HTML, JavaScript and CSS `AxResource` metadata elements. Their content
  is separate from the metadata element. The planned tools are `xpp_read_resource` and `xpp_write_resource`; they
  read or replace resource content but do not deploy it to an environment.
- A custom JavaScript-backed form control is a last resort: first establish that a standard/native control or an
  existing extensible control cannot meet the requirement. The preview represents custom controls as placeholders
  and does not execute their scripts.
- The forthcoming New Element UI's default for XDS (`AxSecurityPolicy`) creation is a disabled policy (`Enabled=No`),
  with its primary table, query and context. This is the UI default, not a universal restriction: `xpp_create_object` can
  receive `Enabled=Yes`. Creation or editing does not make the policy safe or effective: review its constrained entities
  and query, then test effective access in a non-production environment before deployment.
- Native tree controls may show a sample hierarchy in the form preview, not live business data.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *... already exists in ...* under the name | An element of that type already uses the name, possibly in a standard model | Choose another name, usually with your prefix |
| *Letters, digits and _, starting with a letter.* | The name has spaces, dots or starts with a digit, or is shorter than 3 characters | Use a valid X++ name |
| You are asked for a model | No D365FO project is open | Open a project, or pick the model; the element is then not added to a project |
| *... already exists (model ...). Nothing was changed* after Enter | Someone created the element between the check and the creation | Choose another name |
| *Could not resolve model ...* | The project points to a model that does not exist in the active configuration | Check the environment with [Select Environment](Select-Environment) |

## Related

- [Create Extension](Create-Extension)
- [Create Code Extension](Create-Code-Extension)
- [Element Designer](Element-Designer)
- [X++ Code View](XPP-Code-View)
- [D365FO Projects](D365FO-Projects)
- [Application Explorer](Application-Explorer)
- [Open Element](Open-Element)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
