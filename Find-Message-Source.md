# Find Message Source

Find Message Source takes a message exactly as a user saw it, values included, and finds where it comes from: the
labels whose text matches the message, the X++ code that uses those labels, and, for the platform's "Field '...' must
be filled in." message, the table fields whose Mandatory property causes it. It turns the most common support request,
"I get this error, why?", into a list of code lines you can open. In Visual Studio you would do this by hand: search
the label files for the text, note the label ID, then run Find References on the label.

![Find Message Source for "Field 'Customer group' must be filled in."](images/find-message-source.png)

## When to use it

- A user reports an error, warning or info message and you need the code that raises it.
- You debug and the [Infolog](Infolog) view shows a message you do not recognize.
- You need the standard validation that you must satisfy or extend (for example the check behind
  "Customer ... is on hold").
- A "Field '...' must be filled in." message appears and you need to know which field is mandatory and where that is
  set.

## Before you start

- An active D365FO configuration ([Select Environment](Select-Environment)). Labels are read from the label files of
  every package of that configuration.
- The cross-reference database of the configuration, to find where labels are used. On a UDE it is restored during
  [Connect to Environment](Connect-to-Environment). Without it you still see the matching labels, but not the code.
- For code in your own models to show up, build them with cross-reference data (setting `xpp.build.crossReference`,
  on by default). See [Build Project and Model](Build-Project-and-Model).
- The command matches English (en-US) label texts. Copilot's `xpp_find_message_source` tool accepts another language.

## How to use it

1. Start the command in one of these ways:
   - In the **Infolog** view, click the search icon on a message, or right-click it and choose
     **Find Message Source**. The message text is passed in.
   - In the **Dynamics 365** view, open **Find** and choose **Find Message Source…** ("error text to code").
   - Run **F&O Studio: Find Message Source** from the Command Palette. Text selected in the editor (up to 400
     characters) is filled in.
2. In the input box, paste or type the message as shown in the infolog or the error dialog, with its values, for
   example `Field 'Customer group' must be filled in.` At least 4 characters are needed.
3. Press `Enter`. A notification shows `Finding where the message comes from…`.
4. A pick list opens with the title `Where "<message>" comes from`. It is divided into sections by separators (see
   below). Type in the list to filter by object, code line or label ID.
5. Select an entry:
   - a code line opens the method in the [X++ Code View](XPP-Code-View) at that line;
   - a mandatory field opens its table (or the table extension that sets Mandatory) in the
     [Element Designer](Element-Designer);
   - a metadata usage (for example a label on a menu item or a security object) is listed for information only.

If nothing matches you see `No label text or code matches this message.`

## Reading the results

### Label sections

Each label text that matches the message gets a separator:

```
"Customer %1 is on hold." · @Contoso:CustOnHold
```

- The label text, with its placeholders.
- The label IDs that have this text, up to three, then `+N` for more. The same text often exists in several label
  files (copies per module); they are merged into one section and their usages are combined.
- `(part of the message)` when the label explains only a part of the message, for example a sentence inside a longer
  error.

Under the separator, each code line that uses one of these labels:

| Part | Content |
|---|---|
| Label | `Object.method:line` |
| Description | The code line that contains the label |
| Detail | Element type, the path inside the element for nested methods, and the label ID used |

If no code uses the label, the section shows **Not used in X++ code** with one of these explanations:

- `The platform (kernel) raises it, or its package was not built with cross-reference data.`
- `Where-used is unavailable: <reason>` when the cross-reference database could not be opened.

### Literal text section

When no label with usages explains the message, F&O Studio searches the code itself for the message written as a
literal string (code such as `throw error("...")` without a label). This section is titled
**Code with the message as literal text**.

### Mandatory fields section

For the platform message "Field '...' must be filled in." the list starts with
**Mandatory fields · platform check (@SYS26332)**, then the code sections:

1. **Mandatory fields**: every table field that carries the field label from the message and has Mandatory = Yes,
   shown as `Table.Field`, with `Mandatory = Yes` and where it is set (`Table`, `Extension <name>` or
   `Field of extension <name>`) and the model.
2. **Code that raises it for "<field label>"**: code that uses the same label text and names one of these fields.
3. **Same text, other fields (N)**: code that reuses the text for other fields. These are kept apart because they
   rarely explain the user's case.

If no table field with that label is mandatory, the first entry is
**No table field with this label is mandatory**, with the number of fields that carry the label and a hint to check
Mandatory on form data source fields and controls, personalization, or the code below.

## How the matching works

### Message to label

1. F&O Studio builds an index of every label text of the language from all packages: each line `Id=Text` of every
   `<LabelFile>.<language>.label.txt` file under `AxLabelFile\LabelResources\<language>`. Custom packages are read
   first; a label file that exists in more than one place is read once.
2. Each label text is split at its placeholders `%1` to `%9` into literal pieces. `Customer %1 is on hold.` gives the
   pieces `Customer` and `is on hold.`. Labels whose literal text is shorter than 4 characters are not used for
   matching.
3. A label matches when all its pieces occur in the message, in order, ignoring case and extra white space. The
   placeholders match any value, so `Customer US-001 is on hold.` matches.
4. A label is a **whole** match when its first piece starts at the beginning of the message and its last piece ends at
   the end (2 characters of slack on each side). Otherwise it explains only a part of the message.

### Ranking labels

Many short labels ("Customer", "Canceled") occur inside almost any message. To keep the list useful:

