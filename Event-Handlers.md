# Event Handlers

In the [Element Designer](Element-Designer), tables, data entities, forms and their parts have an **Events** folder, as in Visual Studio. From an event, or from one of the element's own methods, you copy a ready-to-paste event handler method (Visual Studio's **Copy event handler method**) and you list the handlers that already exist (**Find Event Handlers**). This is how you hook into standard code without changing it: data events, form events, form data source and control events, pre- and post-event handlers on methods, and delegate subscribers.

## When to use it

- You need to react when a standard record is inserted, validated or deleted (`onInserted`, `onValidatedWrite`, ...), when a form is initialized, when a data source is written, when a field is modified or when a button is clicked.
- You need a pre- or post-event handler on a method, or a subscriber to a delegate.
- You want to know who already handles an event before you add your own handler, for example to find why a standard behaviour changed.

Chain of Command is often the better choice for methods; see [Create Code Extension](Create-Code-Extension) and [Implementations and Chain of Command](Implementations-and-Chain-of-Command).

## Before you start

- Open the element in the [Element Designer](Element-Designer). Events are available on standard elements too: you copy the handler, then paste it into a class of your own model.
- **Find Event Handlers** uses F&O Studio's extension index. Form and data event handlers (`[FormControlEventHandler]`, `[DataEventHandler]` and similar attributes) are found only when `xpp.codeIntelligence.eventHandlerIndex` is on (default). The first scan of all packages takes about a minute and is cached.
- Have a class to paste the handler into, for example a new class `ContosoCustTableEventHandler` (see [New Element](New-Element)).

## How to use it

### Where the Events folders are

The designer adds an **Events** folder right after **Methods**:

