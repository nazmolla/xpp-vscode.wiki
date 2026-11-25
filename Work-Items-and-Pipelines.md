# Work Items and Pipelines

Three commands connect your X++ work to Azure Boards and to your build pipelines: **Link Work Item…** puts a work item
mention into the commit message, **Open Work Item…** opens a work item in Azure Boards, and **Open Pipelines** opens the
repository's Azure Pipelines or GitHub Actions. **Review My Changes** then lists the work items your branch mentions,
so the pull request summary names them. None of them needs a token or an API call.

## When to use it

- Every commit that belongs to a work item: link it, so the commit and the pull request show up on the work item.
- When you pick up a work item number from a review comment or a commit and want to read it.
- After a push, to check the team's build.

## Before you start

- A Git repository with an `origin` remote on Azure DevOps or GitHub (forms in
  [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration)).
- The workspace folder, or one of your custom models, inside that repository.
- Work items in Azure Boards. On GitHub, the repository connected to Azure Boards (the Azure Boards app), so `AB#`
  mentions link.

## How to use it

### Link Work Item…

Where: command palette (**F&O Studio: Link Work Item…**) or the **Dynamics 365** view, **Deploy** group (marked
"Azure Boards").

1. Stage or write your changes as usual.
2. Run **Link Work Item…**.
3. In the **Link work item** box, enter the Azure Boards work item ID (digits only, up to nine). Anything else shows
   "A work item number."
4. F&O Studio adds the mention to the commit message box of VS Code's Source Control view and opens that view:
   - Azure Repos: `#123`
   - GitHub: `AB#123`

   If the box is empty, the message becomes `#123 ` (mention and a space) so you can type after it. If it already holds
   text, the mention is appended after a space: `Validate customer group on CustTable #123`. If the message already
   contains the mention, nothing is added.
5. Write or finish the message and commit.

If VS Code's Git extension has no open repository, the mention is copied to the clipboard and you see
"#123 is on the clipboard: add it to your commit message."

Example commit messages:

```text
Add ContosoOrderStatus to SalesTable #4711
Wrap SalesFormLetter.run for order status update AB#4711
```

### Open Work Item…

Where: command palette (**F&O Studio: Open Work Item…**).

1. Run the command and enter the work item ID in the **Open work item** box.
2. On Azure Repos, the work item opens in the browser at
   `https://dev.azure.com/<org>/<project>/_workitems/edit/<id>`.
3. On GitHub, F&O Studio cannot know the Azure DevOps project, so it shows "The repository is on GitHub: open the work
   item from Azure Boards (AB# mentions link there)."

### Open Pipelines

Where: command palette (**F&O Studio: Open Pipelines**) or the **Dynamics 365** view, **Deploy** group.

- Azure Repos: opens the project's pipelines, `https://dev.azure.com/<org>/<project>/_build`.
- GitHub: opens the repository's Actions page filtered on the current branch,
  `https://github.com/<owner>/<repo>/actions?query=branch:<branch>`. In a detached `HEAD` the filter is left out.

The command opens a page only. It does not start, queue or watch a run; F&O Studio has no pipeline of its own (see
[Build Automation and Pipelines](Build-Automation-and-Pipelines)).

### Work items in Review My Changes

**Review My Changes** asks for the branch to compare with (proposed: `xpp.git.baseBranch`, else `main`). With a base
branch, it reads the messages of all commits between that branch and `HEAD` and collects every `#<number>` and
`AB#<number>`. The report then has a **Work items** line, for example:

```markdown
**Work items:** #4711, #4720
```

When no commit names a work item, the line says "none named in the commit messages (Link Work Item… adds one)." and
the finding is a warning in the Results view. With an empty base branch (uncommitted changes only) no work items are
listed. Copy the report with **Copy Report as Markdown** in the Results view and paste it into the pull request
description. See [Review My Changes](Review-My-Changes).

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.git.baseBranch` | empty | Proposed base branch in **Review My Changes**, whose commits are searched for work item mentions. |

## How it works

[src/devops.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/devops.ts):

1. **Find the repository.** The workspace folders first, then the real folders of your custom models; the first folder
   where `git rev-parse --show-toplevel` succeeds is the repository.
2. **Read the host.** `git remote get-url origin`, parsed into Azure DevOps (`https://dev.azure.com/<org>/<project>`)
   or GitHub (`https://github.com/<owner>/<repo>`).
3. **Link Work Item…** gets VS Code's Git extension API (`vscode.git`, version 1), picks the repository with the same
   root (or the first one) and writes to its commit message box. Then it runs `workbench.view.scm`.
4. **Open Work Item…** and **Open Pipelines** build the URL and open it with `vscode.env.openExternal`. **Open Pipelines**
   reads the branch with `git rev-parse --abbrev-ref HEAD`.
5. **Work items for the review:** `git log --format=%B <base>..HEAD`, all mentions collected, duplicates removed,
   sorted by number.

No Azure DevOps or GitHub API is called and no token is used.

The agent **F&O Release Notes** uses the same information (changed elements from `xpp_diff_changes`, commit messages
and the work items they name) to write user-facing release notes.

## Limitations

- F&O Studio does not read work item titles or states, and cannot check that a work item exists.
- Only Azure Boards work items. GitHub issue references (`#123` on a GitHub repository) are counted by Review My Changes
  but **Link Work Item…** always writes `AB#` on GitHub.
- **Open Work Item…** does not work for GitHub repositories.
- **Open Pipelines** opens the Azure Pipelines list unfiltered; filtering by branch is GitHub-only.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "The workspace is not in a Git repository with an Azure DevOps or GitHub origin." | No repository found, or the `origin` remote is not on `dev.azure.com`, `*.visualstudio.com` or `github.com`. | See [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration). |
| "A work item number." | The ID contains something other than digits. | Enter only the number, without `#` or `AB#`. |
| Review My Changes says "none named in the commit messages" | No commit on the branch has a mention, or the base branch was left empty. | Amend or add a commit with **Link Work Item…**, or enter a base branch. |
| The commit is not shown on the work item | GitHub repository not connected to Azure Boards, or the commit is not pushed yet. | Connect the repository to Azure Boards; push the branch. |

## Related

- [Azure DevOps and GitHub Integration](Azure-DevOps-and-GitHub-Integration)
- [Review My Changes](Review-My-Changes)
- [Results View](Results-View)
- [Build Automation and Pipelines](Build-Automation-and-Pipelines)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Scenario: From Work Item to Deployed Change](Scenario-From-Work-Item-to-Deployed-Change)
