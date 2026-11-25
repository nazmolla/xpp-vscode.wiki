# Wizard: Custom Service

**New Custom Service…** creates a custom service that external systems call over JSON or SOAP: request and response data contracts, the service class with a `process` operation, the service, a service group that deploys it, and a privilege for the operation. After deployment the operation is at `/api/services/<Base>ServiceGroup/<Base>Service/process`. In Visual Studio you create these six elements by hand.

## When to use it

- An external application must call X++ logic (create orders, post journals, return a computed value) and data entities do not fit.
- You want a request/response contract with error handling and a company context from the start.
- You want the privilege for the operation created with the service, so you can grant it to the calling application's role.

For plain create/read/update/delete of records, a data entity is usually better: see [Wizard Data Entity](Wizard-Data-Entity).

## Before you start

- A D365FO project is open ([D365FO Projects](D365FO-Projects)).
- The metadata server runs ([Connect to Environment](Connect-to-Environment)).
- Optional: an `en-US` label file in your model, for the description label.

## How to use it

### Where to find it

| Place | How |
|---|---|
| Dynamics 365 view | **Create > New Custom Service…** |
| New Element | **Wizards > Custom service** |
| Command Palette | **F&O Studio: New Custom Service…** |

### Prompts

| # | Prompt (title) | What to enter | Example |
|---|---|---|---|
| 1 | **New custom service: name** | Base name with your prefix; the elements get `Service`, `Request`, `Response` and `ServiceGroup` appended | `ContosoOrderImport` |
| 2 | **New custom service: description** | What the service does | `Imports orders from the web shop` |

The grey text is a placeholder, not a default. An empty box or Escape cancels without creating anything.

### Result

The progress notification **Creating service ContosoOrderImport…** shows each element. The final message lists the elements and says: *After deployment the operation is at /api/services/ContosoOrderImportServiceGroup/ContosoOrderImportService/process; add the privilege ContosoOrderImportInvoke to a role for the calling app.* **Open Service Class** opens the service class.

## Elements created

For base name `ContosoOrderImport`:

| Element | Type | Content |
|---|---|---|
| `ContosoOrderImportRequest` | Class | Data contract with `DataAreaId` and `Description` members |
| `ContosoOrderImportResponse` | Class | Data contract with `Success` and `Message` members |
| `ContosoOrderImportService` | Class | The `process` operation |
| `ContosoOrderImportService` | Service | Class = the service class, External name = the same, Description = the label, operation `process` |
| `ContosoOrderImportServiceGroup` | Service group | Auto deploy = Yes, contains the service |
| `ContosoOrderImportInvoke` | Security privilege | Entry point on service operation `ContosoOrderImportService.process` with `Invoke` access |

## Generated code

The request contract (the response is built the same way with `parmSuccess` and `parmMessage`):

```xpp
/// <summary>
/// Request of the ContosoOrderImportService.process operation.
/// </summary>
[DataContractAttribute]
class ContosoOrderImportRequest
{
    DataAreaId dataAreaId;
    Description description;

    /// <summary>
    /// The company the request is for.
    /// </summary>
    [DataMemberAttribute('DataAreaId')]
    public DataAreaId parmDataAreaId(DataAreaId _dataAreaId = dataAreaId)
    {
        dataAreaId = _dataAreaId;
        return dataAreaId;
    }

    /// <summary>
    /// The request data; replace with your fields.
    /// </summary>
    [DataMemberAttribute('Description')]
    public Description parmDescription(Description _description = description)
    {
        description = _description;
        return description;
    }

}
```

The service class runs the work in the requested company, in a transaction, and turns an error into a response instead of a failed call:

```xpp
class ContosoOrderImportService
{
    /// <summary>
    /// Handles one request in the request's company.
    /// </summary>
    /// <param name="_request">The request.</param>
    /// <returns>The result.</returns>
    public ContosoOrderImportResponse process(ContosoOrderImportRequest _request)
    {
        ContosoOrderImportResponse response = new ContosoOrderImportResponse();

        try
        {
            changecompany(_request.parmDataAreaId() ? _request.parmDataAreaId() : curExt())
            {
                ttsbegin;
                // Do the work for _request here.
                ttscommit;
            }
            response.parmSuccess(true);
        }
        catch (Exception::Error)
        {
            response.parmSuccess(false);
            response.parmMessage(infolog.text(infologLine()));
        }
        return response;
    }

}
```

When `DataAreaId` is empty, the current company is used.

## Calling the service

After you build and deploy, the operation is available at:

```
POST https://yourenv.operations.dynamics.com/api/services/ContosoOrderImportServiceGroup/ContosoOrderImportService/process
```

In D365FO JSON services, the body carries each parameter of the operation by name, so the request contract goes under `_request`:

```json
{
    "_request": {
        "DataAreaId": "usmf",
        "Description": "Order 1001 from the web shop"
    }
}
```

The response contains the `Success` and `Message` members. The caller needs a Microsoft Entra ID token for the environment, and its application user needs a role that holds the `ContosoOrderImportInvoke` privilege.

To try the call from VS Code, use [Try Service Operation](Try-Service-Operation): it builds a request body from the data contract and saves the request as an `.http` file.

## After the wizard

1. Replace `Description` in the request with your fields (`parm` methods with `[DataMemberAttribute('Name')]`), and add fields to the response if the caller needs data back.
2. Write the work inside the `ttsbegin`/`ttscommit` block.
3. Add `ContosoOrderImportInvoke` to a duty and role for the calling application ([Security View](Security-View)).
4. Build and deploy ([Build Project and Model](Build-Project-and-Model), [Deploy to Environment](Deploy-to-Environment)).
5. Test the call with [Try Service Operation](Try-Service-Operation).

## Labels

The wizard creates one label (ID = the base name, text = the description) in the first `en-US` label file of your model. It is used as the service and service group description, the privilege label and in the service class's doc comment. Without a label file the plain text is used.

## How it works

1. The prompts are in `newService` in [src/scaffolding/wizards.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/wizards.ts); the elements are built by `serviceElements` in [src/scaffolding/service.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/scaffolding/service.ts).
2. The service and service group are sent as typed metadata (class, operations, services, auto deploy) to the `create_object` bridge action; the metadata server saves them through Microsoft's metadata API.
3. **All or nothing:** if one element fails, the ones created before it are deleted again, and the error names the failing element.
4. `scripts/scaffold-test.js` creates a service with these builders, builds the model, and deletes the elements. The generated code is meant to compile without errors or warnings.

## Limitations

- One operation, `process`. Add more methods to the class and operations to the service in the [Element Designer](Element-Designer).
- The request contract has placeholder members; the wizard does not design your payload.
- The wizard does not grant the privilege to a role or register the calling application in the environment.
- Any error is caught as `Exception::Error` and its last infolog line returned; other exception types are not handled.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *Class ContosoOrderImportRequest: ... already exists ...* | A generated name is taken | Choose another base name |
| The wizard closes without creating anything | A prompt was empty or cancelled | Run it again |
| The call returns 404 after deploy | The service group was not deployed, or the URL differs | Check the group and service names; they are in the URL as created |
| The call returns 401 or 403 | Token or authorization problem | Check the token's audience and that the application user's role has the `...Invoke` privilege |
| `Success` is false with a message | The X++ code raised an error | Read the message; debug with the [Debugger](Debugger) |

## Related

- [New Element](New-Element)
- [Try Service Operation](Try-Service-Operation)
- [Wizard Data Entity](Wizard-Data-Entity)
- [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration)
- [Security View](Security-View)
- [Debugger](Debugger)
