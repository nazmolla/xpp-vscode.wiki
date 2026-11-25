# Element History

**View History** lists the Git commits that changed an element's metadata file and opens each change in VS Code's diff editor. For elements with code it shows the X++ code of each version laid out like the code view, so you compare code, not XML. It is the VS Code counterpart of Visual Studio's **View History** on an element under source control.

## When to use it

- Find out when and why a method of your class changed, and who changed it.
- Compare an element as it is now with how it was in a commit (before a regression).
- Review your uncommitted changes to one element before you commit.
- See metadata changes (properties, fields, controls) of an element without code, such as a table extension or a menu item.

For all changed elements of your models at once, use [Show Changed Elements](Show-Changed-Elements) or [Review My Changes](Review-My-Changes).

## Before you start

- The element's model folder must be in a Git repository. Model folders are often junctions (or symbolic links) into the repository; F&O Studio follows them to the real path.
- Git must be installed. F&O Studio uses the Git that VS Code uses (the `git.path` setting), or `git` on `PATH`.
- View History is offered on elements of your own models. Standard elements are not under your source control.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Application Explorer | Right-click an element of your model > **View History** |
| D365FO Project view | Right-click an element > **View History** |
| Element Designer | Right-click the root node of an element of your model > **View History** |
| X++ code view | Right-click in the editor > **View History** |
| Command Palette | **F&O Studio: View History**, then type at least 3 characters of the element name and pick it |

### Steps

1. Right-click the element, for example your class `ContosoOrderStatusService`, and choose **View History**.
2. A picker titled **History of ContosoOrderStatusService (Class)** opens. It lists:
   - **Uncommitted changes** (`working tree`) at the top, when the file has changes that are not committed;
   - every commit that changed the file, newest first (up to 500): the commit subject, then the author and date, then the first 8 characters of the commit hash.
3. Type to filter by subject, author, date or hash.
4. Pick a commit to see what that commit changed: a diff between the parent commit and the commit, titled `ContosoOrderStatusService (1a2b3c4d: Add status check)`.
5. Pick **Uncommitted changes** to see a diff between `HEAD` and the file on disk, titled `ContosoOrderStatusService (HEAD ↔ working tree)`.

### Buttons on each commit

| Button | Shown for | What it shows |
|---|---|---|
| **Compare with the current version** | Every commit | The commit's version against the current file on disk: `<name> (<hash> ↔ current)` |
| **Show the metadata (XML) changes** | Elements with code, on commits and on **Uncommitted changes** | The same change as XML instead of X++ code |

### Code or XML

- **Elements with code** (classes, tables, forms, views, data entities, queries, maps) open as X++ code. Pick the commit for the code change, or use **Show the metadata (XML) changes** for the XML.
- **Other elements** (EDTs, enums, extensions without code, menu items, security objects...) always open as XML.

### How a code version is laid out

Each version's code is rebuilt from that version's metadata file:

1. The class declaration and the element's own methods, laid out like the [X++ Code View](XPP-Code-View) (declaration, methods inside the class body, closing brace).
2. Then the methods of nested nodes (form data sources, their fields, controls), grouped under a comment with the names of the nodes that contain them, for example a form data source `ContosoOrderTable`:

```xpp
public class ContosoOrderForm extends FormRun
{
    public void init()
    {
        super();
    }

}
// ContosoOrderTable
    public void initValue()
    {
        super();
    }
```

Both sides of every diff are rebuilt the same way, including the current version, so only real changes show up.

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `git.path` (VS Code's Git setting) | empty | The Git executable View History runs; empty uses `git` on `PATH` |

View History has no settings of its own.

## How it works

- [src/history.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/history.ts) registers the command and a read-only document provider for the scheme `xpphistory`.
- **Finding the file.** F&O Studio looks for `<model folder>\<AxType>\<Name>.xml` in your models first, then in the others. It resolves the real path (`realpath`) because model folders are often junctions into the repository, then asks Git for the repository root (`git rev-parse --show-toplevel`).
- **Commits.** `git log -n 500 --format=<hash, parents, author, date, subject> -- <file>` lists the commits; `git status --porcelain -- <file>` tells whether there are uncommitted changes.
- **Versions.** Each side of a diff is a URI `xpphistory:/<ref>/<path in repository>?<repository root>#<code|xml>`. `<ref>` is a commit hash, `HEAD`, `working` (the file on disk) or `empty` (before the first commit). Only these forms are accepted, and paths containing `..` are refused. A commit version is read with `git show <ref>:<path>`.
- **Code view.** For `#code`, the XML's `<SourceCode>` section is parsed: the `<Declaration>`, each `<Method>` with its `<Name>` and `<Source>`, grouped by the names of the nodes that contain them.
- Everything runs locally with Git; the metadata server is not involved.

## Limitations

- Git only. Elements under Team Foundation Version Control (TFVC) have no history in F&O Studio.
- The last 500 commits of the file are listed.
- History follows the file path; a renamed element's commits from before the rename are not listed under its new name.
- The diffs are read-only. To restore an old version, use Git (for example the VS Code Source Control view or `git checkout <commit> -- <file>`), then refresh the designer.
- The code view of a version shows declarations and methods only. Property changes appear in the XML view.
- Standard elements have no **View History** in the tree menus.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *<name> has no Git history yet.* | The file has never been committed and has no changes | Commit it first |
| *<name> is not under Git source control (<folder>).* | The model folder (or its junction target) is not in a Git repository | Put the model in a repository; see [Source Control for X++](Source-Control-for-XPP) |
| *No metadata file found for <name>.* | The element is not in any model folder of the active configuration | Check the environment ([Select Environment](Select-Environment)) |
| An empty side in the diff | That version did not exist (first commit), or Git could not read it | Expected for an added element |
| **View History** is not in the menu | The element is in a standard model | Use it on elements of your models |

## Related

- [Show Changed Elements](Show-Changed-Elements)
- [Review My Changes](Review-My-Changes)
- [Git Changes in the Project View](Git-Changes-in-the-Project-View)
- [Compare Code and Metadata](Compare-Code-and-Metadata)
- [Source Control for X++](Source-Control-for-XPP)
- [Scenario: Review a Pull Request](Scenario-Review-a-Pull-Request)
