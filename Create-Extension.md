# Create Extension

**Create Extension** creates a metadata extension of an existing element in your model: a table, form, enum, EDT, data entity, security duty or security role extension. It is how you add fields, controls, enum values or duties to standard objects without overlayering. It matches Visual Studio's **Create extension** command in Application Explorer.

![Application Explorer context menu on CustGroup with Create Extension and Create Code Extension](images/aot-context-menu.png)

## When to use it

- Add fields, field groups, indexes or relations to a standard table such as `CustTable`.
- Add controls or data sources to a standard form such as `SalesTable`.
- Add values to an extensible enum.
- Change the label, help text or size of a standard EDT.
- Add fields to a standard data entity and its staging table.
- Add privileges to a standard duty, or duties to a standard role.

For X++ code (Chain of Command), use [Create Code Extension](Create-Code-Extension) instead.

## Before you start

- F&O Studio is connected to an environment with metadata ([Connect to Environment](Connect-to-Environment)).
- A D365FO project is open ([D365FO Projects](D365FO-Projects)). Without a project, F&O Studio asks which of your custom models gets the extension and does not add it to a project.
- Your model references the package of the element you extend. If not, add the reference first in [Models and Model Dependencies](Models-and-Model-Dependencies); otherwise the build fails later.

## Element types you can extend

| Element type | Extension type created |
|---|---|
| Table (`AxTable`) | Table Extension (`AxTableExtension`) |
| Form (`AxForm`) | Form Extension (`AxFormExtension`) |
| Base Enum (`AxEnum`) | Base Enum Extension (`AxEnumExtension`) |
| Extended Data Type (`AxEdt`) | Extended Data Type Extension (`AxEdtExtension`) |
| Data Entity (`AxDataEntityView`) | Data Entity Extension (`AxDataEntityViewExtension`) |
| Security Duty (`AxSecurityDuty`) | Security Duty Extension (`AxSecurityDutyExtension`) |
| Security Role (`AxSecurityRole`) | Security Role Extension (`AxSecurityRoleExtension`) |

Other types (views, maps, queries, menus, menu items, tiles, workflow elements) have extension types in Application Explorer, but **Create Extension** does not create them. For any other type you get a message such as *Views can't be extended this way.*

## How to use it

### Where to find it

| Place | How |
|---|---|
| Application Explorer | Right-click an element of a supported type > **Create Extension** |
| Project view | Right-click an element of a supported type > **Create Extension** |
| Element Designer | Right-click the root node > **Create Extension** |
| Element Designer title bar | **Create Extension** button, shown when the designer shows a read-only element (not in your models) of a supported type |
| New Element | Pick an extension type such as **Table Extension**, then the element to extend |
| Command Palette | **F&O Studio: Create Extension** |

### Steps from the context menu

1. In [Application Explorer](Application-Explorer), find the element, for example table `CustTable`.
2. Right-click it and choose **Create Extension**.
3. The **Create extension** input box suggests the name `<Element>.<Model>`, for example `CustTable.ContosoExtensions`. Change the part after the dot if your team uses another suffix.
4. Press Enter. The extension is created in your model, added to the project, and opened in the [Element Designer](Element-Designer).

### Steps from the Command Palette

1. Run **F&O Studio: Create Extension**.
2. Type at least three characters of the element name, for example `CustGro`, and press Enter.
3. Pick the element from the list. Only elements of the supported types are shown; the line under each shows its model.
4. Continue with the name as above.

### The name rule

The name must start with the base element's name and a dot. The input box refuses anything else with *The name must start with 'CustTable.'*. The usual convention is `<Element>.<Model>` or `<Element>.<Prefix>Extension`. The name must also be unique: if an extension with the same name exists, the server answers *... already exists (model ...). Nothing was changed*.

## After you create it

The extension opens in the Element Designer. The designer shows the base element's nodes together with the extension's own nodes; the extension's own nodes are shown in bold. Typical next steps:

- **Table extension:** add fields, field groups, indexes and relations under the nodes. Set field properties in the [Properties grid](Properties-Grid-and-Pickers).
- **Form extension:** add controls and data sources; use [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions) to place controls and check them against the form's patterns.
- **Enum extension:** add values. The base enum must be extensible.
- **EDT extension:** change label, help text or string size.
- **Data entity extension:** add fields; F&O Studio handles the staging table as part of the entity extension.
- **Duty or role extension:** add privileges or duties.

Then build ([Build Project and Model](Build-Project-and-Model)) and synchronize the database for table changes ([Synchronize Database](Synchronize-Database)).

## Example: add a field to CustGroup

1. In Application Explorer, filter on `CustGroup`, right-click the table, choose **Create Extension**.
2. Accept `CustGroup.ContosoExtensions`.
3. In the designer, add a field `ContosoRegion` of EDT `Name` under Fields.
4. Add it to the `Overview` field group if it should show in the list.
5. Build the project, then synchronize the table.

To show the field on the form, create a form extension of `CustGroup` the same way and add a control bound to the new field.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.project` | (empty) | The D365FO project of the workspace. Its model receives the extension; without a project you pick one of your custom models. |

## How it works

1. The command is registered in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts) (`createExtension`). The supported types and their extension types are the `ExtensionTypes` table in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts).
2. The context menu entry appears only on tree nodes whose context value contains `extensible`, which F&O Studio sets for the supported types.
3. Without a tree node, `pickElement` asks for part of the name, runs the `find_object` bridge action (up to 50 matches) and filters the matches by type.
4. The target model is the project's model, else a custom model you pick.
5. `create_object` on the metadata server creates the extension through Microsoft's metadata API. The server checks that no element of that type and name exists and reloads metadata after the save.
6. `add_to_project` writes the extension into the `.rnrproj`, the trees refresh, and `xpp.openDesigner` opens the extension.
7. In the Element Designer, the title bar button runs `xpp.designer.createExtension`, which calls the same command for the element in the active designer tab. It is shown only when the element is not editable (not in your models) and its type is supported.

## Limitations

- Seven element types are supported (see the table). Other extension types are not created by this command.
- The extension starts empty; you add its content in the designer.
- F&O Studio does not add the model reference for you. If the base element's package is not referenced by your model, fix the model's references.
- Extensions go only to your own models.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Create Extension** is not in the context menu | The element's type is not one of the seven supported types | Use the right element type, or [Create Code Extension](Create-Code-Extension) for code |
| *Views can't be extended this way.* (or another type) | You picked a type that is not supported (Command Palette flow) | Pick a table, form, enum, EDT, data entity, duty or role |
| *The name must start with 'X.'* | You removed or changed the base name before the dot | Keep `<Element>.` at the start |
| *... already exists (model ...). Nothing was changed* | An extension with that name exists | Use another suffix, or open the existing extension |
| *No element matching '...'.* | The search text matched nothing | Check the spelling; type at least three characters |
| Build errors about the base element after creating the extension | Your model does not reference the base element's package | Update the model's references in [Models and Model Dependencies](Models-and-Model-Dependencies) |

## Related

- [Create Code Extension](Create-Code-Extension)
- [New Element](New-Element)
- [Element Designer](Element-Designer)
- [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions)
- [Event Handlers](Event-Handlers)
- [Scenario: Extend a Standard Form and Table](Scenario-Extend-a-Standard-Form-and-Table)
- [Agent Tools Metadata](Agent-Tools-Metadata)
