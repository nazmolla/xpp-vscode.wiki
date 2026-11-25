# Infolog

The Infolog view shows the messages that the code you debug raises with `info()`, `warning()`, `error()` and
`checkFailed()`, as they happen, the way Visual Studio's Infolog window does while debugging. Each message has its
severity icon and time, you can filter by severity and text, copy the list, and jump from any message to the label and
code that raise it with **Find Message Source**.

![The Infolog view in the F&O Studio panel](images/infolog.png)

## When to use it

- You step through a process and want to see each message at the moment it is raised, not only the final Infolog the
  user sees in the browser.
- You need the exact text of an error to find where it comes from.
- You want to keep the messages of a run (copy them into a work item or a chat).

## Before you start

- A running debug session ([Debugger](Debugger)). The Infolog view fills only from debugger output: on a UDE through
  the debugger proxy, on cloud-hosted and VHD environments through the C# extension's debugger
  ([Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)).
- Nothing to configure.

## How to use it

### Open the view

- The **Infolog** view is in the **F&O Studio** panel, next to **Results** and **Copilot Activity**.
- In the **Dynamics 365** view, **Debug > Infolog** focuses it.
- When the first message of the session arrives while the view is hidden, F&O Studio reveals it.

### Read messages

1. Start the debugger (**F&O Studio: Launch Debugger**, also a button in the Infolog view's title bar).
2. Run the code in the environment. Each message appears at the top of the list (newest first) with:
   - an icon: error, warning or info;
   - the message text;
   - the time it arrived (as a description).
3. Hover a message for its severity and full text.

Each message is also written to the **X++** output channel as `[Infolog <Kind>] <message>`, so you can see it next to
the debugger's own log.

### Title bar buttons

| Button | Command | What it does |
| --- | --- | --- |
| Launch Debugger | **F&O Studio: Launch Debugger** | Starts a debug session |
| Filter | **F&O Studio: Filter Infolog** | Two steps: pick the severities to show (Error, Warning, Info; several allowed), then type text that messages must contain (empty shows all). Escape at either step keeps the current filter |
| Clear | **F&O Studio: Clear Infolog** | Removes all messages |
| Copy | **F&O Studio: Copy Infolog** | Copies the messages that pass the filter, one per line as `<time> <kind>: <message>`; the status bar shows "Infolog copied" |

The filter is case-insensitive. Messages of any other kind than Error or Warning count as Info for the filter.

### Find where a message comes from

Every message has **Find Message Source** (inline button and context menu). It searches the labels with that text and
the code that raises them, values included, as described on [Find Message Source](Find-Message-Source). For example,
for "Field 'Customer group' must be filled in." it first lists the mandatory table fields with that label, then the
code that raises the message for one of them.

### Example

Running a class like this in the debugger:

```xpp
internal final class ContosoCheckCustomers
{
    public static void main(Args _args)
    {
        CustTable custTable;
        int missing;

        while select custTable
            where custTable.CustGroup == ''
        {
            missing++;
            warning(strFmt("Customer %1 has no customer group.", custTable.AccountNum));
        }
        info(strFmt("%1 customers have no customer group.", missing));
    }
}
```

adds one warning per customer without a group and one info line at the end. Copy Infolog gives, for example:

```text
10:42:18 Info: 2 customers have no customer group.
10:42:18 Warning: Customer C-0002 has no customer group.
10:42:17 Warning: Customer C-0001 has no customer group.
```

## Options and settings

There are no settings for the Infolog. The filter is kept until you change it or reload the window.

## How it works

The code is `parseInfolog` and `InfologProvider` in
[src/debug.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/debug.ts).

1. F&O Studio registers a debug adapter tracker for the `xpp` debug type (UDE) and for the `clr` debug type (the local
   AOS). The tracker sees every message the debugger sends to VS Code.
2. The server writes Infolog messages into the debugger's output, as XML, the way Visual Studio's
   `InfologListenerService` reads them:

```xml
<InfologMessage xmlns="..."><Kind>Warning</Kind><Message>Customer C-0001 has no customer group.</Message></InfologMessage>
```

3. For each `output` event, F&O Studio finds every `<InfologMessage xmlns…>…</InfologMessage>` block, reads `Kind`
   (Info when missing) and `Message`, decodes the XML entities (`&lt;`, `&gt;`, `&quot;`, `&apos;`, `&amp;`) and adds an
   entry with the current time.
4. The view (`xpp.infolog`) is a tree with one item per message, newest first. The filter and copy work on the list
   held in memory.

The Debug Console still shows the debugger's raw output, including these XML blocks.

## Limitations

- Only messages raised while a debugger is attached reach the view. It is not a log of the environment.
- Messages are kept in memory for the window; reloading the window clears them. Clear Infolog clears them too.
- The time is when VS Code received the message, not when the server raised it.
- Only the kind and the text of each message are read. The web client's grouping of messages under a prefix (`setPrefix`)
  is not rebuilt: you see each message as the server wrote it.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The view stays empty | No debug session, or the code raised no messages while attached | Start the debugger, then run the code |
| Some messages are missing | The filter hides them | **Filter Infolog**: select all severities and clear the text |
| Copy Infolog copies fewer lines than raised | Copy takes only the messages that pass the filter | Clear the filter first |

## Related

- [Debugger](Debugger)
- [Find Message Source](Find-Message-Source)
- [Debugging on Cloud-Hosted](Debugging-on-Cloud-Hosted)
- [Scenario: From Error Message to Fix](Scenario-From-Error-Message-to-Fix)
- [Results View](Results-View)
