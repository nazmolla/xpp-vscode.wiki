# Scenario: Work safely with Copilot

This walkthrough is for developers who let Copilot agents change X++ metadata and code, and for leads who want the
team to do so with control. At the end you know how to set the rules before the agent starts, limit what it may
change, watch every tool call, review the result like any other change, and undo the whole session with one command
when you don't like it.

Copilot works on real metadata through F&O Studio's agent tools: it reads, creates, extends and builds elements through
the metadata API, the same way the designers do. That is what makes it useful, and why the guard rails below matter.

## The situation

You ask the **F&O Developer** agent to add a field **Credit review required** to customer groups and show it on the
customer group form:

- a table extension `CustGroup.ContosoExtensions` with the field `ContosoCreditReviewRequired`;
- a form extension `CustGroup.ContosoExtensions` with the control;
- a label in your label file `ContosoLabels`;
- added to your project `ContosoCustomerCredit`.

The project also holds other work in progress that the agent must not touch. You want to see what the agent does, and
to be able to undo it all if the result is wrong.

## What you need

- GitHub Copilot in VS Code, in agent mode. The F&O Studio tools are registered automatically (see
  [MCP Agent Tools](MCP-Agent-Tools)).
- A D365FO project open (the scope and the checkpoint use it), in a Git repository.
- Your team's naming rules, if you have them.
- A development environment. The agents change data, setup or metadata only after you allow it, and only in
  development, sandbox or build environments, never in production.

## Step by step

### Phase 1: Give the agent your team's rules

1. Run **Create Team Rules for Copilot** (Dynamics 365 view > Copilot, or the command palette). It creates
   `.xpp/agent-rules.md` in the first workspace folder (your repository) and opens it. If the file exists it just opens
   it. See [Team Rules](Team-Rules).
2. Replace the template's examples with your rules. The template has sections for Naming, Models, Code, Security and
   Reviews, for example:

   ```markdown
   ## Naming
   - Prefix every new element with `Contoso` (tables, classes, EDTs, enums, menu items, security objects).
   - Metadata extensions: `<BaseObject>.ContosoExtensions`.

   ## Code
   - Every user-visible text is a label in the label file `ContosoLabels`.
   - Batch work uses SysOperation (contract, service, controller); no RunBaseBatch.

   ## Security
   - Every new menu item gets View and Maintain privileges.
   ```

3. Commit the file: everyone who opens the repository gets the same rules. F&O Studio passes the file to the agent
   tools' server, which adds it after its own instructions ("follow them where they are stricter"). When the file
   changes, the server restarts with the new rules.

### Phase 2: Choose the right agent

1. Open Copilot chat, switch to agent mode, and pick an agent in the agent picker. For this change pick **F&O
   Developer**. See [Copilot Agents](Copilot-Agents).
2. Read-only agents (**F&O Code Reviewer**, **F&O Solution Designer**, **F&O Code Archaeologist**, the Security,
   Performance, Upgrade and Support agents, and most functional agents) never create, change or delete elements,
   files, data or setup, and never build or deploy. Start with one of them when you only want advice.
3. Agents that may change things (**F&O Developer**, **F&O Test Engineer**, **F&O Report Developer**, **F&O Report
   Builder**, **F&O Workflow & Events**, **F&O Release Manager**, **F&O Integration**, **F&O Setup Advisor**,
   **F&O Data Migration**) do it only after you allow that change. When they don't know what kind of environment it is,
   they ask, and treat an unknown environment as production.

### Phase 3: Limit what the agent may change

1. Run **Set Copilot Scope…**. It offers:
   - **The Project's Elements**: the project's elements, plus new elements Copilot creates;
   - **Pick Elements…**: some of the project's elements (multi-select), plus new elements Copilot creates;
   - **No Limit**: Copilot may change any element of your models (the default).
2. For this change choose **Pick Elements…** and select nothing but the elements the change may touch (for example the
   existing label file). New elements the agent creates are allowed and join the scope.
3. A lock icon appears in the status bar; its tooltip says how many elements Copilot may change.
4. The agent tools' server enforces the scope on every write. A write to an element outside it is refused with a
   message the agent sees: the element "is outside the elements the user allows Copilot to change (F&O Studio: Set
   Copilot Scope)", with the allowed list. The agent then has to ask you.
5. Independently of the scope, writes are always limited to your own models, every write is all or nothing, and an
   existing name is never overwritten. Deleting through the agent works only on your own models and checks where-used
   first. See [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope) and [Security Model](Security-Model).

### Phase 4: Start a checkpoint

1. Run **Start Copilot Checkpoint** (Dynamics 365 view > Copilot > Start Checkpoint, or click the scope's status bar
   item when it shows). F&O Studio copies the project file and your models' label files, and from now on the server
   keeps each element's state before Copilot's first change to it.
2. The status bar shows a history icon with the number of elements Copilot changed since the checkpoint. It updates
   every few seconds.
3. If a checkpoint is already open, you can **Keep Its Changes and Start a New One**.

### Phase 5: Let the agent work, and watch it

1. Ask for the change:

   > Add a Yes/No field "Credit review required" to customer groups and show it on the customer group form, in the
   > General group. Follow our team rules. Plan first and wait for my OK.

2. Read the plan. A good plan names the standard precedent for each element, the elements to create or extend with
   their names, labels and security. Reply with changes or OK.
3. Open the **Copilot Activity** view (F&O Studio panel). It lists every tool call, newest first: tool, element, time,
   duration; a search icon for reads, an edit icon for writes, an error icon for failures. Hover for the arguments.
   See [Copilot Activity](Copilot-Activity).

   ![Copilot Activity view](images/copilot-activity.png)

