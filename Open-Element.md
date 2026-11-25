# Open Element

**Open Elementâ€¦** finds any element of any model by name and opens it, the way a click in the [Application Explorer](Application-Explorer) does. It shows the elements you opened recently, ranks exact and prefix matches first, and narrows the search to one element type with a short prefix such as `t:` for tables. It replaces Visual Studio's habit of filtering Application Explorer or using metadata search to jump to a known element.

![Open Element picker searching for CustGroup](images/open-element.png)

## When to use it

- You know the element name, or part of it: `CustGroup`, `SalesFormLetter`, `PurchTable`.
- You want only one type: the table `SalesTable` and not the dozens of `SalesTable*` classes.
- You want to reopen something you looked at a minute ago.
- You want to open an element beside the current editor, view a table's code directly, or add one of your elements to the project without leaving the keyboard.

To browse by type or model, use the [Application Explorer](Application-Explorer). To search inside code, use [Search Code](Search-Code).

## Before you start

- Metadata of an environment on this machine ([Connect to Environment](Connect-to-Environment), or a cloud-hosted / VHD environment).
- The search runs in the F&O Studio metadata server. The first search after the window opens can take a few seconds while the server loads the metadata.
- No project is needed. The **Add to Project** button needs an open project ([D365FO Projects](D365FO-Projects)).

## How to use it

### Where to find it

| Place | How |
|---|---|
| Keyboard | `Ctrl+Alt+O` |
| Application Explorer title bar | **Open Elementâ€¦** button |
| D365FO Project title bar | **Open Elementâ€¦** button |
| Dynamics 365 view | **Find** > **Open Elementâ€¦** |
| Command Palette | **F&O Studio: Open Elementâ€¦** |
| Walkthrough | *Find an element* step of **Get started** |

### Steps

1. Press `Ctrl+Alt+O`. The picker titled **Open Element** opens.
2. With an empty box, the picker lists **Recently opened** elements (up to 15, kept per workspace). Pick one to open it again.
3. Type at least 3 characters of the name. After a short pause the results appear, up to 50.
4. Each result shows an icon for its type, the name, and a description with the type and model, for example `Table Â· Application Suite`. Elements of your own models are marked `(yours)`.
5. Press Enter (or click) to open the selected element:
   - a class opens in the [X++ Code View](XPP-Code-View);
   - a label file opens in the [Label Editor](Label-Editor);
   - any other element opens in the [Element Designer](Element-Designer).

If you press Enter before the results arrive, F&O Studio runs the search at once and opens the element when the name identifies one: an exact name match that is unique, or a single result.

### Type prefixes

Start the text with a letter and a colon to search one kind of element:

| Prefix | Searches | Example |
|---|---|---|
| `c:` | Classes | `c:SalesFormLetter` |
| `t:` | Tables | `t:SalesTable` |
| `f:` | Forms | `f:CustTable` |
| `e:` | Extended data types | `e:CustGroupId` |
| `n:` | Base enums | `n:SalesStatus` |
| `q:` | Queries | `q:Cust` |
| `v:` | Views | `v:Cust` |
| `d:` | Data entities | `d:CustCustomerV3Entity` |
| `m:` | Display, action and output menu items | `m:CustTable` |
| `s:` | Security roles, duties and privileges | `s:TradeSalesClerk` |
| `x:` | Table, form, enum, EDT and data entity extensions | `x:CustTable` |

The 3-character minimum applies to the text after the prefix. A space after the colon is allowed (`t: CustGroup`).

### Buttons on each result

Hover a result to see its buttons:

| Button | Shown for | What it does |
|---|---|---|
| **View Code** | Tables, forms, views, data entities, queries, maps (classes open in code anyway) | Opens the element's X++ code view instead of its designer |
| **Open to the Side** | All elements | Opens the designer (or a class's code) in the editor group beside the current one |
| **Add to Project** | Elements of your own models | Adds the element to the open project; the picker stays open so you can add more |

Each button also adds the element to the recent list.

### When nothing matches

If no element matches, the picker shows one entry, **New Element named '<text>'â€¦**. Pick it to start [New Element](New-Element).

## How the results are ranked

The metadata server collects every element whose name contains the text (case-insensitive), across all element types or the prefix's types, then sorts them:

1. the exact name first;
2. then names that start with the text;
3. then shorter names.

This is why `SalesTable` finds the table `SalesTable` at the top and not one of the many classes whose name contains it. The search stops collecting after 5,000 candidates or a time budget, and returns at most 50 results. Type more of the name when the element you want is not in the list.

## Options and settings

Open Element has no settings. The keyboard shortcut is `Ctrl+Alt+O` (command `xpp.openObject`); change it in **Keyboard Shortcuts** like any VS Code binding.

The recent list is stored in the workspace state, so each project workspace has its own list.

## How it works

- The picker is `openObject` in [src/navigation.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/navigation.ts). It is a VS Code quick pick that searches 300 ms after you stop typing.
- Each search sends the bridge action `find_object` (`objectName`, `exactMatch: false`, `maxResults: 50`, and `objectType` when the prefix names one type) to the metadata server. The server's `FindObject` (in `MetaModelBridge.Discovery.cs`) walks the element names of Microsoft's metadata API per type, ranks them as described above, and returns the type, name, model and whether the model is yours.
- When a prefix covers several types (`m:`, `s:`, `x:`), the extension filters the results to those types.
- Opening uses the same rule as the Application Explorer (`elementOpenCommand` in [src/aot.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/aot.ts)): `vscode.open` on `xpp:/AxClass/<Name>.xpp` for classes, **Open Designer** for the rest.
- The recent list (key `xpp.openObject.recent`) keeps the last 15 elements opened from the picker, newest first, without duplicates.

### For Copilot

Copilot does not use the picker. It finds elements with the agent tool `xpp_find_object` and shows them to you with `xpp_open_element`, which opens an element in the code view (at a method or a piece of text) or in the designer, the same way. See [Agent Tools: Metadata](Agent-Tools-Metadata).

## Limitations

- At least 3 characters are needed, after the prefix.
- Results are capped at 50. A very common fragment such as `Cust` does not list everything; use a longer name or a prefix.
- The search matches element names only. It does not search labels, properties or code. Use [Search Code](Search-Code), [Find Labels](Label-Tools) or [Find Message Source](Find-Message-Source) for those.
- Sub-nodes (fields, methods, controls) are not results. Open the element and use the designer or the code view's outline ([Outline and Workspace Symbols](Outline-and-Workspace-Symbols); `Ctrl+T` finds `Class.method`).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The list stays empty while you type | Fewer than 3 characters after the prefix | Type more |
| Only **New Element named 'â€¦'** appears | No element name contains the text, or the prefix limits the types | Check the spelling; remove the prefix |
| The first search is slow | The metadata server loads the metadata on the first request | Wait; later searches are fast |
| The element is not in the results | More than 50 matches; it was ranked lower | Type the full name or use a type prefix |
| **Add to Project** fails | No project is open, or the element is not in the project's model | Open a project for that model ([D365FO Projects](D365FO-Projects)) |

## Related

- [Application Explorer](Application-Explorer)
- [Go to Definition](Go-to-Definition)
- [Outline and Workspace Symbols](Outline-and-Workspace-Symbols)
- [Search Code](Search-Code)
- [New Element](New-Element)
- [Command Reference](Command-Reference)
