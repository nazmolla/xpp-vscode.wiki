# Copilot Checkpoints and Scope

Checkpoints and scope keep Copilot's changes to your metadata under your control. A **checkpoint** records the state
of every element before Copilot first changes it, so you can revert everything Copilot did since the checkpoint in one
step: changed elements go back to their earlier state, new elements are deleted, and the project file and label files
are restored. A **scope** limits which existing elements Copilot may change; the F&O Studio server refuses any other
write. Both are enforced by the server Copilot uses, not by the agent's instructions. Visual Studio has no equivalent.

## When to use it

- **Checkpoint:** before you let an agent build or change something, so you can undo the whole session without Git
  gymnastics. Especially for exploratory prompts ("try a Chain of Command approach and build it").
- **Scope:** when the task is narrow ("fix the validation in these three classes") and you don't want the agent to
  touch anything else in your models, even by mistake.
- Both together for the safest setup: scope to the project's elements, then start a checkpoint.

## Before you start

- F&O Studio connected to an environment, and Copilot using the F&O Studio MCP server (registered automatically; see
  [MCP Agent Tools](MCP-Agent-Tools)).
- For **The Project's Elements** and **Pick Elements...** scopes: an open D365FO project
  ([D365FO Projects](D365FO-Projects)).
- Copilot can only change elements in your own (custom) models anyway: standard elements are always refused and are
  changed through extensions. Checkpoints and scope work within your models.

## Where to find the commands

| Command (Command Palette, category F&O Studio) | Also in |
|---|---|
| **Start Copilot Checkpoint** | Dynamics 365 view > Copilot > **Start Checkpoint** |
| **Revert Copilot Changes Since the Checkpoint…** | Dynamics 365 view > Copilot > **Revert Copilot Changes…**; the checkpoint menu |
| **End Copilot Checkpoint (Keep Changes)** | The checkpoint menu |
| **Set Copilot Scope…** | Dynamics 365 view > Copilot > **Set Copilot Scope…** |
| Checkpoint menu (**Copilot Checkpoint…**, not in the Command Palette) | The status bar item (click it) |

### The status bar item

While a checkpoint is open or a scope is set, a status bar item appears on the left:

| Shows | Meaning |
|---|---|
| History icon and a number, e.g. `3` | A checkpoint is open; Copilot has changed 3 elements since it started (refreshed every 10 seconds) |
| Lock icon | A scope is set |
| Both | Both are active |

The tooltip says, for example, "Copilot checkpoint: 3 element(s) changed. Click to review or revert." and "Copilot may
change 12 element(s) and the ones it creates (F&O Studio: Set Copilot Scope)." Clicking it opens the checkpoint menu.
With neither active, the item is hidden.

## Checkpoints

### Start a checkpoint

1. Run **Start Copilot Checkpoint**.
2. F&O Studio copies the active project file (`.rnrproj`) and every label text file of your custom models, and records
   that a checkpoint is open.
3. A message confirms: "Copilot checkpoint started: every element Copilot changes from now on can be reverted."

If a checkpoint is already open, you are asked "A Copilot checkpoint is already open." with **Keep Its Changes and
Start a New One** (ends the old checkpoint, keeping its changes) or **Cancel**.

### Work with Copilot

Use any agent as usual. Before Copilot's first change to an element, the server saves that element's state (or notes
that it is new). Later changes to the same element don't overwrite the saved state, so revert always goes back to the
state at the checkpoint.

The element writes covered are the bridge actions that create or edit elements: `xpp_create_object`,
`xpp_update_object`, `xpp_delete_object` and report design changes (`xpp_set_report_design`).

### Review the checkpoint

Click the status bar item. A list titled "Copilot checkpoint: N element(s) changed" shows:

- each element Copilot touched, with an edit icon for changed elements and an add icon and "(new)" for new ones;
  pick one to open it in its designer;
- **Revert Everything Copilot Changed…**;
- **Keep the Changes (End Checkpoint)**.

If no checkpoint is open, clicking the status bar item starts one.

### Revert

1. Run **Revert Copilot Changes Since the Checkpoint…** (or pick **Revert Everything Copilot Changed…** in the menu).
2. A confirmation lists up to 15 elements as "Restore <type> <name>" or "Delete <type> <name>", and warns: "The project
   file and label files go back to their state at the checkpoint, including your own changes to them since."
3. Choose **Revert**. A progress notification "Reverting Copilot's changes…" appears.
4. The server restores every element:
   - elements that existed: saved back through the metadata API to their state at the checkpoint (an element Copilot
     deleted is created again);
   - elements Copilot created: deleted.
5. The project file and label files are copied back from the checkpoint.
6. Application Explorer and the project view refresh.
7. On success the checkpoint ends and a message says, for example, "Restored 4 element(s)." If some elements fail, an
   error lists them, and the checkpoint stays open so you can fix the cause and revert again.

### End a checkpoint (keep the changes)

Run **End Copilot Checkpoint (Keep Changes)** or pick **Keep the Changes (End Checkpoint)**. You are asked: "Keep
Copilot's changes and end the checkpoint? They can no longer be reverted here (only through Git)." Choose **End
Checkpoint**. The saved states are deleted.

## Scope

### Set a scope

1. Run **Set Copilot Scope…**. The picker title shows the current state, e.g. "Elements Copilot may change (now: no
   limit)".
2. Choose one option:

