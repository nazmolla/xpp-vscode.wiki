# Label Editor

The label editor opens a label file (AxLabelFile) as a table of its labels: label ID, the text in each language side by side, and the comment. You search labels, compare and fill in translations, add, edit and delete labels in label files of your own models, and copy the `@File:Id` reference to use in properties and code. It replaces Visual Studio's label editor.

![The SYS label file in the label editor](images/label-editor.png)

## When to use it

- Look up the text of a label and its translations, for example `@SYS7149`.
- Add the labels for a new feature to your model's label file, in all its languages at once.
- Fix a text or a translation, or add the missing translation of a label.
- Delete a label you no longer need (see also **Find Unused Labels…** in [Label Tools](Label-Tools)).
- Copy a label reference to paste into a property or into X++ code.

## Before you start

- F&O Studio is connected to an environment with metadata (UDE, cloud-hosted or VHD). The label editor reads the label text files on disk; it does not need the environment.
- Editing is possible only when every language of the label file lies in your custom metadata folder (a label file of your own model). Standard label files open read-only.
- To create a label file, ask Copilot or use the agent tool `xpp_create_object` with `objectType` `AxLabelFile` and the languages in `properties.Languages` (for example `en-US,de`). The wizards put their labels in your model's en-US label file when it has one.

## How to use it

### Opening a label file

| Place | How |
|---|---|
| Application Explorer or project view | Click a label file (Label Files node), or right-click > **Open Designer** |
| A property that holds a label | The go-to button in the [Properties grid](Properties-Grid-and-Pickers) opens the file on that label |
| X++ code view, **Go to Referenced Element…** | Following a label reference (the link on `@File:Id` in code) opens its file on that label |

One tab per label file, titled `<Id> [Label file]`. When the editor opens on a label (Go to Label), the search box holds the label ID, the matching row is marked and scrolled into view. The tab comes back after a window reload.

### What you see

- **Toolbar:** the title `<Id> label file`, a **read-only** badge for label files outside your models, the search box, **Languages…**, **New label** (your files only), **Properties** and **Refresh**.
- **Table:** one row per label with **Label ID**, one column per shown language, **Comment**, and the row buttons. A language without a text for the label shows `(none)`.
- **Footer:** how many labels match, for example "37 label(s) match (2140 in en-US)." When there are more than 500 matches: "Showing 500 of 812 matching labels (2140 in en-US). Refine the search to see others."

### The primary language

The editor opens a label file in one language, the primary language: the language of the AxLabelFile element you opened (for example `ContosoLabels_en-US`), else en-US, else the first language the file has. Rows, search and the label count come from the primary language. Other languages are shown next to it.

### Searching

Type in **Search ID, text or comment**. The table updates 300 ms after you stop typing and shows the labels whose ID, primary-language text or comment contains the text (not case-sensitive). Rows are in label ID order. At most 500 rows are shown; refine the search to see others.

### Showing other languages

When a label file has at most six languages, all of them are shown side by side. With more, only the primary language is shown at first. Click **Languages…**, tick the languages you want and click **Show**. The choice stays while the tab is open.

### Adding a label

1. Click **New label** (only on your own label files). An edit row appears at the top.
2. Enter the **Label ID**: letters, digits and `_`, for example `ContosoOrderStatus`.
3. Enter the text in one or more languages. Languages you leave empty are not written.
4. Optionally enter a **Comment** (it is saved with the primary language's text).
5. Click **Save** or press **Enter**. **Cancel** or **Escape** discards the row.

The status bar shows what was written, for example `@ContosoLabels:ContosoOrderStatus: en-US created, de updated.` The label is inserted in label ID order, as Visual Studio does. Use the reference `@ContosoLabels:ContosoOrderStatus` in properties and code.

### Editing a label

1. Click **Edit** on the row.
2. Change texts and the comment. Clearing a language's text leaves that language as it is; it does not delete the text.
3. **Save** (or **Enter**) writes every language you filled in. The comment belongs to the primary language; other languages keep their own comments.

Texts are stored on one line: line breaks you paste become spaces.

### Deleting a label

1. Click **Delete** on the row.
2. Confirm "Delete label <Id> in every language of this label file?". The dialog warns: "Code and properties that reference it will show the raw label ID."
3. The label and its comment are removed from every language file.

Before deleting, check where the label is used with [Find All References](Find-All-References) or **Find Unused Labels…** ([Label Tools](Label-Tools)).

### Copying the reference

**Copy @ref** on any row (also on read-only files) copies `@<File>:<Id>`, or the ID itself when it already starts with `@` (legacy files such as `SYS` store IDs like `@SYS7149`). The status bar says "Copied ...".

### Properties

**Properties** opens the label file in the [Element Designer](Element-Designer) to see the AxLabelFile element's properties.

## Options and settings

The label editor has no settings.

## How it works

- The panel is [src/labelEditor.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/labelEditor.ts) with the webview [media/labelEditor.js](https://github.com/nazmolla/xpp-vscode/blob/main/media/labelEditor.js). `xpp.openDesigner` sends label files here instead of to the element designer ([src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts)).
- Label files are read and written as the platform stores them: text files `<root>\<Package>\<Model>\AxLabelFile\LabelResources\<language>\<Id>.<language>.label.txt`, one `Id=Text` line per label, a comment on the next line starting with ` ;`, sorted by ID. The server's [LabelStore](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/LabelStore.cs) finds every language of a label file ID (one model holds a label file ID), inserts new labels in ID order, updates or removes the label and its comment line, and writes the file as UTF-8 with a byte order mark.
- Bridge actions ([LabelService.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/LabelService.cs)):
  - `label_file_entries`: the primary language's labels filtered by search, at most 500, with the texts of the shown languages, the list of all languages, the total and match counts, and whether the file is editable;
  - `save_label`: creates or updates one label; empty texts leave that language alone; a language the file does not have is refused;
  - `delete_label`: removes the label from every language.
- Writes are allowed only when every language file lies under the custom metadata folder. Metadata elements are not touched; the label text files are not AOT metadata.
- The designers and the form preview resolve labels from the same files and notice changes by the file's write time, so new texts show at once.
- Labels take effect in the application after the model is built (LabelC compiles the label files; see [Build Project and Model](Build-Project-and-Model)).

## Limitations

- At most 500 labels are listed per search.
- New label files and new languages of a label file are not created here (create the AxLabelFile element instead).
- Texts are single-line.
- Deleting a label does not update the code or properties that use it.
- The editor does not track changes made outside it while it is open; click **Refresh**.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **read-only** badge, no Edit or Delete buttons | The label file is not in your models | Add labels to a label file of your own model |
| "Enter a label ID." / "Enter the text in at least one language." | The new label row is incomplete | Fill in the ID and at least one text |
| "The label ID must be letters, digits or _ (e.g. MyFieldLabel)." | The ID has other characters | Change the ID |
| "Label file '<Id>' has no language <xx>." | A text was given for a language the file does not have | Add the language to the label file first |
| "No label texts found for label file '<Id>'." | No `LabelResources` text files exist for that ID | Check the label file element and its model folder |
| "Label '<Id>' not found in <File>." | The label was already deleted (for example by another tool) | Click **Refresh** |

## Related

- [Label Tools](Label-Tools)
- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Element Designer](Element-Designer)
- [Hover](Hover)
- [Completion and Signature Help](Completion-and-Signature-Help)
- [Agent Tools Metadata](Agent-Tools-Metadata)
