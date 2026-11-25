# Find Tag References

Find Tag References lists every element that carries a given tag. Tags are free-text markers that you set in the
**Tags** property of an element (or of a field or method). Teams use them to group the objects of one feature, change
request or work item across models and element types. This is the VS Code version of Visual Studio's
**Dynamics 365 > Find Tag References** command and reads the same cross-reference database.

## When to use it

- You tagged the objects of a feature (tables, classes, forms, menu items) and want to see them all in one list.
- You join a team that tags its changes and want to find every object of a change request.
- You prepare a release or a review and want the objects of one tag, across all models.

## Before you start

- The cross-reference database of the active configuration must be reachable. On a UDE it is restored during
  [Connect to Environment](Connect-to-Environment).
- Tags are recorded in the cross-reference database when the package is built with cross-reference data. For your own
  models keep the setting `xpp.build.crossReference` on (the default) and build after you change tags
  ([Build Project and Model](Build-Project-and-Model)).

## Setting a tag

Open the element in the [Element Designer](Element-Designer). The **Tags** property is shown in the **Data** category
of the Properties grid, next to **Name**, as in Visual Studio. Properties of elements in your models can be changed
there; standard elements are read-only. Save, then build to update the cross-reference database.

## How to use it

1. Start the command:
   - In the **Dynamics 365** view, open **Find** and choose **Find Tag References…**.
   - Run **F&O Studio: Find Tag References…** from the Command Palette.
2. Type the tag, or a part of it, and press `Enter`. Leave the box empty to list all tags.
3. F&O Studio lists the tags whose name contains the text (up to 500, sorted by name):
   - exactly one match is used directly;
   - several matches open a pick list titled **Tags**; pick one;
   - no match opens an empty list titled **No tags found**.
4. A pick list opens with the title `<N> element(s) tagged '<tag>'`. Each entry shows:

   | Part | Content | Example |
   |---|---|---|
   | Label | Element name | `ContosoOrderStatus` |
   | Description | Where in the element the tag is, when it is on a member | `TableFieldString/StatusId` |
   | Detail | Element type and module (package) | `Tables · ContosoExtensions` |

   The list is sorted by module, then by path. Type to filter by name or member.
5. Select an entry to open the element in the [Element Designer](Element-Designer).

## Tips for using tags in a team

These are common practices, not rules that F&O Studio enforces:

- Agree on a tag format, for example the work item number (`CR1234`) or a feature code (`ContosoCreditCheck`), so a
  filter finds all of them.
- Tag the elements you create and also the members you add to standard elements through extensions (fields of a table
  extension, methods of a Chain of Command class), so the tag shows the whole change.
- Use a common prefix for the team's tags; then an empty or prefix filter lists them all.
- Combine tags with source control: [Show Changed Elements](Show-Changed-Elements) and
  [Review My Changes](Review-My-Changes) show your current changes, tags show what belongs to a feature over time.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Builds update the cross-reference database, including the tags of your models. |

## How it works

1. The command lives in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts)
   (`findTagReferences`). It calls two bridge actions on the metadata server: `list_tags` with your filter, then
   `tag_references` with the chosen tag.
2. Both actions are registered by the tool router
   ([ToolRouter.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ToolRouter.cs)) as read
   actions that do not use the metadata API, so they run without waiting for other metadata requests.
3. [XRefQuery.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/XRefQuery.cs) queries the
   cross-reference database:
   - tags are the entries of the `Names` table whose path starts with `/Tags/`;
   - the references of a tag are the rows of the `References` table whose target is `/Tags/<tag>`, with the source
     path, line and module (up to 1,000 rows).
4. Source paths use the cross-reference's own element kinds (for example `Table/X/TableFieldString/F` or
   `Class/X/Method/m`). F&O Studio maps them back to element types so that the element can be opened.

## Limitations

- Read only: the command does not add or remove tags.
- It shows what the cross-reference database knows. Tags changed since the last build with cross-reference data are
  not shown, or shown with their old value.
- Up to 500 tags per filter and 1,000 references per tag.
- Selecting an entry opens the whole element in the designer, not the tagged field or method.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| An error about the cross-reference database | The database in the active configuration cannot be opened. | Check the environment in [Select Environment](Select-Environment); on a UDE, rerun the setup in [Connect to Environment](Connect-to-Environment). |
| **No tags found** | No tag contains the text, or your model was not built with cross-reference data. | Leave the filter empty to see all tags; build your model with `xpp.build.crossReference` on. |
| A newly tagged element is missing | The model was not built since the tag was set. | Build the project or model. |
| Selecting an entry does nothing | The element type could not be mapped from the cross-reference path. | Open the element by name with [Open Element](Open-Element). |

## Related

- [Find All References](Find-All-References)
- [Element Designer](Element-Designer)
- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Build Project and Model](Build-Project-and-Model)
- [Search Code](Search-Code)
- [Review My Changes](Review-My-Changes)
- [Compared with Visual Studio](Compared-with-Visual-Studio)
