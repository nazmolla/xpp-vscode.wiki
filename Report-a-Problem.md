# Report a Problem

**Report a Problem…** turns a failure into a GitHub issue for F&O Studio without leaking your code, your customer or
your environment. It builds a short report (versions, environment type, the recent failures and, if you turned it on,
your local command counts), removes paths, URLs, names and quoted text, and shows it to you before anything leaves the
machine. You then decide: file it as an issue with your GitHub account, open it in the browser, or copy it. Nothing is
sent automatically.

## When to use it

- A command fails with an error you did not expect (not a "do this first" message such as "Open a D365FO project
  first.").
- **Connect to Environment…** fails and **Retry** does not help.
- A panel (designer, data panel, report designer) shows an error.
- Something behaves differently from Visual Studio and you want to tell the maintainer.

For messages with a known fix, check [Troubleshooting](Troubleshooting) first.

## Before you start

- Nothing is needed to create and copy the report.
- To file the issue directly, you need a GitHub account. VS Code asks you to sign in to GitHub the first time.
- To open the issue in the browser, you need to be signed in to github.com in your browser.

## How to use it

### Where to find it

| Where | What happens |
| --- | --- |
| **Report Problem** button on an error notification | Starts the report for the command that just failed, with that command's recent failures |
| **Report Problem** button after "Environment setup failed: ..." | Starts the report for the environment setup |
| **Report a Problem…** at the bottom of the **Dynamics 365** view | Starts the report with the latest failures of this session |
| Command Palette: **F&O Studio: Report a Problem…** | Same as above |

Errors from commands show two buttons: **Show Log** opens the X++ output, **Report Problem** starts the report. Errors
from panels, pickers and background work show **Report Problem** only.

### Steps

1. Start the report from one of the places above.
2. **Report a problem (1/2):** an input box asks "What did you do, and what happened? (optional)". Describe the steps in
   a sentence or two, or leave it empty. Press `Escape` to cancel; nothing is created.
3. A Markdown preview of the report opens in an editor. This is exactly what the report contains. You can edit it: add
   detail, or remove anything you do not want to share.
4. **Report a problem (2/2):** a dialog says "this is everything the report contains (paths, URLs, names and quoted text
   are removed). Edit it if you like." Choose one:

   | Button | What happens |
   | --- | --- |
   | **Create GitHub Issue** | Files the issue on `github.com/nazmolla/xpp-vscode` with your GitHub account. VS Code asks you to sign in to GitHub the first time. You then see "Thanks! Issue #... was created." with **Open Issue** |
   | **Open in Browser** | Opens a new issue page on GitHub with the title and the report filled in. You review it and submit it yourself |
   | **Copy to Clipboard** | Copies the report. Paste it wherever you like, for example into an existing issue |
   | Cancel (close the dialog) | Nothing is sent. The preview stays open so you can copy it later |

5. If you edited the preview, the edited text is what is sent or copied.

If the issue cannot be created directly (for example you declined the GitHub sign-in or GitHub refused the request), you
see "The issue could not be created directly (...); it opens in the browser instead." and the browser opens with the
report, as with **Open in Browser**.

Long reports do not fit in a URL. When the report is 6000 characters or longer, **Open in Browser** puts the report on
the clipboard and the issue page says "The report is on the clipboard: paste it here."

## What the report contains

````markdown
## What happened

<your description, or "(not described)">

## Environment

- F&O Studio 0.17.2, VS Code 1.101.0, Windows_NT 10.0.26100
- Environment: unified developer environment, application 10.0.xxxx.xx

## Recent failures

**xpp.buildProject** (10:42:13): <error message>
```
<first 8 lines of the stack trace>
```

## Most used commands (local counts)

- xpp.openObject: 42
- xpp.buildProject: 17
````