4. After each successful write, a notification says "Copilot changed CustGroup.ContosoExtensions (TableExtension)."
   (or created, deleted) with **View Changes** and **Open**. **View Changes** opens a diff of the element file before
   Copilot's change and now. Clicking a write in the Activity view does the same.
5. VS Code also asks you to approve tool calls, depending on your Copilot settings. Two F&O Studio tools have their own
   rules:
   - database queries (`xppQueryData`) show the read-only SELECT and wait for your confirmation; the agent never sees
     the credentials;
   - the deployable package tool (`xpp_package`) creates a zip only when you asked; it never deploys. A separate
     `xpp_deploy` tool can upload locally built package(s) to the connected UDE or synchronize its database, but VS Code
     first asks you to confirm the resolved action. It uploads nothing on cloud-hosted or VHD environments; local database
     sync is a full SyncEngine sync.
6. If the agent runs tests or you start a check in the running app while your build is newer than the last deploy,
   F&O Studio warns that the environment still runs the deployed code.

### Phase 6: Review the result like any change

1. Click the checkpoint item in the status bar (**Copilot Checkpoint…**). It lists the elements Copilot changed (an add
   icon marks new ones). Pick one to open its designer.
2. Read the code and metadata yourself: the [Element Designer](Element-Designer), the
   [Form Designer and Preview](Form-Designer-and-Preview) for the new control, the [Label Editor](Label-Editor) for the
   label.
3. Run **Build Project** and **Run Best Practice Checks on Project**. The agent should already have built until there
   were no errors or warnings in its elements, but check it yourself.
4. Run **Review My Changes**: Chain of Command wrappers without `next`, best practice, performance. See
   [Review My Changes](Review-My-Changes).
5. Optional: ask the **F&O Code Reviewer** for a second opinion (the F&O Developer's handoff **Review the changes**).
6. Optional (preview): after deploying, **Verify Changes in the Running App (Copilot)** builds check steps from the
   changed elements and runs them read-only through the Dynamics 365 ERP MCP server. See
   [Verify Changes in Running App](Verify-Changes-in-Running-App).

### Phase 7: Keep or revert

- **Keep:** run **End Copilot Checkpoint (Keep Changes)**. It asks "Keep Copilot's changes and end the checkpoint? They
  can no longer be reverted here (only through Git)." Choose **End Checkpoint**, then commit to Git.
- **Revert:** run **Revert Copilot Changes Since the Checkpoint…**. A dialog lists what happens (Restore or Delete per
  element) and warns that the project file and label files go back to their state at the checkpoint, including your
  own changes to them since. Confirm **Revert**. Changed elements are restored through the metadata API, new ones are
  deleted, and the project and label files are copied back. If the revert fails, the checkpoint stays open and the
  message names the element.
- Either way, the scope stays until you change it with **Set Copilot Scope…** > **No Limit**.

### Phase 8: Keep the history clean

1. Use **Clear Copilot Activity** when you start a new task, so the view shows only the current session.
2. Commit in small steps. A checkpoint covers one session; Git covers everything else. **View History** on an element
   shows its commits with diffs. See [Element History](Element-History).

## Doing it with Copilot

This page is about Copilot itself, so here are prompts that keep a session safe.

Before writing:

- "Plan the change first: list every element you will create or extend, with names, labels and the standard precedent
  you follow. Don't create anything until I say OK." (F&O Developer)
- "Read CustGroup and its form layout and tell me where the field fits. Don't change anything." (F&O Developer or
  F&O Code Archaeologist)

While writing:

- "Build after every element and fix every error and warning in your elements before you continue."
- "Only change elements of the project ContosoCustomerCredit. If you need anything else, ask me." (the scope enforces
  it anyway)

After writing:

- "Summarize what you changed: element, member, why; and what is left for me (deploy, database sync, security
  assignment)." The F&O Developer's output includes this by design.
- Handoff **Review the changes** to the F&O Code Reviewer, or **Write tests** to the F&O Test Engineer.

What the F&O Developer uses:

| Purpose | Tools |
| --- | --- |
| Understand the standard elements | `xpp_find_object`, `xpp_read_object`, `xpp_get_form_layout`, `xpp_find_examples`, `xpp_get_guide` |
| Create and change, through the metadata API | `xpp_create_object`, `xpp_update_object`, `xpp_create_label`, `xpp_add_to_project` |
| Prove it works | `xpp_build`, `xpp_check_best_practice`, `xppRunTests` |
| Show you the result | `xppOpenElement` |

Every call shows in Copilot Activity; every write respects the scope and is recorded in the checkpoint.

## Checklist

- [ ] Team rules in `.xpp/agent-rules.md`, committed.
- [ ] The right agent picked; a read-only agent when you only want advice.
- [ ] Copilot scope set to the elements the task may touch.
- [ ] Checkpoint started before the first write.
- [ ] Plan reviewed before the agent creates elements.
- [ ] Copilot Activity open; each write's diff looked at.
- [ ] Build, best practice and Review My Changes run by you.
- [ ] Checkpoint ended (keep) and committed, or reverted.
- [ ] Scope reset when the task is done.

## Related

- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope), [Copilot Activity](Copilot-Activity),
  [Team Rules](Team-Rules)
- [Copilot Agents](Copilot-Agents), [Agents for Developers](Agents-for-Developers),
  [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [MCP Agent Tools](MCP-Agent-Tools), [Agent Tools: Metadata](Agent-Tools-Metadata), [Security Model](Security-Model)
- [Review My Changes](Review-My-Changes), [Verify Changes in Running App](Verify-Changes-in-Running-App),
  [Element History](Element-History)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End),
  [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
