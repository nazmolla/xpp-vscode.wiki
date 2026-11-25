# Team Rules

Team rules are your team's own instructions for Copilot: naming prefixes, which model new elements go to, coding
patterns, security conventions, the checks to run before finishing. You write them once in `.xpp/agent-rules.md` in
your repository, commit the file, and everyone who opens the repository in VS Code with F&O Studio gets the same rules
added to Copilot's F&O Studio instructions. Visual Studio has no equivalent.

## When to use it

- Your team has naming conventions (a prefix such as `Contoso`, extension class names like
  `<BaseObject>_Contoso_Extension`) that Copilot should follow without being told each time.
- You want Copilot to use specific patterns (SysOperation instead of RunBaseBatch, labels for every text) or to run
  specific checks before it says it is done.
- You want the [F&O Code Reviewer](Agents-for-Developers#fo-code-reviewer) to review against your rules: it checks the
  team rules in `.xpp/agent-rules.md` as part of every review.

## Before you start

- A folder open in VS Code: the rules file lives in the workspace (your repository), so the whole team shares it
  through source control. A project opened with **Open Project…** opens its workspace folders.
- GitHub Copilot using the F&O Studio MCP server (registered automatically; see [MCP Agent Tools](MCP-Agent-Tools)).

## How to use it

### Create the rules file

1. Run **F&O Studio: Create Team Rules for Copilot** from the Command Palette, or click **Create Team Rules for
   Copilot** in the **Dynamics 365** view under **Copilot**.
2. F&O Studio creates `.xpp/agent-rules.md` in the first workspace folder, filled with an example, and opens it. If the
   file already exists, it just opens it.
3. Edit the rules. Delete the examples that don't apply, and be specific.
4. Save. F&O Studio notices the change and restarts Copilot's F&O Studio MCP server so the new rules apply from the
   next request.
5. Commit `.xpp/agent-rules.md` so the rest of the team gets it.

If no folder is open, the command fails with "Open a folder (your repository) first: the rules live in it, so the
whole team shares them."

### The starting template

The file starts with this example, using the placeholder prefix `ABC`:

```markdown
# Team rules for Copilot (F&O Studio)

Copilot reads this file with F&O Studio's own instructions (they are restarted when it changes). Write the rules your
team expects in every change; be specific. Delete the examples that don't apply.

## Naming
- Prefix every new element with `ABC` (tables, classes, EDTs, enums, menu items, security objects).
- Chain of Command classes: `<BaseObject>_ABC_Extension`. Metadata extensions: `<BaseObject>.ABCExtension`.

## Models
- New elements go to the model of the open project; never create elements in another model.

## Code
- Every user-visible text is a label in the label file `ABCLabels`.
- Batch work uses SysOperation (contract, service, controller); no RunBaseBatch.
- No direct SQL; no `doInsert`/`doUpdate` unless the reason is commented.

## Security
- Every new menu item gets View and Maintain privileges, added to the duty `ABC...`.

## Reviews
- Before finishing, run `xpp_analyze_performance` on changed classes and fix every Warning.
```

### Writing good rules

- **Be concrete.** "Prefix new elements with `Contoso`" works; "use good names" doesn't.
- **Name tools and objects.** Rules can refer to F&O Studio agent tools (`xpp_build`, `xpp_check_best_practice`,
  `xpp_analyze_performance`) and to your label file, duties and models by name.
- **Keep it short.** The rules are sent with every new MCP session; only the first 20,000 characters are used.
- **Make them stricter, not looser.** The rules are added after F&O Studio's built-in instructions, with the note
  "follow them where they are stricter than the rules above". They refine the built-in rules; they can't switch off
  safety rules such as writing only to your own models.

Example for a team using the prefix `Contoso`:

```markdown
# Team rules for Copilot

## Naming
- Prefix every new element with `Contoso`.
- CoC classes: `<BaseObject>_Contoso_Extension`, e.g. `SalesFormLetter_Contoso_Extension`.
- Table extensions: `<BaseTable>.ContosoExtensions`, e.g. `CustGroup.ContosoExtensions`.

## Models
- Business logic goes to model `ContosoExtensions`; reports to `ContosoReports`.

## Code
- Every user-visible text is a label in `ContosoLabels`.
- Validation errors use `checkFailed` and return false; never throw from `validateWrite`.
- Batch jobs use SysOperation and run in batch by default.

## Security
- Every new display menu item gets a View privilege and a Maintain privilege, added to the duty `ContosoSalesMaintain`.

## Before finishing
- `xpp_build` without errors or warnings in our elements, then `xpp_check_best_practice`.
```

## How it works

1. [src/teamRules.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/teamRules.ts) creates the file from the
   template in the first workspace folder.
2. [src/mcpProvider.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/mcpProvider.ts) registers Copilot's MCP
   server. When it builds the server definition, it looks for `.xpp/agent-rules.md` in each workspace folder in order
   and uses the first one found, passing it as `--rules <file>`.
3. A file watcher on `**/.xpp/agent-rules.md` reacts to create, change and delete. The server definition's version
   includes the file's modification time, so a change makes VS Code restart the MCP server with the new rules.
4. The server ([server/McpStdioServer.cs](https://github.com/nazmolla/xpp-vscode/blob/main/server/McpStdioServer.cs))
   reads the file (up to 20,000 characters) and appends it to the instructions it returns on the MCP `initialize`
   request, after its built-in system prompt, under the heading:

```text
== TEAM RULES (from <workspace folder>/.xpp/agent-rules.md; follow them where they are stricter than the rules above) ==
```

5. The **X++** output channel logs the server start, including the rules file, e.g.
   `X++ MCP server: config ..., project ..., team rules C:\Repos\ContosoFO\.xpp\agent-rules.md`.

The rules are not enforced by code: they are instructions the model follows. What the server does enforce (own models
only, all-or-nothing writes, the [Copilot scope](Copilot-Checkpoints-and-Scope)) applies regardless of the rules.

## Limitations

- Only the first workspace folder that has `.xpp/agent-rules.md` is used; rules files in other folders of a
  multi-root workspace are ignored.
- Only the first 20,000 characters are read.
- The rules reach Copilot through the F&O Studio MCP server's instructions. A Copilot session that does not use that
  server (or an MCP server started outside VS Code without `--rules`) doesn't see them.
- Rules guide the model; they are not validated. Use [Review My Changes](Review-My-Changes), the
  [F&O Code Reviewer](Agents-for-Developers#fo-code-reviewer) and [Best Practice Checks](Best-Practice-Checks) to
  check the result.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Open a folder (your repository) first..." | No workspace folder is open | Open the repository folder or a D365FO project. |
| Copilot ignores a rule you just added | The chat session started before the change, or the file was not saved | Save the file and start a new chat; check the **X++** output channel for the "team rules" log line. |
| The output line shows no team rules | The file is not at `.xpp/agent-rules.md` directly under a workspace folder | Move it there (exact folder and file name). |
| Rules near the end of a long file are ignored | The file is longer than 20,000 characters | Shorten it; put the most important rules first. |

## Related

- [Copilot Agents](Copilot-Agents)
- [Agents for Developers](Agents-for-Developers)
- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Open Team Repository](Open-Team-Repository)
- [Scenario: Set Up ALM for a Team](Scenario-Set-Up-ALM-for-a-Team)
