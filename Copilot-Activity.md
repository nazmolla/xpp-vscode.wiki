# Copilot Activity

The Copilot Activity view lists every F&O Studio agent tool Copilot calls, newest first: the tool, the element it
worked on, the time and how long it took. When Copilot creates, changes or deletes one of your elements, a notification
tells you right away and offers the change as a diff. It is the audit trail of what the agent did with your metadata.
Visual Studio has no equivalent.

![Copilot Activity view with recent tool calls](images/copilot-activity.png)

## When to use it

- Follow what an agent is doing while it works: which elements it reads, which searches it runs, how long each takes.
- Review every element change the agent made, as a diff against the state before the change.
- Find a failed tool call and see the arguments the agent sent.
- Check that a read-only agent really only read.

## Before you start

- GitHub Copilot in agent mode, using the F&O Studio MCP server (registered automatically when an environment is
  selected; see [MCP Agent Tools](MCP-Agent-Tools)).
- Nothing to switch on: F&O Studio starts Copilot's MCP server with activity logging.

## How to use it

### Open the view

The view is in the **F&O Studio** panel (next to **Results** and **Infolog**). You can also open it from:

- the **Dynamics 365** view: **Copilot** > **Copilot Activity**;
- the empty view's **Open Chat** link, which opens the Chat view.

When there is no activity yet, the view says: "The F&O Studio tools Copilot calls, and the elements it creates or
changes, appear here."

### Read the entries

Each entry shows:

| Part | Content |
|---|---|
| Icon | A magnifier for reads, a pencil for element writes, an error icon for failed calls |
| Label | The tool name without the `xpp_` prefix, then the element name when the call had one, e.g. `read_object PurchReqTable`, `analyze_performance CustCollectionLetterCreate`, `search_code` |
| Description | The local time of the call and its duration in milliseconds |
| Tooltip | The full tool name, "succeeded" or "failed", the duration and the call's arguments as JSON |

The view shows the 200 most recent calls. It updates on its own while Copilot works (it checks the log every two
seconds).

### Review a change

After the agent creates, changes or deletes one of your elements successfully, a notification appears, for example:

```text
Copilot changed CustGroup.ContosoExtension (TableExtension).
```

with up to two buttons:

| Button | What it does |
|---|---|
| **View Changes** | Opens a diff: the element file before the change on the left, the current file on the right, titled `<name> (before Copilot ↔ now)`. For a new element it opens the new file; for a deleted element, the file as it was. |
| **Open** | Opens the element in its designer (not offered after a delete). |

In the view, click a write entry (pencil icon) to open the same diff, or use the **View Changes** icon that appears on
the entry when you hover over it.

The diff compares the element's metadata XML. It is read-only review; to undo a change use a
[Copilot checkpoint](Copilot-Checkpoints-and-Scope) or source control.

### Clear the view

Click **Clear Copilot Activity** in the view's title bar (or run **F&O Studio: Clear Copilot Activity** from the
Command Palette). It empties the log file; the element snapshots stay on disk until newer ones replace them.

## What counts as a write

The tools that create, change or delete elements are logged as writes and get the before/after snapshot:

| Tool | Write |
|---|---|
| `xpp_create_object` | Yes (no "before" file) |
| `xpp_update_object` | Yes |
| `xpp_delete_object` | Yes (no "after" file) |
| Every other tool, including `xpp_create_label`, `xpp_add_to_project`, `xpp_set_report_design`, `xpp_build` | Logged as a call, without a diff |

Label, project and report design changes are still listed as calls. A [checkpoint](Copilot-Checkpoints-and-Scope)
covers them on revert: label files and the project file are copied when the checkpoint starts, and report design
changes go through the same element snapshot as other element edits.

## How it works

1. F&O Studio registers Copilot's MCP server
   ([src/mcpProvider.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/mcpProvider.ts)) with the argument
   `--activity-log`. Only that server process logs; the extension's own server processes don't.
2. For each `tools/call`, the server's
   [ToolRouter](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/Tools/ToolRouter.cs) reads `objectType`
   and `objectName` from the arguments. For tools with the `WritesElement` trait it first copies the element's XML file
   from your custom metadata folder to `%LOCALAPPDATA%\XppVsCode\snapshots\` (the "before" file).
3. After the call,
   [server/Host/ActivityLog.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Host/ActivityLog.cs) appends
   one JSON line to `%LOCALAPPDATA%\XppVsCode\activity.jsonl`: time, tool, duration, success, arguments (cut at 400
   characters), object type and name, whether it was a write, and the paths of the before and after files.
4. The extension's [src/activity.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/activity.ts) watches the file,
   shows the last 200 entries, and raises the notification for each new successful write.
5. **View Changes** opens only absolute paths to `.xml` files, using VS Code's diff editor.

Example log line (shortened):

```json
{"time":"2026-11-25T14:51:01.000Z","tool":"xpp_update_object","ms":812,"ok":true,
 "arguments":"{\"objectType\":\"AxClass\",\"objectName\":\"ContosoCreditHoldService\",...}",
 "objectType":"AxClass","objectName":"ContosoCreditHoldService","write":true,
 "before":"C:\\Users\\<you>\\AppData\\Local\\XppVsCode\\snapshots\\20261125145100123_AxClass_ContosoCreditHoldService.xml",
 "after":"C:\\CustomMetadata\\ContosoExtensions\\ContosoExtensions\\AxClass\\ContosoCreditHoldService.xml"}
```

Limits that keep the files small:

| Limit | Value |
|---|---|
| Entries shown in the view | 200 |
| Log size before it is trimmed | 2 MB (the older half is dropped) |
| Arguments kept per call | 400 characters |
| Snapshot files kept | 200 (oldest deleted) |

The log is per Windows user (`%LOCALAPPDATA%`), so every VS Code window shows the same activity.

## Limitations

- Only calls to the F&O Studio MCP server are logged. Calls to other MCP servers (for example the Dynamics 365 ERP MCP
  server), files Copilot edits directly, and terminal commands are not in this view; VS Code's chat shows those.
- The language model tools `xppOpenElement`, `xppRunTests` and `xppQueryData` run in the extension, not the MCP server,
  and are not listed.
- Snapshots exist only for elements in your custom metadata folder. A diff can't be shown when the before file was
  removed by the 200-snapshot limit.
- A snapshot shows the file before the call, not before the first change of the session: for the whole session's
  changes use a [checkpoint](Copilot-Checkpoints-and-Scope) or Git ([Show Changed Elements](Show-Changed-Elements)).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The view stays empty while Copilot works | Copilot is not using the F&O Studio MCP server, or it was started without activity logging (for example a server configured by hand) | Use the server F&O Studio registers (MCP server "F&O Studio"); check the **X++** output channel for "X++ MCP server: config ...". |
| No notification after a change | The call failed, or the tool is not an element write (labels, project, report design, build) | Check the entry's icon and tooltip. |
| **View Changes** opens only one file | The element was created (no before file) or deleted (no after file), or the snapshot was trimmed | Use Git or a checkpoint for older changes. |

## Related

- [Copilot Agents](Copilot-Agents)
- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope)
- [MCP Agent Tools](MCP-Agent-Tools)
- [Compare Code and Metadata](Compare-Code-and-Metadata)
- [Scenario: Work Safely with Copilot](Scenario-Work-Safely-with-Copilot)