| Section | Content |
| --- | --- |
| What happened | Your description from step 2 |
| Environment | F&O Studio version, VS Code version, Windows version; the environment type (unified developer environment or cloud-hosted/VHD, or "none configured") and its application version |
| Recent failures | For the failed command: up to 3 of its recent failures. Otherwise: the last 5 failures of this session. Each with the command ID, the time, the message and the first 8 lines of the stack. "none recorded in this session" when there are none |
| Most used commands | Only when [Usage-Statistics](Usage-Statistics) is on: the 15 most used commands and their counts |

The issue title is the failed command and the start of its message (at most 80 characters), or "Problem report" when no
failure was recorded.

## What is removed

Before you see the report, F&O Studio replaces:

| Found in the text | Replaced with |
| --- | --- |
| Access tokens (JWTs starting with `eyJ`) | `<token>` |
| Long random strings (40 or more letters, digits, `+`, `/`, `_`, `-`), such as keys and SAS signatures | `<secret>` |
| URLs (`http://...`, `https://...`) | `<url>` |
| E-mail addresses | `<email>` |
| GUIDs | `<guid>` |
| User folders (`C:\Users\<name>...`) | `<user folder>` |
| Dataverse and Finance and Operations host names (`*.crm*.dynamics.com`, `*.operations.dynamics.com`, `*.sandbox.operations.dynamics.com`, `*.cloudax.dynamics.com`) | `<environment>` |
| Text in single or double quotes (3 characters or more), such as element names, labels or values in messages | `'…'` or `"…"` |

The removal runs on the whole report, including your description. Element names that are not in quotes (for example in
a stack trace) stay. Read the preview and remove anything else you do not want to share.

## How it works

- Almost every F&O Studio command runs through one wrapper (Launch Debugger, the Infolog commands and Run Tests report their errors their own way). When a command throws, the wrapper writes the error and
  its stack to the X++ output, remembers it in memory, and shows the error with **Show Log** and **Report Problem**.
- Errors outside commands (webview panels, pickers, background tasks, environment setup) are remembered the same way.
- At most 20 failures are kept, in memory only. They are gone when you close the window; they are never written to disk.
- The report reads the active environment the same way the rest of the extension does (registry and `XPPConfig`), only
  for its type and application version.
- **Create GitHub Issue** asks VS Code for a GitHub session with the `public_repo` scope and calls the GitHub REST API
  (`POST /repos/nazmolla/xpp-vscode/issues`). The token stays in VS Code; it is not stored by F&O Studio.

Source: [src/reportProblem.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/reportProblem.ts), the command
wrapper in [src/extension.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/extension.ts).

## Privacy

- F&O Studio collects no telemetry. Report a Problem only talks to GitHub when you choose **Create GitHub Issue** or
  **Open in Browser**.
- Issues on `nazmolla/xpp-vscode` are public. Never paste customer data, code you may not share, credentials or
  environment URLs into the description or the preview.
- The redaction is a safety net, not a guarantee. You are the last check: read the preview.

## Writing a useful report

- Say what you did, step by step: the command, the element (use a standard element such as `CustTable` or
  `SalesFormLetter` if you can reproduce it there), and what you expected.
- Say which environment type you use: UDE, cloud-hosted or VHD.
- If the X++ output has more detail, copy the relevant lines into the preview after checking them for names and paths.
- If you can, try **Restart X++ Server** and run the command again first; say whether that helped.

## Limitations

- Failures from earlier sessions are not in the report, because they are kept in memory only.
- The redaction cannot recognise element or model names outside quotes.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "The issue could not be created directly (GitHub answered 401 ...)" or another status | The GitHub sign-in was refused or expired | Continue in the browser, or sign in to GitHub again in VS Code (Accounts menu) |
| The browser issue page says "The report is on the clipboard: paste it here." | The report is too long for a URL | Paste it into the issue body |
| "Recent failures" says "none recorded in this session" | The window was reloaded after the failure, or the failure happened in another window | Reproduce the problem, then report it from the same window |

## Related

- [Troubleshooting](Troubleshooting)
- [Usage-Statistics](Usage-Statistics)
- [FAQ](FAQ)
- [Security-Model](Security-Model)
