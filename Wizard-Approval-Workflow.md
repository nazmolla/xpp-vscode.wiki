# Wizard: Approval Workflow

**New Approval Workflow…** adds a complete approval workflow to one of your tables: the status enum, the workflow document and query, the workflow category, type and approval, the event handlers, the submit and resubmit class, the seven action menu items of the workflow buttons, and privileges for submitters and approvers. It also adds the status field and workflow methods to the table and turns on the workflow bar of the table's form when it can. It follows the standard pattern used by `BankReconciliationApproval`. In Visual Studio this is a long series of manual steps.

## When to use it

- Records of a custom table (for example an expense request or a change request) must be approved before they are used.
- You want the workflow editor in the web client to offer your workflow type with one approval step, and the form to show the workflow bar (Submit, Approve, Reject...).

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The table belongs to the project's model. The wizard changes the table, so it refuses standard tables and tables of other models.
- The table does not have a `canSubmitToWorkflow` method yet.
- A display menu item opens the form of the records. To have the form changed automatically, the form must be in the same model and have a data source on the table.
- Optional: an `en-US` label file in your model, for the workflow label.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Approval Workflow…** |
| New Element | **Wizards > Approval workflow** |
| Command Palette | **F&O Studio: New Approval Workflow…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New approval workflow: table** | A table of your model; it gets the workflow status field and methods | `ContosoExpenseRequest` |
| 2 | **New approval workflow: name** | Base name with your prefix; the elements get `Type`, `Approval`, `Document`, `Submit`... appended | `ContosoExpenseRequestApproval` |
| 3 | **New approval workflow: label** | What users see in the workflow editor | `Expense request approval` |
| 4 | **New approval workflow: document menu item** | The display menu item that opens the form of the records | `ContosoExpenseRequest` |
| 5 | **New approval workflow: module (workflow category)** | A value of the `ModuleAxapta` enum, listed from the metadata | the module the records belong to |
| 6 | **New approval workflow: field group shown to approvers** | **(none)** or one of the table's field groups; asked only when the table has field groups | `Overview` |

The grey text in the boxes is a placeholder, not a default. An empty box or Escape stops the wizard before anything is created.

The wizard checks after prompt 1 that the table exists, belongs to your model and has no `canSubmitToWorkflow`, and after prompt 4 that the display menu item exists.

### Result

The progress notification **Creating workflow ContosoExpenseRequestApproval…** shows each element. Then the wizard changes the table and the form and shows a summary such as:

*Created the ContosoExpenseRequestApproval workflow in ContosoExtensions. ContosoExpenseRequest got the ContosoExpenseRequestApprovalStatus field, canSubmitToWorkflow and setWorkflowStatus. Form ContosoExpenseRequest shows the workflow bar. Add the privileges ContosoExpenseRequestApprovalSubmitter and ContosoExpenseRequestApprovalApprover to duties, build, then configure the workflow in the web client.*

**Open Workflow Type** opens the workflow type in the designer.

## Elements created

With base name `B` = `ContosoExpenseRequestApproval` and table `ContosoExpenseRequest` (17 elements):

| Element | Type | Purpose |
|---|---|---|
| `BStatus` | Base enum | Draft, Submitted, ChangeRequested, Approved, Rejected, Cancelled; extensible |
| `BQuery` | Query | One data source on the table |
| `BDocument` | Class | Extends `WorkflowDocument`; `getQueryName` returns the query |
| `BEventHandler` | Class | Workflow type events: started, canceled, completed |
| `BApprovalEventHandler` | Class | Approval outcomes: completed, returned, change requested |
| `BSubmit` | Class | `main` for the Submit and Resubmit buttons |
| `BSubmit` | Action menu item | Label `@SYS68352`, runs `BSubmit`, linked to form `WorkflowSubmitDialog` |
| `BResubmit` | Action menu item | Label `@SYS109048`, runs `BSubmit` |
| `BCancel` | Action menu item | Label `@SYS323585`, runs `WorkflowCancelManager`, linked to form `WorkflowCancelWorkflow` |
| `BApprove` | Action menu item | Label `@SYS105443`, runs `WorkflowWorkItemActionManager` |
| `BReject` | Action menu item | Label `@SYS105445`, runs `WorkflowWorkItemActionManager` |
| `BRequestChange` | Action menu item | Label `@SYS105446`, runs `WorkflowWorkItemActionManager` |
| `BDelegate` | Action menu item | Label `@SYS109047`, runs `WorkflowWorkItemActionManager`, linked to form `WorkflowWorkItemActionDialog` |
| `BCategory` | Workflow category | Label and the module you picked |
| `BApproval` | Workflow approval | Document, document menu item, preview field group, Resubmit and Delegate menu items; outcomes Approve (Complete), Reject (Return), RequestChange (RequestChange); Deny disabled |
| `BType` | Workflow type | Category, document, document menu item, the three event handlers, Submit and Cancel menu items, the approval as supported element |
| `BSubmitter` | Security privilege | Invoke on Submit, Resubmit, Cancel |
| `BApprover` | Security privilege | Invoke on Approve, Reject, RequestChange, Delegate |