| Option | Effect |
|---|---|
| **The Project's Elements** | Copilot may change the elements in the open project, plus new elements it creates |
| **Pick Elements…** | A multi-select list of the project's elements; Copilot may change the ones you tick, plus new elements it creates |
| **No Limit** | Copilot may change any element of your models (the default) |

3. A status bar message confirms, for example "Copilot may change 12 element(s) and the ones it creates", and the lock
   icon appears in the status bar.

The scope is a fixed list taken when you set it. Elements you add to the project later are not in the scope until you
set it again.

### What happens when Copilot goes outside the scope

Before every create, edit or delete from Copilot, the server checks the scope:

- The element is in the scope: the write goes ahead.
- The element doesn't exist yet (Copilot creates it): the write goes ahead, and the new element joins the scope, so
  Copilot can keep working on what it created.
- The element exists and is not in the scope: the write is refused. The agent receives:

```text
AxClass 'SalesFormLetter_Contoso_Extension' is outside the elements the user allows Copilot to change
(F&O Studio: Set Copilot Scope). Ask the user to add it to the scope; the allowed elements are:
AxTable/ContosoCreditHold, AxClass/ContosoCreditHoldService, ...
```

The agent then asks you. To allow it, run **Set Copilot Scope…** again and include the element, or choose **No Limit**.

Scope applies only to Copilot. Your own edits in the designers and the code editor are never limited.

## How it works

The extension and Copilot's MCP server are separate processes. They share one small state file:

```text
%LOCALAPPDATA%\XppVsCode\agentSession.json
{"checkpoint":"2026-11-25T14-51-01-123Z","scope":["AxTable/ContosoCreditHold","AxClass/ContosoCreditHoldService"]}
```

1. [src/agentSession.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/agentSession.ts) writes the file when you
   start or end a checkpoint or set a scope. At checkpoint start it also creates
   `%LOCALAPPDATA%\XppVsCode\checkpoints\<id>\files\` with copies of the project file and label text files, listed in
   `files.json.txt`.
2. Copilot's MCP server is started by F&O Studio with `--activity-log`; only that process gets the agent write
   checks. In the bridge dispatcher
   ([MetaModelBridgeServer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridgeServer.cs)),
   every action registered as `WriteKind.Edit` or `WriteKind.Create` first passes the custom-model check, then
   `AgentScopeDenial` and, when allowed, `BeforeAgentWrite`
   ([MetaModelBridge.AgentSession.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/Ported/MetaModel/MetaModelBridge.AgentSession.cs)).
   Check-only calls (`checkOnly`) are not affected.
3. `BeforeAgentWrite` reads the element through the metadata provider and serializes it into
   `checkpoints\<id>\<type>__<name>.json`, with its model, its CLR type and whether it existed. A file that already
   exists is kept, so only the state before the first change is saved. If the element can't be serialized, the entry
   records why, and the change itself still goes ahead.
4. The checkpoint menu and status bar call the bridge action `checkpoint_entries`; revert calls `revert_checkpoint` on
   the extension's own server. It deserializes each saved element and saves it with the provider's `Update` (or
   `Create` if it no longer exists) into its model, deletes elements that didn't exist, then reloads the metadata.
5. The extension copies the project and label files back, refreshes the trees, and ends the checkpoint on success.

Because the state lives in `%LOCALAPPDATA%`, one checkpoint and one scope apply to every VS Code window and Copilot
session of the same Windows user.

## Limitations

- Only writes through the F&O Studio MCP server are covered. Files Copilot edits directly, terminal commands, and
  changes made through other MCP servers (such as data or setup changed through the Dynamics 365 ERP MCP server) are
  not part of the checkpoint or the scope.
- Labels and the project file are restored as whole files: revert also undoes your own changes to them since the
  checkpoint. Labels and project membership are not limited by the scope.
- Revert works only for elements in your custom models. An element whose state couldn't be saved is reported ("its
  state before the change could not be saved ... restore it from source control").
- Builds, packages and deployments are not undone by a revert. Build again after reverting.
- One checkpoint at a time. Ending a checkpoint deletes its saved states; use Git for anything older.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No Copilot checkpoint is open." | You ran revert without starting a checkpoint | Start one before the next Copilot session; use Git ([Show Changed Elements](Show-Changed-Elements)) for this one. |
| "Open a D365FO project first." when setting the scope | No active project | Open a project, or choose **No Limit**. |
| Revert reports "not in one of your models" | The saved element belongs to a model that is not a custom model | Restore it from source control. |
| Revert reports "cannot be saved through the metadata API" or "unknown element type" | The element type can't be restored that way | Restore it from source control. |
| Revert failed for some elements and "The checkpoint stays open." | At least one element could not be restored | Fix the cause (for example a locked file), then revert again; or restore those from Git and end the checkpoint. |
| The agent says an element is outside the allowed elements | A scope is set and the element is not in it | Add it with **Set Copilot Scope…** or choose **No Limit**. |
| The status bar count stays at 0 while Copilot changes elements | Copilot isn't using the F&O Studio MCP server registered by F&O Studio | Check the **X++** output channel for the MCP server line; see [Copilot Activity](Copilot-Activity). |

## Related

- [Copilot Activity](Copilot-Activity)
- [Copilot Agents](Copilot-Agents)
- [Team Rules](Team-Rules)
- [Show Changed Elements](Show-Changed-Elements)
- [Security Model](Security-Model)
- [Scenario: Work Safely with Copilot](Scenario-Work-Safely-with-Copilot)
