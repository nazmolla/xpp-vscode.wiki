# Snippets

F&O Studio ships X++ code snippets for the patterns D365FO developers write most: Chain of Command classes and
wrappers, event handlers, SysOperation controller, service and contract, RunBase batch classes, table `find()` and
`exist()`, `parm` methods, transactions with retry, `select` statements, SysTest classes and Infolog messages with
labels. Type a prefix such as `coc` or `tablefind` and press `Tab` to insert the code with placeholders.

## When to use it

- Start a Chain of Command class or a wrapper method without looking up the attribute syntax.
- Write an event handler with the right attribute, event type and parameters.
- Add the standard `find()` and `exist()` methods to a new table.
- Write a transaction with retry on deadlock and update conflict the way standard code does.
- Start a SysTest class.

## Before you start

- An X++ editor: a [code view](XPP-Code-View) of an element in your model, an `.xpp` file or an untitled X++ editor.
- Snippets insert text only. They don't create elements: create the class first with [New Element](New-Element),
  [Create Code Extension](Create-Code-Extension) or a wizard, then add code with the snippets.

## How to use it

1. In the code, type a prefix, for example `tablefind`.
2. The suggestion list shows the snippet (with its description). Press `Tab` or `Enter` to insert it. Press
   `Ctrl+Space` if the list doesn't open.
3. The first placeholder is selected. Type its value; every place that uses the same placeholder changes with it.
4. Press `Tab` to go to the next placeholder, `Shift+Tab` to go back. Placeholders with a choice (for example the event
   type of a data event handler) show a list.
5. The last `Tab` puts the cursor where the code goes (`$0`).

You can also run **Insert Snippet** from the command palette and pick from the list.

### Example: table find

Typing `tablefind`, then `ContosoOrderTable`, `ContosoOrderId`, `orderId`, `orderTable`, `OrderId` gives:

```xpp
public static ContosoOrderTable find(ContosoOrderId _orderId, boolean _forUpdate = false)
{
    ContosoOrderTable orderTable;

    if (_orderId)
    {
        orderTable.selectForUpdate(_forUpdate);

        select firstonly orderTable
            where orderTable.OrderId == _orderId;
    }

    return orderTable;
}
```

### Example: Chain of Command wrapper

`coc` with `SalesFormLetter` and `ContosoExtensions`, then `cocmethod` inside it with `run`:

```xpp
[ExtensionOf(classStr(SalesFormLetter))]
final class SalesFormLetter_ContosoExtensions_Extension
{
    public void run()
    {
        next run();
        
    }
}
```

## The snippets

### Chain of Command

| Prefixes | Inserts |
|---|---|
| `coc`, `cocclass`, `extensionof` | `[ExtensionOf(classStr(BaseClass))]` final class `BaseClass_Model_Extension` |
| `coctable`, `extensionoftable` | `[ExtensionOf(tableStr(TableName))]` final class `TableName_Model_Extension` |
| `cocform`, `extensionofform` | `[ExtensionOf(formStr(FormName))]` final class `FormName_Model_Extension` |
| `cocformds`, `extensionofformdatasource` | `[ExtensionOf(formDataSourceStr(FormName, DataSourceName))]` final class `FormNameDataSourceNameDS_Model_Extension` |
| `cocmethod`, `nextwrapper` | A `public void` wrapper method that calls `next` |
| `cocmethodret`, `nextwrapperret` | A wrapper with a return value: `ret = next method(...)`, your code, `return ret;` |

### Event handlers

| Prefixes | Inserts |
|---|---|
| `dataeventhandler`, `deh` | `[DataEventHandler(tableStr(T), DataEventType::...)]` with a choice of event (Inserted, Inserting, Updated, Updating, Deleted, Deleting, ValidatedWrite, ValidatingWrite, ValidatedDelete, ValidatingDelete, InitializedRecord, ValidatedField, ModifiedField) and the cast of `_sender` to the table |
| `formeventhandler`, `feh` | `[FormEventHandler(formStr(F), FormEventType::...)]` with a choice of Initialized, Initializing, PostRun, Activated, Closing, PreRun |
| `formcontroleventhandler`, `fceh` | `[FormControlEventHandler(formControlStr(F, C), FormControlEventType::...)]` with a choice of Clicked, Modified, GotFocus, LostFocus, Lookup, Validating, Validated |
| `prehandler` | `[PreHandlerFor(classStr(C), methodStr(C, m))]` with `XppPrePostArgs` and `_args.getThis()` |
| `posthandler` | `[PostHandlerFor(classStr(C), methodStr(C, m))]` with `XppPrePostArgs` and `_args.getThis()` |