For example `BType` is `ContosoExpenseRequestApprovalType`.

### Changes to your table

The table gets:

- a field `BStatus` of the enum `BStatus`;
- `canSubmitToWorkflow`, which allows submitting drafts, documents sent back for changes and rejected documents;
- a static `setWorkflowStatus(RefRecId, BStatus)` that the handlers and the submit class call.

```xpp
public boolean canSubmitToWorkflow(str _workflowType = '')
{
    return this.ContosoExpenseRequestApprovalStatus == ContosoExpenseRequestApprovalStatus::Draft
        || this.ContosoExpenseRequestApprovalStatus == ContosoExpenseRequestApprovalStatus::ChangeRequested
        || this.ContosoExpenseRequestApprovalStatus == ContosoExpenseRequestApprovalStatus::Rejected;
}

public static void setWorkflowStatus(RefRecId _recId, ContosoExpenseRequestApprovalStatus _status)
{
    ContosoExpenseRequest contosoExpenseRequest;

    ttsbegin;
    update_recordset contosoExpenseRequest
        setting ContosoExpenseRequestApprovalStatus = _status
        where contosoExpenseRequest.RecId == _recId;
    ttscommit;
}
```

(The generated `canSubmitToWorkflow` is on one line; it is wrapped here for reading.)

### Changes to the form

The wizard reads the display menu item's object. When that form is in your model and has a data source on the table, it sets on the form's Design:

| Property | Value |
|---|---|
| `WorkflowEnabled` | Yes |
| `WorkflowDatasource` | the table's data source |
| `WorkflowType` | `BType` |

Otherwise the summary tells you what to set by hand.

## Generated code

The workflow type's event handler keeps the status in step:

```xpp
class ContosoExpenseRequestApprovalEventHandler implements WorkflowStartedEventHandler, WorkflowCanceledEventHandler, WorkflowCompletedEventHandler
{
    public void started(WorkflowEventArgs _workflowEventArgs)
    {
        ContosoExpenseRequest::setWorkflowStatus(_workflowEventArgs.parmWorkflowContext().parmRecId(), ContosoExpenseRequestApprovalStatus::Submitted);
    }

    public void canceled(WorkflowEventArgs _workflowEventArgs)
    {
        ContosoExpenseRequest::setWorkflowStatus(_workflowEventArgs.parmWorkflowContext().parmRecId(), ContosoExpenseRequestApprovalStatus::Draft);
    }

    public void completed(WorkflowEventArgs _workflowEventArgs)
    {
        ContosoExpenseRequest::setWorkflowStatus(_workflowEventArgs.parmWorkflowContext().parmRecId(), ContosoExpenseRequestApprovalStatus::Approved);
    }

}
```

The approval handler sets `Rejected` on `returned` and `ChangeRequested` on `changeRequested`; its `completed` is empty because the workflow type's `completed` approves the document.

The submit class handles both Submit and Resubmit:

