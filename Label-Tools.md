# Label Tools

F&O Studio has five commands for working with labels across a whole label file: **Find Labels…** to find a label by its text and insert its reference, **Translate Missing Labels…** to fill in missing translations with the Copilot chat model, **Find Unused Labels…** to clean up labels nobody uses, and **Export Labels…** / **Import Labels…** to exchange a label file with translators as CSV. They complement the [Label Editor](Label-Editor), which edits one label file interactively.

![Find Labels picker searching for "customer group"](images/find-labels.png)

## When to use it

- **Find Labels…:** you write code or set a property and want to reuse an existing standard label instead of creating a new one (Visual Studio's Find labels).
- **Translate Missing Labels…:** your label file has several languages and new labels exist only in the primary language.
- **Find Unused Labels…:** before a release, you want to remove labels that are no longer used in code or metadata.
- **Export Labels… / Import Labels…:** you send a label file to translators or reviewers and load their changes back.

## Before you start

- F&O Studio is connected to an environment with metadata.
- **Translate Missing Labels…**, **Find Unused Labels…** and **Import Labels…** work on label files of your own models. **Find Labels…** and **Export Labels…** offer every label file, standard ones included.
- **Translate Missing Labels…** needs a Copilot chat model: sign in to GitHub Copilot in VS Code.
- **Find Unused Labels…** needs the cross-reference database, filled by a build with cross references (see [Build Project and Model](Build-Project-and-Model)).
- A label file has more than one language when its model has `<Id>_<language>.xml` files in `AxLabelFile`, for example `ContosoLabels_en-US.xml` and `ContosoLabels_de.xml`.

## How to use it

All five commands are in the Dynamics 365 view under **Labels**, and in the Command Palette with the prefix **F&O Studio:**.

### Find Labels…

1. Run **Find Labels…**.
2. Pick the label file, for example `SYS`.
3. Enter the text to search for, for example `customer group`. The search uses en-US when the file has it, else its first language, and matches the label ID or the text.
4. A picker lists up to 100 matches with their reference ("<n> label(s) — select one to insert or copy its reference").
5. Pick a label:
   - when an X++ code view is the active editor, the reference replaces the selection, in quotes, for example `"@SYS7149"`;
   - otherwise the reference is copied to the clipboard ("Copied @SYS7149.").

To set a label property in a designer, the [label picker](Properties-Grid-and-Pickers#the-label-picker) in the Properties grid is quicker: it searches your label files and can create a label.

### Translate Missing Labels…

1. Run **Translate Missing Labels…** and pick one of your label files. The picker shows its languages.
2. F&O Studio reads the whole file in every language and lists the labels that have a text in the primary language (en-US when the file has it) but none in another language.
   - When nothing is missing: "Every label of <file> has a text in <languages>." (or "<file> has only <language>." for a single-language file).
3. Confirm the summary, for example "Translate 42 missing text(s) of ContosoLabels (de: 30, fr: 12) with the chat model and save them?". The dialog notes these are machine translations.
4. A progress notification shows the language and count. You can cancel it; translations already saved stay.
5. At the end: "Saved <n> of <total> translation(s) in <file>. Review them in the label editor afterwards."
6. Open the [Label Editor](Label-Editor), show the languages side by side and review the new texts.

The chat model is asked to keep placeholders such as `%1` and `%2`, keep label references (`@File:Id`) unchanged, and use the terminology of Microsoft business software. Labels are sent in batches of 40. A translation the model does not return, or returns empty, is skipped. Existing texts and comments in the target language are not changed.

### Find Unused Labels…

1. Run **Find Unused Labels…** and pick one of your label files.
2. F&O Studio collects the uses of the file's labels from two sources:
   - the cross-reference database: every `@<File>:<Id>` that X++ code references (as of the last build with cross references);
   - the metadata XML of all your models (labels in properties of fields, EDTs, menu items, forms...). The label file folders themselves are skipped.
3. When every label is used: "Every label of <file> is used."
4. Otherwise a multi-select picker lists the unused labels with their text and comment. Its title says how many there are and where F&O Studio looked.
5. Select the labels to delete and confirm "Delete <n> label(s) from every language of <file>?". The dialog warns that uses the cross-reference database cannot see (texts built at run time, other packages not built here) would show the raw label ID.
6. The labels are removed from every language: "Deleted <n> label(s) from <file>."

Review the list before deleting. A label referenced only from a package that is not built on this machine, or built from a string at run time, looks unused.

### Export Labels…

1. Run **Export Labels…** and pick a label file (any model).
2. Choose where to save the `.csv` file (default `<file>.csv` in the workspace folder).
3. F&O Studio writes one row per label of the primary language with the columns `Id`, `Comment`, then one column per language, primary language first. Missing texts are empty.
4. "Exported <n> label(s) of <file> in <m> language(s)." Click **Open** to open the file.

The file is UTF-8 with a byte order mark, so Excel opens it with the right characters. Values with commas, quotes or line breaks are quoted (RFC 4180).

Example:

```csv
Id,Comment,en-US,de
ContosoOrderStatus,Status of the order,Order status,Auftragsstatus
ContosoReviewRequired,,Review required,
```

### Import Labels…

1. Run **Import Labels…** and pick one of your label files.
2. Choose the CSV file. It needs an `Id` column and one column per language, as **Export Labels…** writes them; a `Comment` column is optional. Column names are not case-sensitive for `Id` and `Comment`; language columns must match the file's languages exactly.
3. F&O Studio compares each row with the label file:
   - rows with an empty ID, or an ID with characters other than letters, digits and `_`, are skipped;
   - a label that does not exist yet is new;
   - for an existing label, only texts that differ (and are not empty) are changed; a changed comment is saved with the primary language's text.
4. When nothing differs: "<file> already has every text of <csv>."
5. Confirm "Import into <file>: <a> new label(s), <c> changed label(s)?". Labels that are not in the CSV stay as they are.
6. A cancellable progress notification saves the labels. At the end: "Imported <n> of <total> label(s) into <file>." with the first failures, if any.

An empty cell never deletes a text. To delete labels, use the [Label Editor](Label-Editor) or **Find Unused Labels…**.

## Options and settings

The label tools have no settings.

## How it works

- **Find Labels…** is in [src/d365Tools.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/d365Tools.ts); the other four are in [src/labels.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/labels.ts).
- Label files and their languages are listed from the `AxLabelFile` folders of the models (`<Id>_<language>.xml`).
- Reading uses bridge action `read_label` (Find Labels) or `label_file_entries` (the other tools, with all languages). Writing uses `save_label` and deleting `delete_label`; see [Label Editor](Label-Editor#how-it-works) for how the server writes the label text files.
- Translations are saved with the label file opened in its primary language, so the comment of the target language is left alone.
- **Translate Missing Labels…** uses VS Code's language model API (`vscode.lm`) with a Copilot model; each batch is one request whose answer must be a JSON object mapping label IDs to translations.
- **Find Unused Labels…** asks bridge action `label_usage`, which queries the cross-reference database's `Names` and `References` tables for `/Labels/@<File>:<Id>` targets that have at least one reference. It then scans the XML files of your custom models for `@<File>:<Id>`.

## Limitations

- **Find Labels…** searches one label file and one language at a time, up to 100 matches.
- **Translate Missing Labels…** translates from the primary language only, and only into languages the label file already has. The translations are machine translations; review them.
- **Find Unused Labels…** only sees code uses recorded in the cross-reference database and metadata uses in your own models. It cannot see labels built from strings at run time or used by packages that are not on this machine.
- **Import Labels…** does not add languages and does not delete labels or texts.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No chat model is available. Sign in to GitHub Copilot." | Copilot is not signed in or has no chat model | Sign in to GitHub Copilot in VS Code |
| "The cross-reference database is not available: ..." | The XRef database is missing or unreachable | Check the environment setup; build with cross references (see [Find All References](Find-All-References)) |
| Many labels look unused that are in use | The last build with cross references is old, or the code is in another package | Build the models with cross references, then run it again |
| "The CSV needs an "Id" column and one column per language, as Export Labels writes it." | Missing `Id` column or no language columns | Use the header row of **Export Labels…** |
| "<file> has no <language> language. Its languages: ..." | A language column the label file does not have | Remove the column, or add the language to the label file |
| A label file is missing from the picker | Import, Translate and Find Unused only list label files of your models | Use a label file of your model |

## Related

- [Label Editor](Label-Editor)
- [Properties Grid and Pickers](Properties-Grid-and-Pickers)
- [Find All References](Find-All-References)
- [Pre-Deploy Checklist](Pre-Deploy-Checklist)
- [Copilot Agents](Copilot-Agents)
