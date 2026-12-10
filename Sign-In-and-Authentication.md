# Sign-In and Authentication

F&O Studio signs in to your unified developer environment (UDE) through VS Code's built-in **Microsoft** account, the same account system VS Code uses for Settings Sync and other Microsoft services. It never asks for a password itself, never stores tokens, and never handles credentials: VS Code shows the browser sign-in and keeps the session. This page explains which features sign in, to what, how to use your own Microsoft Entra app when your tenant blocks VS Code's default one, and what is stored where.

Visual Studio's equivalent is the account you use in Power Platform Tools' **Connect to Dataverse**.

## When to use it

Read this page when:

- a sign-in prompt appears and you want to know why;
- your tenant does not allow VS Code's sign-in for Dataverse and you need `xpp.auth.clientId`;
- you work with environments in more than one tenant;
- you want to know which credentials F&O Studio keeps.

## Before you start

- A Microsoft Entra account with access to the environment's Dataverse org (for setup, deploy, sync and tests you need the rights Visual Studio's Power Platform Tools need for the same actions).
- Cloud-hosted and VHD environments need no sign-in for metadata, build, database sync or debugging: everything is local. See [Cloud-Hosted and VHD Environments](Cloud-Hosted-and-VHD-Environments).

## How to use it

1. Run a command that needs the environment, for example **Connect to Environment…** or **Check Environment Connection**.
2. If VS Code has no session for that Dataverse org yet, it asks to sign in with Microsoft. Allow it; a browser window opens.
3. Sign in with the account that has access to the environment.
4. VS Code keeps the session. Later commands for the same org reuse it without a prompt.

To see or sign out of the session, use VS Code's **Accounts** menu (the person icon in the activity bar). The environment's status bar tooltip and **Check Environment Connection** show which account F&O Studio signed in with.

### Switch to another account

VS Code remembers the account F&O Studio picked and reuses it without asking. If you signed in with the wrong account:

1. Run **F&O Studio: Switch Account** (environment menu in the status bar, **Environment** group of the Dynamics 365 view, or the Command Palette). When signing in or connecting fails because of the account, the error also offers **Use Another Account**, and a failed **Connect to Environment** has **Use Another Account…** next to **Retry** in the Dynamics 365 view.
2. VS Code shows its account picker. Pick the right account, or **Sign in to another account** and sign in with it in the browser.
3. F&O Studio uses that account from then on. After **Use Another Account**, **Connect to Environment** and **Check Environment Connection** run again with the new account. Other commands also run again when you started them from the error.

If the browser signs you in with the wrong account automatically (Windows single sign-on), choose **Use another account** on the Microsoft sign-in page, or sign in from a private browser window.

On versions before 0.21.3, which don't have **Switch Account**, run **Accounts: Manage Extension Account Preferences** from the Command Palette, pick **F&O Studio** and choose the account (or **Use a new account**). Or sign out of the wrong account in the **Accounts** menu, which also signs out other extensions that use it.

### What signs in, and to what

| Feature | Resource (scope `<resource>/.default`) | Prompt |
|---|---|---|
| [Connect to Environment](Connect-to-Environment), **Check Environment Connection** | Dataverse org, `https://yourorg.crm.dynamics.com` | Interactive if needed |
| [Deploy to Environment](Deploy-to-Environment), [Synchronize Database](Synchronize-Database) (UDE) | Dataverse org | Interactive if needed |
| [Run Tests](Run-Tests), [Test Explorer](Test-Explorer) | Dataverse org | Interactive if needed |
| [Database Access](Database-Access): requesting temporary SQL credentials | Dataverse org | Interactive if needed |
| [Debugger](Debugger) on a UDE | Dataverse org; the token is passed to Microsoft's debugger proxy (`--accessToken`) | Interactive if needed |
| [Version Drift Guard](Version-Drift-Guard) | Dataverse org | **Silent only**: skipped when there is no session |
| [Try Data Entity (OData)](Try-Data-Entity-OData), [Try Service Operation](Try-Service-Operation) | Finance and operations web client, `https://yourenv.operations.dynamics.com` | Interactive if needed |
| [Report a Problem](Report-a-Problem) (filing the issue) | GitHub, scope `public_repo` | Interactive if needed |
| `(pac)` commands | `pac`'s own sign-in and profile store, not VS Code's account | `pac` opens its own browser sign-in |

All Dataverse sign-ins use the selected environment of the window ([Select Environment](Select-Environment)). When you enter a finance and operations URL, F&O Studio first finds the org's regional Dataverse host and signs in to that.

### Using your own Microsoft Entra app

Some tenants block the application VS Code signs in with, or require admin consent for it. Then register an app in Microsoft Entra ID (or ask your administrator) and tell F&O Studio to use it:

1. Ask your administrator for an app registration in your tenant that is allowed to sign users in to Dataverse from VS Code, or create one following your organisation's rules.
2. In VS Code settings, set `xpp.auth.clientId` to the app's **Application (client) ID**.
3. Run **Check Environment Connection**. VS Code signs in with your app.

```json
{
    "xpp.auth.clientId": "00000000-0000-0000-0000-000000000000"
}
```

The client ID applies to the Dataverse sign-ins in the table above. It is not used by **Try Data Entity (OData)** and **Try Service Operation**, which sign in to the web client with VS Code's default app.

### Several tenants

Each Dataverse sign-in asks VS Code for a session with the scope of that org (`<org URL>/.default`). When an environment is in another tenant, sign in with the account of that tenant when VS Code asks, and pick that account again later if VS Code offers several. For `pac`, **Sign In to Environment (pac)** keeps one named profile per environment ([Power Platform CLI](Power-Platform-CLI)).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.auth.clientId` | empty | Optional Microsoft Entra app (client) ID to sign in with, if your tenant does not allow VS Code's default sign-in for Dataverse. |
| `xpp.environmentUrl` | empty | Default environment; decides which org the sign-in is for. |
| `xpp.pacPath` | empty | Path to `pac` for the `(pac)` commands, which sign in on their own. |

## How it works

The sign-in is in [src/account.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/account.ts) and [src/ude.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/ude.ts):

- `getDataverseToken(url)` calls VS Code's authentication API, `vscode.authentication.getSession('microsoft', scopes, { createIfNone: true })`, with the scope `<url>/.default`. When `xpp.auth.clientId` is set, the scope `VSCODE_CLIENT_ID:<id>` is added, which tells VS Code's Microsoft provider to use that app.
- `getDataverseTokenSilently(url)` asks with `{ silent: true }` and returns nothing instead of prompting.
- **Switch Account** asks with `{ clearSessionPreference: true, createIfNone: true }`: VS Code forgets the account it remembered for F&O Studio and shows its account picker. The account is remembered per extension, not per org, so the choice applies to every environment.
- `dataverseTokens` wraps both as the `TokenProvider` the core library expects (`interactive: true` or `false`).

The core library ([core/src/host.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/host.ts), [core/src/dataverse.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/dataverse.ts)) never signs in or shows UI itself: the host passes in the token provider. The same core is used by hosts outside VS Code (such as a Claude Code plugin), which supply their own sign-in. See [Core Library](Core-Library).

The Dataverse client sends the token as `Authorization: Bearer ...` to `https://yourorg.crm.dynamics.com/api/data/v9.2/...` with OData 4.0 headers. Error responses are reduced to Dataverse's error message.

### What is stored

| Item | Where | Notes |
|---|---|---|
| Microsoft and GitHub sessions | VS Code's account storage | Managed by VS Code; sign out from the Accounts menu. |
| Temporary SQL credentials for UDE databases | VS Code's secret storage (Windows Credential Manager), one entry per environment | Kept until they expire; never in settings or logs. See [Database Access](Database-Access). |
| `pac` profiles | `pac`'s own store | Managed by `pac`. |
| Access tokens | Not stored by F&O Studio | Requested when needed. The token for **Try Service Operation** is never written to the saved `.http` file. |

The MCP server that Copilot uses gets no token: its tools work on local metadata. Data queries for Copilot go through the extension's own processes. See [Security Model](Security-Model).

## Limitations

- Only VS Code's Microsoft account provider is used for Dataverse; there is no device-code or service-principal sign-in.
- `xpp.auth.clientId` is one app for all environments.
- The version drift check never prompts, so it stays quiet until another command has signed in.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Not signed in to https://yourorg.crm.dynamics.com." | You cancelled or closed the sign-in | Run the command again and complete the sign-in. |
| The sign-in fails with a consent or "application is blocked" error from Microsoft Entra | Your tenant blocks VS Code's default app | Set `xpp.auth.clientId` to an app your tenant allows. |
| `... returned 401` or `403` from Dataverse | The account has no access to the org, or lacks rights for the action | Click **Use Another Account** on the error (or run **Switch Account**) and pick the right account; ask for access to the environment. |
| You signed in with the wrong account | VS Code reuses the account F&O Studio picked first | Run **F&O Studio: Switch Account** and pick the right account ([Switch to another account](#switch-to-another-account)). |
| No drift warning although the environment changed version | No session yet; the guard only asks silently | Run **Check Environment Connection** once. |
| `pac` uses another account than F&O Studio | `pac` signs in separately | **Sign In to Environment (pac)** > **Sign In Again**. |

## Related

- [Connect to Environment](Connect-to-Environment)
- [Select Environment](Select-Environment)
- [Power Platform CLI](Power-Platform-CLI)
- [Database Access](Database-Access)
- [Security Model](Security-Model)
- [Settings Reference](Settings-Reference)
- [Core Library](Core-Library)