| Node | Events |
|---|---|
| Table (and table extension) | `onDeleted`, `onDeleting`, `onInitializedRecord`, `onInitializingRecord`, `onInserted`, `onInserting`, `onModifiedField`, `onModifiedFieldValue`, `onModifyingField`, `onModifyingFieldValue`, `onUpdated`, `onUpdating`, `onValidatedDelete`, `onValidatedField`, `onValidatedFieldValue`, `onValidatedWrite`, `onValidatingDelete`, `onValidatingField`, `onValidatingFieldValue`, `onValidatingWrite`, `onDefaultingField`, `onDefaultedField`, `onDefaultingRow`, `onDefaultedRow` |
| Data entity (and extension) | The table events plus `onPersistingEntity`, `onPersistedEntity`, `onInitializingEntityDataSource`, `onInitializedEntityDataSource`, `onMappingEntityToDataSource`, `onMappedEntityToDataSource`, `onMappingDataSourceToEntity`, `onMappedDataSourceToEntity`, `onFindingEntityDataSource`, `onFoundEntityDataSource`, `onInsertingEntityDataSource`, `onInsertedEntityDataSource`, `onUpdatingEntityDataSource`, `onUpdatedEntityDataSource`, `onDeletingEntityDataSource`, `onDeletedEntityDataSource`, `onPostingLoad`, `onPostedLoad` |
| Form (not on a form extension's root) | `OnActivated`, `OnClosing`, `OnInitialized`, `OnInitializing`, `OnPostRun` |
| Form data source | `OnActivated`, `OnCreated`, `OnCreating`, `OnDeleted`, `OnDeleting`, `OnDisplayOptionInitialize`, `OnInitialized`, `OnInitValue`, `OnLeavingRecord`, `OnLeftRecord`, `OnMarkChanged`, `OnPostLinkActive`, `OnQueryExecuted`, `OnQueryExecuting`, `OnRefreshed`, `OnReread`, `OnSelectionChanged`, `OnValidatedDelete`, `OnValidatedWrite`, `OnValidatingDelete`, `OnValidatingWrite`, `OnWriting`, `OnWritten` |
| Form data source field | `OnJumpRef`, `OnModified`, `OnValidated`, `OnValidating` |
| Button controls | `OnClicked` plus the focus events |
| Tab page | `OnAllowPageDeactivate`, `OnPageActivated` plus the focus events |
| Tab | `OnTabChanged` plus the focus events |
| Tree | `OnExpanded`, `OnExpanding`, `OnSelectionChanged`, `OnSelectionChanging` plus the focus events |
| Grid, list | `OnSelectionChanged`, `OnSelectionChanging` plus the focus events |
| Input controls (string, integer, real, date, time, GUID, combo box, check box, radio button, segmented entry, reference group, enum) | `OnJumpRef`, `OnLookup`, `OnModified`, `OnValidated`, `OnValidating` plus the focus events |
| Other controls | The focus events: `OnEnter`, `OnGotFocus`, `OnLeaving`, `OnLostFocus` |

### Copying a handler for an event

1. Expand the **Events** folder of the node.
2. Double-click an event, or right-click it > **Copy Event Handler Method**.
3. The status bar says "Event handler for <event> copied".
4. Paste the method into your event handler class.

For the `onInserted` event of table `CustTable` you get:

```xpp
/// <summary>
///
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
[DataEventHandler(tableStr(CustTable), DataEventType::Inserted)]
public static void CustTable_onInserted(Common sender, DataEventArgs e)
{

}
```

The other kinds follow Visual Studio's templates:

| Event kind | Attribute | Method name | Parameters |
|---|---|---|---|
| Table / entity data event | `DataEventHandler(tableStr(T), DataEventType::E)` | `T_onE` | `Common sender, DataEventArgs e` |
| Form event | `FormEventHandler(formStr(F), FormEventType::E)` | `F_OnE` | `xFormRun sender, FormEventArgs e` |
| Form data source | `FormDataSourceEventHandler(formDataSourceStr(F, DS), FormDataSourceEventType::E)` | `DS_OnE` | `FormDataSource sender, FormDataSourceEventArgs e` |
| Form data source field | `FormDataFieldEventHandler(formDataFieldStr(F, DS, Fld), FormDataFieldEventType::E)` | `Fld_OnE` | `FormDataObject sender, FormDataFieldEventArgs e` |
| Form control | `FormControlEventHandler(formControlStr(F, C), FormControlEventType::E)` | `C_OnE` | `FormControl sender, FormControlEventArgs e` |

On a form extension's designer the handler names the base form, as handlers always do.

### Pre- and post-event handlers and delegate subscribers

1. Right-click one of the element's own methods (directly under **Methods** of a class, table, view, data entity or form) > **Copy Event Handler Method**.
2. If the method is a **delegate**, F&O Studio copies a subscriber with the delegate's parameters:

   ```xpp
   [SubscribesTo(classStr(ContosoOrderService), delegateStr(ContosoOrderService, orderPosted))]
   public static void ContosoOrderService_orderPosted(SalesTable _salesTable)
   {

   }
   ```

3. Otherwise pick **Post-event handler** or **Pre-event handler**. For `SalesFormLetter.run` (post) you get:

   ```xpp
   [PostHandlerFor(classStr(SalesFormLetter), methodStr(SalesFormLetter, run))]
   public static void SalesFormLetter_Post_run(XppPrePostArgs args)
   {

   }
   ```

Static methods use `staticMethodStr` (classes) or `tableStaticMethodStr` (tables, views, entities); table methods use `tableMethodStr`; form methods `formMethodStr`. F&O Studio reads the method header in the code view to tell static methods and delegates apart. Every copied method starts with the same empty `/// <summary>` header and `<param>` lines as the data event example above (left out here).

Methods of nested nodes (data sources, controls) and of extensions are not offered: "Event handlers can be written for methods of classes, tables, views, data entities and forms (not for methods of nested nodes or extensions)."

### Finding existing handlers

Right-click > **Find Event Handlers** on:

| Node | Lists |
|---|---|
| An event | The handlers of that event |
| An **Events** folder | All handlers of that node's events; on the element and on a form data source also those of their child nodes |
| A method | Its pre/post handlers and delegate subscribers |
| A data source, data source field or control | All handlers of that node |
| The element node | All handlers of the element |

A picker shows each handler as `<Class>.<method>` with the event, for example `ContosoCustTableEventHandler.CustTable_onInserted  Inserted`. Pick one to open it in the code view. When nothing is found, the message says why: the index is still building, or form and data handlers are off in the settings.

To see all extensions of an element together (Chain of Command classes, table and form extensions and handlers), use **Show Extensions and Handlers…** on the element node; see [Implementations and Chain of Command](Implementations-and-Chain-of-Command).

## Options and settings

| Setting | Default | Effect |
|---|---|---|
| `xpp.codeIntelligence.eventHandlerIndex` | `true` | Includes form and data event handlers (`[FormControlEventHandler]`, `[DataEventHandler]`, ...), which the cross-reference database does not record, in the extension index. The first scan takes about a minute and is cached. Also switchable in the Dynamics 365 view under **Code Intelligence**. |

See [Code Intelligence Settings](Code-Intelligence-Settings).

## How it works

- [src/events.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/events.ts) adds the Events folders to the designer tree after the server returns it. The event lists are the platform's event enums (`DataEventType`, `FormEventType`, `FormDataSourceEventType`, `FormDataFieldEventType`, `FormControlEventType`).
- `handlerText` builds the method text from the event and copies it to the clipboard. Nothing is written to metadata.
- For methods, [src/elementDesigner.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/elementDesigner.ts) opens the element's code view, finds the method header and checks for `static` and `delegate`.
- **Find Event Handlers** turns the node into a path in the extension index (for example `/Tables/CustTable`, `/Forms/CustTable/DataSources/CustTable`, `/Classes/SalesFormLetter/Methods/run`) and an event filter, and runs `xpp.codeIntel.eventHandlers`, which asks the code intelligence index ([src/codeIntel/providers.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/codeIntel/providers.ts)). Pre/post handlers and delegate subscribers come from the index of extensions; form and data event handlers come from the scan enabled by `xpp.codeIntelligence.eventHandlerIndex`.

## Limitations

- The handler is copied to the clipboard; F&O Studio does not create the handler class for you. Snippets for event handlers exist too (see [Snippets](Snippets)).
- Pre/post handlers are offered only for methods directly under the element's Methods folder, not for methods of data sources or controls and not on extensions.
- A form extension's root has no form events folder; open the base form for those.
- Handlers in packages that are not in your metadata are not found.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "No event handlers for ... The extension index is still building; try again in a moment." | The index is being built | Wait for the Code Intelligence status in the Dynamics 365 view |
| "No event handlers for ... Form and data event handlers are found only when "Form and data event handlers" is on (Code intelligence)." | `xpp.codeIntelligence.eventHandlerIndex` is off | Turn it on (first scan about a minute) |
| "Event handlers can be written for methods of classes, tables, views, data entities and forms ..." | The method is on a nested node or an extension | Use the Events folder of the node, or Chain of Command |
| A handler you just wrote is not found | The index has not seen the change | Run **Rebuild Extension Index** |

## Related

- [Element Designer](Element-Designer)
- [Implementations and Chain of Command](Implementations-and-Chain-of-Command)
- [Create Code Extension](Create-Code-Extension)
- [Code Intelligence Settings](Code-Intelligence-Settings)
- [Snippets](Snippets)
- [Form Designer and Preview](Form-Designer-and-Preview)