```xpp
public static void main(Args _args)
{
    ContosoExpenseRequest record = _args.record();
    Object caller = _args.caller();

    if (!record || record.TableId != tableNum(ContosoExpenseRequest) || !caller)
    {
        throw error(Error::wrongUseOfFunction(funcName()));
    }

    if (_args.menuItemName() == menuItemActionStr(ContosoExpenseRequestApprovalSubmit))
    {
        WorkflowSubmitDialog submitDialog = WorkflowSubmitDialog::construct(caller.getActiveWorkflowConfiguration());
        submitDialog.run();
        if (submitDialog.parmIsClosedOK())
        {
            Workflow::activateFromWorkflowType(workflowTypeStr(ContosoExpenseRequestApprovalType), record.RecId, submitDialog.parmWorkflowComment(), NoYes::No);
            ContosoExpenseRequest::setWorkflowStatus(record.RecId, ContosoExpenseRequestApprovalStatus::Submitted);
        }
    }
    else
    {
        WorkflowWorkItemTable workItem = caller.getActiveWorkflowWorkItem();
        WorkflowWorkItemActionDialog actionDialog = WorkflowWorkItemActionDialog::construct(workItem, WorkflowWorkItemActionType::Resubmit, new MenuFunction(menuItemActionStr(ContosoExpenseRequestApprovalResubmit), MenuItemType::Action));
        actionDialog.run();
        if (actionDialog.parmIsClosedOK())
        {
            WorkflowWorkItemActionManager::dispatchWorkItemAction(workItem, actionDialog.parmWorkflowComment(), actionDialog.parmTargetUser(), WorkflowWorkItemActionType::Resubmit, _args.menuItemName());
            ContosoExpenseRequest::setWorkflowStatus(record.RecId, ContosoExpenseRequestApprovalStatus::Submitted);
        }
    }

    FormDataSource dataSource = FormDataUtil::getFormDataSource(record);
    if (dataSource)
    {
        dataSource.research(true);
    }
    caller.updateWorkflowControls();
}
```

## After the wizard

1. Add `BSubmitter` and `BApprover` to duties, and those to the roles of requesters and approvers.
2. Build ([Build Project and Model](Build-Project-and-Model)), deploy and synchronize the database (the table has a new field) ([Deploy to Environment](Deploy-to-Environment), [Synchronize Database](Synchronize-Database)).
3. In the web client, open the workflow configuration of the module you picked, create a workflow from your workflow type, set the approvers and activate it.
4. Open the form: the workflow bar shows **Submit** for draft records.

## Labels

The wizard creates one label (ID = the base name, text = your label) in the first `en-US` label file of your model. It is used on the workflow category, type and approval. The enum label is the same label followed by ` status`; the privileges are labelled `Submit ...` and `Approve ...`. The menu items use standard `@SYS` labels. Without a label file the plain text is used.

## How it works

1. The prompts and the table and form changes are in `newWorkflow` in [src/scaffolding/wizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/wizards.ts). It uses the bridge actions `read_object` (table, menu item, the `ModuleAxapta` enum, the form's data sources) and `get_table_fields` (field groups).
2. The elements and the table changes are built in [src/scaffolding/workflow.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/workflow.ts). The workflow approval and type are sent as typed metadata to `create_object`.
3. **All or nothing** for the 17 elements: if one fails, the ones created before it are deleted again.
4. After the elements, `update_object` adds the field and the methods to your table, and `set_element_property` sets the three Design properties of the form. These two steps are not rolled back; when one fails, the summary says what to do by hand.
5. `scripts/scaffold-test.js` runs the wizard's builders on a scratch table, checks that the type lists the approval and that the table update succeeds, builds the model and deletes everything. The generated code is meant to compile without errors or warnings.

## Limitations

- One approval step. Add tasks, conditions or more approvals in the web client's workflow editor or with more workflow elements.
- Only tables of your project's model. For standard tables, standard workflows already exist or you need a different design.
- The Deny outcome is disabled.
- The wizard does not add privileges to duties or configure the workflow in the environment.
- When the table or form change fails, the elements stay; finish the change by hand.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *... belongs to ...; the workflow wizard changes the table, so pick a table of ...* | The table is not in your project's model | Use a table of your model |
| *... already has canSubmitToWorkflow: it is already used by a workflow.* | The table already has workflow methods | Use another table, or extend the existing workflow |
| *Display menu item ... not found.* | Wrong menu item name | Check it with [Open Element](Open-Element) |
| *Form ... is not in ...* or *Form ... has no ... data source* in the summary | The form cannot be changed automatically | Set WorkflowEnabled, WorkflowDatasource and WorkflowType on the form's Design by hand |
| *... could not be changed (...); add the ...Status field and the two methods by hand.* | The table update failed | Add the field and methods shown above |
| The form shows no workflow bar after deploy | No active workflow configuration, or the form settings are missing | Configure and activate the workflow in the web client; check the form's Design properties |

## Related

- [New Element](New-Element)
- [Wizard Table with Form](Wizard-Table-with-Form)
- [Element Designer](Element-Designer)
- [Security View](Security-View)
- [Build Project and Model](Build-Project-and-Model)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
