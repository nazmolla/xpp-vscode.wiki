# Usage statistics

F&O Studio can count how often you run each of its commands, on this machine only. The counts never leave the machine
on their own: nothing is sent anywhere, and F&O Studio collects no telemetry. Counting is off until you turn it on. You
see the counts with **Show Usage Statistics**, and, if you choose, they go into a problem report so the maintainer knows
which features you rely on.

## When to use it

- You want to know which F&O Studio commands you and your team actually use, for example to decide which shortcuts to
  bind or which features to show a new developer.
- You report a problem and want to show which features you use most (see [Report-a-Problem](Report-a-Problem)).
- You give feedback on the extension and want to back it with numbers.

If none of this matters to you, leave it off. Nothing in F&O Studio depends on it.

## Before you start

Nothing is needed. The feature works on every environment type, with or without a project, and without a network
connection.

## How to use it

### Turn counting on

1. Run **F&O Studio: Options…** (or open **File > Preferences > Settings**).
2. Search for `xpp.usageStatistics`.
3. Select the check box **Count which F&O Studio commands you run, on this machine only (nothing is sent anywhere).**

Or add this to your user `settings.json`:

```json
{
  "xpp.usageStatistics": true
}
```

Counting starts with the next command you run. No reload is needed.

### See the counts

1. Run **F&O Studio: Show Usage Statistics** from the Command Palette.
2. A Markdown document opens in a preview tab:

   ```markdown
   # F&O Studio usage on this machine

   Counted locally; nothing is sent anywhere.

   | Command | Runs |
   |---|---|
   | xpp.openObject | 42 |
   | xpp.buildProject | 17 |
   | xpp.findReferences | 9 |
   ```

3. Commands are sorted by count, highest first. The first column is the command ID; the
   [Command-Reference](Command-Reference) lists the title of each ID.

The document is untitled and not saved. Save it yourself (`Ctrl+S`) if you want to keep a copy, for example to compare
later or to share with your team.

### Turn counting off

Clear the check box (or set `"xpp.usageStatistics": false`). Counting stops at once. The counts you already have are
kept: **Show Usage Statistics** still lists them, with the line "Counting is off (setting `xpp.usageStatistics`)."

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.usageStatistics` | `false` | `true` counts each F&O Studio command you run. **Show Usage Statistics** lists the counts, and **Report a Problem…** adds the 15 most used commands to the report |

The setting has no declared scope, so you can set it in your user settings or per workspace. The counts themselves are
stored once for all workspaces (see below).

## How it works

- Almost every F&O Studio command runs through one wrapper in
  [src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts). Before it runs the command,
  the wrapper checks `xpp.usageStatistics`. When it is on, it adds 1 to the count of that command ID.
- A command is counted when it starts, whether it then succeeds, fails or you cancel its prompt.
- The counts are a single map of command ID to number, stored in VS Code's global extension state under the key
  `xpp.usage`. That storage is on this machine, shared by all your workspaces and windows, and it is not a file in your
  repository.
- Only the command ID and a number are stored: no element names, no arguments, no times, no environment, no user name.
- **Show Usage Statistics** reads the map and writes it as a Markdown table.
- **Report a Problem…** reads the same map only when the setting is on, and adds the 15 highest counts to the report
  under "Most used commands (local counts)". You see and can edit the report before anything is sent, and you decide
  whether to send it at all.

### What is not counted

- Commands that F&O Studio registers outside the wrapper: **Launch Debugger**, **Clear Infolog**, **Filter Infolog**,
  **Copy Infolog** and **Run Tests**.
- VS Code's own commands, even when F&O Studio provides their results: Go to Definition (`F12`), Find All References
  (`Shift+F12`), Go to Implementations, hover, completion, Format Document and rename (`F2`).
- What happens inside panels (the element designer, the data panel, the report designer) unless it runs an F&O Studio
  command.
- Copilot's use of the agent tools. Those calls appear in the [Copilot-Activity](Copilot-Activity) view instead.

## Privacy

| Question | Answer |
| --- | --- |
| Is anything sent automatically? | No. F&O Studio has no telemetry and never sends the counts on its own |
| Where are the counts? | In VS Code's global storage for the extension, on this machine |
| What is stored? | Command IDs and counts only |
| When can the counts leave the machine? | Only inside a problem report, when counting is on, after you have seen the report and chosen to create an issue, open it in the browser or copy it |
| Can I remove the counts from a report? | Yes. Delete the "Most used commands" section from the preview before you send it, or turn the setting off before you start the report |

## Limitations

- There is no command to reset the counts. Turning the setting off stops counting but keeps the existing counts.
- The counts are kept on one machine. They are not combined across machines or users; to compare,
  save each person's **Show Usage Statistics** document.
- The table shows command IDs, not titles.

## Related

- [Report-a-Problem](Report-a-Problem)
- [Settings-Reference](Settings-Reference)
- [Command-Reference](Command-Reference)
- [FAQ](FAQ)
- [Security-Model](Security-Model)
