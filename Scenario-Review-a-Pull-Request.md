# Scenario: Review a pull request

This walkthrough is for the developer or lead who reviews a colleague's X++ pull request. A pull request of a D365FO
change is a set of AOT XML files; reading them in a web diff is hard. F&O Studio turns the branch back into elements:
which ones changed, their code in the X++ layout, their history, and the checks Visual Studio would run, plus a few it
wouldn't. At the end you have a review with findings by element and method, ready to post on the pull request.

## The situation

A colleague opened a pull request from `feature/credit-review` into `main` for work item 4711 "Credit review flag on
customers". The description says:

- new field `ContosoCreditReviewRequired` on `CustTable` (table extension) and on the customer form (form extension);
- validation in `CustTable_Contoso_Extension.validateWrite` (Chain of Command);
- new list form `ContosoCustCreditReviewList` with a display menu item and a privilege;
- a change to the role extension `CustInvoiceAccountsReceivableClerk.ContosoExtensions` that adds the privilege.

The team repository is set up on your machine with **Open Team Repository…**, so its packages are linked into your
metadata folder. See [Open Team Repository](Open-Team-Repository).

## What you need

- The team repository cloned and linked (see [Scenario: Onboard to an Existing Codebase](Scenario-Onboard-to-an-Existing-Codebase)).
- VS Code's Git (Source Control view) to check out the pull request branch.
- `xpp.git.baseBranch` set to `main` (or the branch pull requests go into). Review My Changes asks for it otherwise.
- A development environment for building; a UDE if you also want to run the tests.
- Optional: GitHub Copilot for the F&O Code Reviewer agent.

## Step by step

### Phase 1: Check out the branch

1. Commit or stash your own work first. Review My Changes also lists uncommitted changes, and you don't want yours in
   the review.
2. In the Source Control view, check out `feature/credit-review` (or fetch the pull request branch the way your host
   offers).
3. Run **Refresh Application Explorer** so the Application Explorer and designers read the branch's files. If the
   project of the change is in the repository, open it with **Open D365FO Project…**. See [D365FO Projects](D365FO-Projects).

### Phase 2: See what the pull request changes

1. Run **Show Changed Elements**. It lists the elements of your models that differ: committed on the branch since it
   left `xpp.git.baseBranch` (marked `(branch)`) and uncommitted ones. Each shows its type and Git letter: `M`
   modified, `A` added, `D` deleted, `R` renamed. See [Show Changed Elements](Show-Changed-Elements).
2. Compare the list with the pull request description. Things to catch now:
   - an element the description doesn't mention (an accidental change, a leftover test class);
   - a deleted element that something else still uses;
   - a change in a model that the work item has no business touching.
3. In the project view, changed elements carry the same letters and Git colours; the tooltip says "on this branch" for
   committed changes. See [Git Changes in the Project View](Git-Changes-in-the-Project-View).
4. Read the requirement: run **Open Work Item…** and enter `4711` to open it in Azure Boards. For a GitHub repository,
   open it from Azure Boards (`AB#` mentions link there). See
   [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration).

### Phase 3: Run Review My Changes

1. Run **Review My Changes** and accept `main`. Despite the name, it reviews whatever is checked out: the branch since
   it left `main`, plus uncommitted changes. See [Review My Changes](Review-My-Changes).
