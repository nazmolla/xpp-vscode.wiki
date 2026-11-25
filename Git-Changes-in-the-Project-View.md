# Git Changes in the Project View

The project view marks every element of your models that differs from Git with Git's own change letter and colour:
**M** modified, **A** added, **D** deleted, **R** renamed. The same marks appear on the tabs of X++ code views. With a
base branch set, the marks also include what your branch changed since it left that branch, so you see the whole
change set of a pull request in the project, not only what is still uncommitted. Visual Studio's Solution Explorer
shows similar source control glyphs on project items.

## When to use it

- While you work: see at a glance which elements of the project you already touched.
- Before you commit: check that only the elements you meant to change are marked.
- Before a pull request: with `xpp.git.baseBranch` set, see every element the branch changed.

## Before you start

- A D365FO project open (**Open D365FO Project…**), so the project view lists its elements.
- The project's model in a Git working tree (directly, or through a junction from the custom metadata folder; see
  [Source Control for X++](Source-Control-for-XPP)).
- Git on the `PATH`.

## How to use it

1. Open the project. The **project view** lists the elements by folder.
2. Change an element (designer, code view, agent tool) and save it. The element's line gets a coloured letter at its
   right edge, and the name takes Git's colour for that change:

   | Letter | Meaning | Colour (theme) |
   | --- | --- | --- |
   | M | Modified | `gitDecoration.modifiedResourceForeground` |
   | A | Added (new file, also when untracked) | `gitDecoration.addedResourceForeground` |
   | D | Deleted | `gitDecoration.deletedResourceForeground` |
   | R | Renamed | `gitDecoration.renamedResourceForeground` |

3. Hover over the element. The tooltip shows the element type and the change, for example `Class · Modified`. When the
   change is only on the branch (already committed), the tooltip ends with `on this branch`, for example
   `Table · Added on this branch`.
4. Open the element's code view. Its editor tab carries the same letter and colour.
5. To see every changed element in one list, including those not in the project, run **Show Changed Elements** from the
   command palette or the **Dynamics 365** view (**Model and project**). Pick an element to open its designer; deleted
   elements are listed but do not open. See [Show Changed Elements](Show-Changed-Elements).

### Uncommitted only, or the whole branch

| `xpp.git.baseBranch` | Marked elements |
| --- | --- |
| empty (default) | Uncommitted changes in the working tree: modified, staged, untracked. Once you commit, the mark goes away. |
| `main` (or another branch) | Uncommitted changes, plus every element changed between the merge base of `HEAD` and `main` and `HEAD`. Committed changes stay marked until the branch is merged. |

When an element is both changed on the branch and changed again in the working tree, the uncommitted change wins: the
letter is the working tree's and the tooltip has no `on this branch`.

To set the base branch, open the settings (**Options…** in the **Dynamics 365** view) and search for
`xpp.git.baseBranch`, or add it to the workspace settings:

```json
{
  "xpp.git.baseBranch": "main"
}
```

If the base branch exists only as a remote branch on your machine, use its remote name, for example `origin/main`.

## Options and settings

| Setting | Default | Effect |
| --- | --- | --- |
| `xpp.git.baseBranch` | empty | Branch your work is compared with. Empty: only uncommitted changes. Also used by **Show Changed Elements** and as the proposed value in **Review My Changes**. |

## How it works

- `ChangeDecorations` in [src/changes.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/changes.ts) is a VS Code
  file decoration provider. Project view items carry the element's code view URI (`xpp:` scheme) as their resource, so
  the same decoration applies to the project item and to the code view tab
  ([src/project.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/project.ts)).
- The list of changed elements comes from `changedElements(baseBranch)`:
  1. For each of your custom models, resolve the real path of the model folder and find its repository with
     `git rev-parse --show-toplevel`.
  2. Run `git status --porcelain --untracked-files=all -- <model path>`. Untracked files (`??`) count as added; for
     renames the new path is used.
  3. With a base branch: `git merge-base HEAD <base>`, then `git diff --name-status <merge base> HEAD -- <model path>`.
  4. Keep only paths of the form `<AxType>/<Name>.xml` directly under the model folder; each becomes an element.
- The list is refreshed every 30 seconds and each time you save a document. Only items whose mark changed are redrawn.
- The decorations do not propagate to the folders of the project view (a folder is not marked because one of its
  elements changed).
- Elements are matched by type and name. Every element without a change still gets a tooltip with its type.

## Limitations

- Only elements are marked: the `.rnrproj`, descriptors, label text files and C# files are not. VS Code's Source Control
  view and Explorer show those.
- The Application Explorer does not show change marks; only the project view and code view tabs do.
- Changing `xpp.git.baseBranch` takes effect at the next refresh (within 30 seconds, or when you save a file).
- Elements of standard models are never marked: only custom models in the custom metadata folder are checked.
- Git only. When a `git` command fails in a model folder, that model simply gets no marks; no error is shown.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| No marks at all | The model folder is not in a Git working tree, or `git` is not on the `PATH`. | Run `git rev-parse --show-toplevel` in the model folder (or in the folder its junction points to). Install Git or fix the `PATH`, then reload the window. |
| Committed changes are not marked | `xpp.git.baseBranch` is empty. | Set it to the branch you branched from. |
| Committed changes are not marked although the base branch is set | `git merge-base HEAD <base>` fails: the branch name does not exist locally. | Use `origin/main` (or fetch and create the local branch). |
| Marks appear late | The list refreshes every 30 seconds or on save. | Save the element, or wait for the next refresh. |
| An element shows `A` but you only edited it | The file was never committed (untracked files count as added). | Commit it once; afterwards edits show as `M`. |

## Related

- [Show Changed Elements](Show-Changed-Elements)
- [Review My Changes](Review-My-Changes)
- [Element History](Element-History)
- [Source Control for X++](Source-Control-for-XPP)
- [Branching and Team Workflow](Branching-and-Team-Workflow)
- [D365FO Projects](D365FO-Projects)