- Labels that are not whole matches must have at least `min(12, max(4, 30% of the message length))` literal
  characters; shorter ones are dropped (unless nothing else matches).
- Label sections are ordered: whole matches first, then labels that code uses, then longer texts.
- When a whole match is used by code, only whole matches are shown: they explain the message on their own.
- Up to 5 label texts are shown.

### Label to code

For each label ID, F&O Studio asks the cross-reference database for the places that use `/Labels/@File:Id`, with the
method and line. It then reads the method's source and finds the exact line that contains the label ID, so the line
number and the code line you see are the real ones.

Usages are ordered:

1. Code related to the mandatory field (mandatory-field messages only).
2. Code outside test classes (objects whose name ends with `Test` or contains `Test_` go last).
3. Lines that raise a message first: lines with `throw`, `error`, `warning`, `checkFailed`, `info`, `Box::...`,
   `addMessage` or `Message::`.

Up to 40 usages are shown per label text.

### Literal strings

When no label explains the message through code, F&O Studio splits the message at numbers, quoted values and
placeholders, takes the longest remaining piece, and, if it has at least 12 characters, runs a [Search Code](Search-Code)
for it over all packages (60 second limit). Comment lines are skipped.

### The mandatory-field message

The platform raises `@SYS26332` ("Field '%1' must be filled in.") when a record is saved with an empty field whose
Mandatory property is Yes. The code that reuses this label for its own checks is usually not the cause, so F&O Studio
does more for this message:

1. It recognizes the message by matching it against the text of `@SYS26332` and takes the value of `%1`, the field
   label, for example `Customer group` (quotes removed).
2. It finds every label in every label file whose whole text is that field label.
3. Through the cross-reference database it finds:
   - table fields whose Label property is one of those labels (on the table or added by a table extension);
   - EDTs with one of those labels, the EDTs that extend them (up to four levels) unless they set their own label,
     and the table fields that use any of these EDTs without a label of their own.
4. It reads the table and table extension files of those fields and keeps the fields whose Mandatory property is Yes,
   either on the field itself or through a field modification in a table extension.
5. It sorts them: tables users work in first (most referenced in the cross-reference database), staging tables and
   temporary tables (names ending in `Staging`, `Tmp` or `Temp`) last.
6. It marks each code usage of the label as related when the statement around it (the line before and the two lines
   after) names one of the fields, one of the field label IDs, or the field label text in double quotes.

In the screenshot above, `SalesTable.CustGroup`, `CustTable.CustGroup` and `CustGroup.CustGroup` come first because
they are the most used tables with a mandatory field labelled "Customer group".

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.build.crossReference` | `true` | Builds update the cross-reference database, so usages in your own code are found. |

## How it works

1. [src/productivity/findMessageSource.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/findMessageSource.ts)
   asks for the message and sends the language action `message_source` (`maxLabels: 5`, `maxResults: 40`) to the
   language server process.
2. [CodeIntel.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeIntel.cs) passes it to
   [MessageTrace.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/MessageTrace.cs), which
   matches labels, queries the cross-reference database (`Names` and `References` tables), reads method sources and
   table files from the metadata folders, and falls back to
   [CodeSearch.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/CodeSearch.cs) for literal
   strings.
3. The extension builds the sectioned pick list and opens what you select with the same code as
   [Search Code](Search-Code).

What is cached:

- The label index is built on the first search, once per language, and kept for the life of the server process.
- The list of table and table extension files is kept for 5 minutes, so new tables in your model are picked up.

Copilot agents use the same trace through the `xpp_find_message_source` tool (parameters `message`, `language`,
`maxLabels`, `maxResults`). See [MCP Agent Tools](MCP-Agent-Tools).

## Limitations

- The command matches en-US label texts. Messages in another language need the agent tool with `language`.
- Labels added after the first search are not in the index until the server restarts (for example after
  **Developer: Reload Window**).
- Messages raised by the platform kernel have a label but no X++ usage; the section then says so.
- Usages come from the cross-reference database: code that was not built with cross-reference data is missing.
- Mandatory detection covers table fields. Mandatory set on form data source fields or form controls is not checked.
- A message built from several labels concatenated in code matches each label as a part, not as a whole.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Enter at least 4 characters.` | The message is too short. | Paste the full message. |
| `No label text or code matches this message.` | The text differs from the label (another language, typed by hand) or is built in code. | Copy the exact text from the Infolog view, or search a distinctive part with [Search Code](Search-Code). |
| `Where-used is unavailable: ...` | The cross-reference database could not be opened. | Check the configuration in [Select Environment](Select-Environment). |
| Label found but `Not used in X++ code` | The kernel raises it, or the code's package has no cross-reference data. | Build your model with `xpp.build.crossReference` on; for kernel messages, look at the field or table properties. |
| A label you just created is not found | The label index was built before you created it. | Reload the window. |
| `No table field with this label is mandatory` | The field is mandatory on the form, or the code checks it. | Check the form's data source fields and controls, and the code sections below. |

## Related

- [Infolog](Infolog)
- [Search Code](Search-Code)
- [Find All References](Find-All-References)
- [Label Tools](Label-Tools)
- [Label Editor](Label-Editor)
- [Debugger](Debugger)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [Scenario: From Error Message to Fix](Scenario-From-Error-Message-to-Fix)
- [Scenario: Investigate Why a Record Looks Wrong](Scenario-Investigate-Why-a-Record-Looks-Wrong)
