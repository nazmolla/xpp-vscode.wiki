# Show Changed Elements

**Show Changed Elements** lists the elements of your models that differ from Git: what you have not committed yet and,
if you set a base branch, everything the current branch changed since it left that branch. It works on element level
(a class, a table extension, a privilege), not on XML files, so you see your change set the way you think about it.
The same list drives the Git change marks in the project view and on code view tabs, and it is the input of
[Review My Changes](Review-My-Changes). Visual Studio has no direct equivalent; there you read the file list of Team
Explorer or Git Changes.

## When to use it

- Before you commit or open a pull request, to see which elements you touched.
- When you come back to a branch and want to know what is on it.
- To jump to a changed element quickly: pick it in the list and it opens.
- To check that an element you expected to change really changed (for example after Copilot edited code).

## Before you start

- Your custom models must be in a Git repository. F&O Studio finds the repository from each model folder. Model folders
  are often junctions (symbolic links) from the custom metadata folder into the repository; F&O Studio resolves the real
  path first, so junctions work.
- `git` must be on the `PATH`. F&O Studio runs the Git command line, not the VS Code Git extension.
- Only your own models are checked (models in the custom metadata folder). Standard and ISV models in the reference
  packages are ignored.
- Optional: set `xpp.git.baseBranch` to the branch your work is compared with (for example `main`).

## How to use it

1. Run **F&O Studio: Show Changed Elements** from the Command Palette, or open the **Dynamics 365** view and click
   **Model and project > Show Changed Elements**.
2. A quick pick opens. Its title is `Changed elements`, or `Changed elements (since main, plus uncommitted)` when a
   base branch is set.
3. Each entry shows:

   | Part | Content | Example |
   |---|---|---|
   | Label | Element name | `ContosoCustGroup_Extension` |
   | Description | Element type without the `Ax` prefix, the Git status letter, and `(branch)` when the change is only committed on the branch | `Class · M (branch)` |
   | Detail | Model name | `ContosoExtensions` |

4. Type to filter. The filter matches the name and the description, so typing `Table` also finds tables and table
   extensions by their type.
5. Press Enter on an entry to open the element's designer. Deleted elements (status `D`) do not open, because they no
   longer exist in the metadata.

If nothing changed, you see the message "No changed elements in your models (they must be in a Git repository)."

### Status letters

The status letters are Git's own:

| Letter | Meaning | Notes |
|---|---|---|
| `M` | Modified | The element XML changed. |
| `A` | Added | New element. Untracked files (`??` in `git status`) count as added. |
| `D` | Deleted | The element XML was removed. |
| `R` | Renamed | The element is listed under its new name. |

When an element is changed both on the branch and in the working tree, the uncommitted status wins and the
`(branch)` suffix is not shown.

## Change marks in the project view and code view tabs

The same change list decorates elements in two places:

- the elements in the project view (the solution view of your D365FO project);
- the tabs of X++ code views (`xpp:` documents).

A changed element gets Git's letter as a badge and Git's colour for that status (the theme colours
`gitDecoration.modifiedResourceForeground`, `gitDecoration.addedResourceForeground`,
`gitDecoration.deletedResourceForeground`, `gitDecoration.renamedResourceForeground`). The tooltip shows the element
type and the status, for example `Class · Modified`, or `Class · Modified on this branch` when the change is only
committed on the branch. Unchanged elements only get the element type as tooltip.

The marks refresh when you save any document and every 30 seconds. See
[Git Changes in the Project View](Git-Changes-in-the-Project-View) for more on the project view marks.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.git.baseBranch` | empty | Branch your work is compared with (e.g. `main`). Show Changed Elements, Review My Changes and the project view change marks then also include what the current branch changed since it left this branch. Empty: only uncommitted changes. |

## How it works

The logic is in [src/changes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/changes.ts)
(`changedElements`), the command in
[src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts).

For each custom model:

1. F&O Studio resolves the model folder's real path (following junctions) and runs
   `git rev-parse --show-toplevel` there to find the repository. A model that is not in a repository is skipped.
2. It runs `git status --porcelain --untracked-files=all -- <model path>` for the uncommitted changes.
3. With a base branch, it runs `git merge-base HEAD <base>` and then
   `git diff --name-status <merge-base> HEAD -- <model path>`. This is what the branch changed since it left the base,
   not the difference with the base branch's current tip, so later commits on the base do not show up as your changes.
4. Each changed path is mapped to an element. Only files of the form `<AxType>/<Name>.xml` directly under the model
   folder count (for example `AxClass/ContosoCustGroup_Extension.xml`). Other files of the model, such as the model
   descriptor, are not elements and are left out.
5. Elements are merged by type and name and sorted by type, then name.

Nothing is cached between calls, except the decorations, which keep the last list to know which marks changed. The
check does not start the metadata server: it only reads Git and the model list.

Copilot agents get the same list through the `xpp_diff_changes` tool (uncommitted changes, plus the branch's changes
with `baseBranch`). See [Agent Tools: Build and Data](Agent-Tools-Build-and-Data).

## Limitations

- Element level only. The list does not show which methods or properties changed; use
  [Compare Code and Metadata](Compare-Code-and-Metadata) or [Element History](Element-History) for that.
- Label files, `.rnrproj` files and other non-element files are not listed.
- Your models must be in Git. Other version control systems (for example TFVC) are not supported.
- If the base branch does not exist locally (for example `main` is only on the remote as `origin/main`),
  `git merge-base` fails and only uncommitted changes are shown. Set `xpp.git.baseBranch` to a name Git can resolve,
  such as `origin/main`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No changed elements in your models (they must be in a Git repository)." | The model folders are not inside a Git repository, `git` is not on the `PATH`, or nothing changed. | Check that `git status` in the model folder works. Commit or link the model folder into a repository (see [Source Control for X++](Source-Control-for-XPP)). |
| Branch changes are missing; only uncommitted changes appear. | `xpp.git.baseBranch` is empty, or Git cannot resolve the branch name. | Set `xpp.git.baseBranch`, for example to `main` or `origin/main`. |
| A changed element is not listed. | The element belongs to a standard or ISV model, or the file is not `<AxType>/<Name>.xml` under the model folder. | Only your own models are checked. |
| Picking an entry does nothing. | The element was deleted (`D`). | Deleted elements cannot be opened. |
| Project view marks are out of date. | The marks refresh on save and every 30 seconds. | Save a file or wait a moment. |

## Related

- [Review My Changes](Review-My-Changes)
- [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Source Control for X++](Source-Control-for-XPP)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [Element History](Element-History)
- [Compare Code and Metadata](Compare-Code-and-Metadata)
- [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
- [Settings Reference](Settings-Reference)