2. The Results view shows:
   - **Pull request summary**: elements by type (new and deleted marked), the security impact ("... changed; check role
     licenses (Security view > Analyze License) and segregation of duties."), new menu items that need a privilege,
     and the work items named in the branch's commit messages. "none named in the commit messages" is itself a finding
     if your team links every commit.
   - **Chain of Command**: wrappers that don't call `next`. `CustTable_Contoso_Extension.validateWrite` must call
     `next validateWrite()`; skipping it is only allowed for `[Replaceable]` methods.
   - **Best practice and compiler**: xppbp results for the changed elements and the errors and warnings in Problems.
   - **Performance**: static performance warnings in changed classes, tables, forms and data entities, including data
     entity readiness.
3. Click a finding to open the element at the method and line. See [Results View](Results-View).

### Phase 4: Read the changes element by element

1. Open each changed element from Show Changed Elements or the project view. Classes open in the X++ code view (the
   declaration with the methods inside the braces, as Visual Studio shows them); other elements open in the element
   designer, where an extension shows the base element's nodes and its own nodes in bold. See
   [X++ Code View](XPP-Code-View) and [Element Designer](Element-Designer).
2. Right-click a changed element and choose **View History**. Pick a commit to see its change as a code diff (classes,
   tables, forms) or a metadata diff. Item buttons compare a commit with the current version or show the metadata (XML)
   changes. "Uncommitted changes" shows the working tree. See [Element History](Element-History).
3. For metadata that has no code (the role extension, the menu item), use **View History** with the metadata view, or
   **Compare Metadata…** against another element. See [Compare Code and Metadata](Compare-Code-and-Metadata).
4. Check the impact of changed methods:
   - **Find All References** (`Shift+F12`) on a changed method shows its callers from the cross-reference database.
     See [Find All References](Find-All-References).
   - **Go to Implementations** (`Ctrl+F12`) on `CustTable.validateWrite` shows every wrapper and handler, including
     those of other models. Two models wrapping the same method can interfere. See
     [Implementations and Chain of Command](Implementations-and-Chain-of-Command).
   - Code lens above the methods shows references, overrides, Chain of Command classes and handlers. See
     [Code Lens](Code-Lens).
5. For the form extension, open the form designer of `CustTable` and look at the preview with **Show hidden controls and
   markers**: it outlines what extensions added. Check that the new control sits where the description says. See
   [Form Layout and Form Extensions](Form-Layout-and-Form-Extensions).

### Phase 5: Build and run the checks yourself

1. Run **Build Model** on the changed model. The pull request must build on a clean machine, not only on the author's.
   See [Build Project and Model](Build-Project-and-Model).
2. Run **Find Security Gaps** on the model: the new menu item must be in a privilege, the privilege in a duty or role.
   See [Find Security Gaps](Find-Security-Gaps).
3. Because a role extension changed, run **Analyze License** on `CustInvoiceAccountsReceivableClerk` (Security view or
   Application Explorer) and **Check Segregation of Duties** on it. A new privilege can raise the license every user of
   the role needs. See [Analyze License](Analyze-License) and [Segregation of Duties](Segregation-of-Duties).
4. Run **Upgrade Readiness** on the model when the branch adds wrappers or extensions: its **Collisions with other
   models** section finds the same field, control or method changed by another model. See
   [Upgrade Readiness](Upgrade-Readiness).
5. Optional: deploy the branch to your UDE and run the project's tests (**Run Tests** or the Test Explorer). See
   [Run Tests](Run-Tests).
6. Open the pull request's pipeline with **Open Pipelines** (Azure Pipelines of the project, or the GitHub Actions of
   the branch) to see whether the CI build passed. F&O Studio opens the page; it doesn't run pipelines. See
   [Work Items and Pipelines](Work-Items-and-Pipelines).

### Phase 6: Write the review

1. In the Results view, use **Copy Report as Markdown** on the Review My Changes report.
2. Post your findings on the pull request in Azure DevOps or GitHub. F&O Studio doesn't post review comments itself.
3. Order findings by severity and name the element and method in each. Example:

   | Severity | Element and method | Finding | Fix |
   | --- | --- | --- | --- |
   | Blocker | `CustTable_Contoso_Extension.validateWrite` | never calls `next validateWrite()`: standard validation is skipped | call `next` first and combine the results |
   | Major | `ContosoCustCreditReviewList` (display menu item) | in no privilege | add to `ContosoCustCreditReviewListView` |
   | Minor | `CustTable.ContosoExtensions` (form extension) | hard-coded caption | use a label |

4. When you are done, switch back to your branch and run **Refresh Application Explorer**.

### What to look at per kind of change