### Batch and SysOperation

| Prefixes | Inserts |
|---|---|
| `sysopcontroller`, `sysoperationcontroller` | A controller extending `SysOperationServiceController` with `construct` (execution mode parameter) and `main` |
| `sysopservice`, `sysoperationservice` | A service extending `SysOperationServiceBase` with a process method taking the contract |
| `sysopcontract`, `datacontract` | A `[DataContractAttribute]` class with one parameter and its `[DataMemberAttribute]` parm method |
| `runbase`, `runbasebatch` | A `RunBase` or `RunBaseBatch` class (choice) with `pack`/`unpack` (`#CurrentVersion`, `#CurrentList`), `run`, `description` and `main` |

For a complete SysOperation batch job (controller, service, contract, menu item, privilege), use the wizard:
[Wizard: Batch Job](Wizard-Batch-Job).

### Tables and data

| Prefixes | Inserts |
|---|---|
| `tablefind` | Static `find(key, _forUpdate = false)` with `selectForUpdate` and `select firstonly` |
| `tableexist` | Static `exist(key)` with `select firstonly RecId` |
| `parm`, `parmmethod` | A `[DataMemberAttribute]` parm method; the method name is the variable name capitalized (`custAccount` gives `parmCustAccount`) |
| `whileselect` | `while select ... where ...` loop |
| `selectforupdate`, `selectfirstonly` | `select firstonly forupdate ... where ...;` |

### Transactions

| Prefixes | Inserts |
|---|---|
| `tts`, `ttsbegin` | `ttsbegin;` ... `ttscommit;` |
| `trycatchretry`, `tryretry` | `#OCCRetryCount`, a transaction in `try`, and `catch` blocks for `Exception::Deadlock` and `Exception::UpdateConflict` that `retry` while `appl.ttsLevel() == 0` and the retry count is below `#RetryNum` |

### Tests and messages

| Prefixes | Inserts |
|---|---|
| `systestclass`, `testclass` | A `[SysTestTarget(...)]` class extending `SysTestCase` with one `[SysTestMethod]` in Arrange / Act / Assert form |
| `systestmethod`, `testmethod` | A `[SysTestMethod]` method with Arrange / Act / Assert comments and `assertEquals` |
| `infolabel`, `warninglabel`, `errorlabel`, `strfmtlabel` | `info`, `warning` or `error` (choice) of `strFmt("@LabelFile:LabelId", value)` |

To generate a test class from an existing class instead, see [Generate SysTest Class](Generate-SysTest-Class).

## Options and settings

Snippets have no F&O Studio setting. VS Code's editor settings apply, for example `editor.snippetSuggestions`
(where snippets appear in the suggestion list) and `editor.tabCompletion`.

## How it works

The snippets are a standard VS Code snippet file,
[snippets/xpp.json](https://github.com/nazmolla/xpp-vscode/blob/main/snippets/xpp.json), contributed for the `xpp`
language in `package.json` (`contributes.snippets`). They use VS Code's snippet syntax: numbered placeholders
(`${1:BaseClass}`), mirrored placeholders (`${1}`), choices (`${2|Inserted,Inserting,...|}`) and a transform that
capitalizes the parm method name (`${3/(.*)/${1:/capitalize}/}`). No server is involved.

## Limitations

- Snippets don't create elements, add them to the project or check that the names exist. Build to check.
- The Chain of Command class snippets name the class `<Base>_<Model>_Extension`; adjust it to your naming rules (see
  [Team Rules](Team-Rules)).
- The handler snippets don't know the methods or controls of the target; you type the names. To see the handlers an
  event already has, use [Event Handlers](Event-Handlers) in the designer.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Typing a prefix shows no snippet | The document's language is not X++ | Check the language in the status bar; code views are always X++ |
| Changes don't save | The code view is of a standard element (read-only) | Write the code in your own class or extension |

## Related

- [Completion and Signature Help](Completion-and-Signature-Help), [X++ Code View](XPP-Code-View)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command), [Create Code Extension](Create-Code-Extension)
- [Event Handlers](Event-Handlers), [Quick Fixes](Quick-Fixes), [Generate SysTest Class](Generate-SysTest-Class)
- [Wizard: Batch Job](Wizard-Batch-Job), [Run Snippet](Run-Snippet)