| Change in the pull request | What to check | Where in F&O Studio |
| --- | --- | --- |
| Chain of Command class | calls `next`; logic before or after `next` is in the right place; no other model wraps the same method in a conflicting way | Review My Changes (Chain of Command), Go to Implementations, Upgrade Readiness (collisions) |
| Table extension | new fields have labels and EDTs; indexes and relations make sense; a database sync is needed | Element designer, Analyze Performance (missing indexes, cache settings) |
| Form extension | control placement; data source of the new control; no hidden duplicates | Form designer preview with markers, Find Event Handlers |
| New table or form | `find`/`exist`, table group, cache lookup, form pattern | Element designer, Best practice checks, Quick fixes |
| Menu item | in a privilege with the right grant | Who Can Access, Find Security Gaps |
| Role, duty or privilege | license impact; segregation of duties | Analyze License, Check Segregation of Duties, Security Report… |
| Data entity | public names, keys, staging fields, mandatory fields, set-based processing | Review My Changes and Analyze Performance (data entity readiness) |
| Labels | no hard-coded text; translations present | Find Labels…, Translate Missing Labels… |
| Deleted element | nothing else still uses it | Find References before you approve |

See [Element Designer](Element-Designer), [Who Can Access](Who-Can-Access), [Analyze Performance](Analyze-Performance)
and [Label Tools](Label-Tools).

## Doing it with Copilot

Pick **F&O Code Reviewer** in the agent picker. It is read-only: it never creates, changes or deletes elements and
never builds or deploys.

> Review the changes on this branch against main. Focus on the Chain of Command wrapper and the security changes.

What it does:

| Step | Tool |
| --- | --- |
| Lists the changed elements against `main` (or the branch you name) | `xpp_diff_changes` |
| Reads each changed element | `xpp_read_object` |
| Best practice and static performance on the changed elements | `xpp_check_best_practice`, `xpp_analyze_performance` |
| Obsolete API use when the model calls obsolete APIs | `xpp_find_deprecations` |
| Security gaps for new menu items, forms and services | `xpp_analyze_security` with `op=gaps` |
| Team rules | `.xpp/agent-rules.md`, added to its instructions |

It also checks by hand what the tools miss: Chain of Command wrappers that don't call `next`, logic in the wrong layer,
set-based operations that fall back to row by row, missing `ttsbegin`/`ttscommit`, hard-coded text instead of labels,
missing `find`/`exist`.

Its answer: findings by severity (Blocker, Major, Minor) with element and method, problem, impact and fix; then what is
good, and what it couldn't verify. No style nitpicks.

More prompts:

- "Write a pull request summary of this branch for the reviewers: what changed, why, the security impact and the test
  focus."
- "Does anything in this branch change the license of a standard role?" (then switch to **F&O Security & License**)
- "Are there other models that wrap CustTable.validateWrite, and could they conflict with ours?"

Handoffs:

- **Fix the findings** switches to **F&O Developer** (on the author's machine, with a checkpoint; see
  [Scenario: Work Safely with Copilot](Scenario-Work-Safely-with-Copilot)).
- **Prepare the release** switches to **F&O Release Manager** once the review is done.

## Checklist

- [ ] Own work committed or stashed; pull request branch checked out; Application Explorer refreshed.
- [ ] Show Changed Elements matches the pull request description.
- [ ] Work item read; commits name it.
- [ ] Review My Changes: no wrapper without `next`, no best practice errors, performance warnings understood.
- [ ] Each changed element read; history and diffs looked at.
- [ ] Impact checked: references, other wrappers, form layout.
- [ ] Build Model succeeds on your machine.
- [ ] Security: no gaps; license and segregation of duties checked for changed roles.
- [ ] CI pipeline passed.
- [ ] Findings posted by severity with element and method.

## Related

- [Review My Changes](Review-My-Changes), [Show Changed Elements](Show-Changed-Elements), [Results View](Results-View)
- [Element History](Element-History), [Compare Code and Metadata](Compare-Code-and-Metadata),
  [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Find All References](Find-All-References), [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Find Security Gaps](Find-Security-Gaps), [Analyze License](Analyze-License), [Upgrade Readiness](Upgrade-Readiness)
- [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration),
  [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Scenario: Prepare and Ship a Release](Scenario-Prepare-and-Ship-a-Release)
