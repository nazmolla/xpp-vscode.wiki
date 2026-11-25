# Try Service Operation

**Try Service Operation…** calls an operation of a custom service on the active environment with your own Microsoft
sign-in. F&O Studio fills a JSON request body from the operation's parameters and data contracts, lets you edit it,
asks before it calls (a service may change data), and shows the response in an editor. You can save the request as an
`.http` file without the access token. Visual Studio has no equivalent; developers usually test custom services with
Postman or a small client. This feature is a **preview**: it has not been verified end to end on a live environment.

## When to use it

- You built a custom service (for example with [Wizard: Custom Service](Wizard-Custom-Service)) and want to call it
  after deploying it.
- An integration fails and you want to send the same request yourself and read the error.
- You need a request body template for the integration team.

## Before you start

- The service, its class and its data contracts are in your metadata. F&O Studio reads them locally to build the
  body.
- The service is in a **service group**, and the group is deployed on the environment
  ([Deploy to Environment](Deploy-to-Environment)). Custom services are published as
  `/api/services/<ServiceGroup>/<Service>/<Operation>`.
- The active environment has a web client URL (`CloudInstanceURL` in its configuration), as environments set up with
  [Connect to Environment](Connect-to-Environment) and cloud-hosted or VHD machines have.
- Your Microsoft account is a user of the environment with access to the service operation. VS Code asks you to sign
  in the first time.
- To save requests, a folder open in the workspace.

## How to use it

Example service: `ContosoOrderService`, class `ContosoOrderServiceClass` with an operation `getOrderStatus`, in the
service group `ContosoOrderServiceGroup`.

1. In **Application Explorer** or the project view, right-click the service and choose **Try Service Operation…**.
   The command is not in the Command Palette.
2. **Operation.** Pick the operation from the service's operations (title `<Service>: operation`).
3. **Service group.** Enter the service group that publishes the service. The box is prefilled with the service name
   without the `Service` suffix plus `ServiceGroup` (here `ContosoOrderServiceGroup`). The name must be a single word
   (letters, digits, underscore).
4. A JSON document opens with the request body built from the operation's parameters, for example:

   ```json
   {
       "_contract": {
           "SalesId": "",
           "IncludeLines": false
       }
   }
   ```

   Here the operation's method is `getOrderStatus(ContosoOrderStatusContract _contract)`; the contract is shown
   below.

5. Edit the body: fill in the values you want to send. Keep the document open.
6. A notification says `Edit the request body of <Service>.<operation>, then send it.` with two buttons:
   - **Send**: a modal asks `Call <Service>.<operation> on the environment?` ("The service runs its code with your
     account and may change data."). Choose **Call** to send.
   - **Save as .http**: saves the request without calling it.
   The body is read from the document when you click the button, so edit it first.
7. After **Call**, a progress notification shows `POST <Service>.<operation>…`.
8. The response opens beside the editor, pretty-printed when it is JSON, with the request line and status as comments:

   ```jsonc
   // POST /api/services/ContosoOrderServiceGroup/ContosoOrderService/getOrderStatus
   // 200 OK
   {
     "Status": "Open"
   }
   ```

9. A notification shows the status with a **Save as .http** button.

### How the body is built

F&O Studio reads the service's class and finds the method behind the operation. Each parameter becomes a property
named like the parameter:

| Parameter type | Sample value |
|---|---|
| `str` | `""` |
| `int`, `int64` | `0` |
| `real` | `0.0` |
| `boolean` | `false` |
| `date` | `"1900-01-01"` |
| `utcdatetime` | `"1900-01-01T00:00:00Z"` |
| A data contract class | An object with one property per `DataMember` method |
| Anything else (extended data types, enums, unknown types) | `""` |

For a data contract, each method with a `DataMember` attribute becomes a property. Its name is the attribute's
argument (`[DataMember('SalesId')]`), or the method name without `parm` when the attribute has none. Its value follows
the method's return type, using the same table. Contracts inside contracts are expanded up to three levels; deeper
ones are `null`.

A contract like this:

```xpp
[DataContract]
class ContosoOrderStatusContract
{
    SalesId salesId;
    boolean includeLines;

    [DataMember('SalesId')]
    public SalesId parmSalesId(SalesId _salesId = salesId)
    {
        salesId = _salesId;
        return salesId;
    }

    [DataMember('IncludeLines')]
    public boolean parmIncludeLines(boolean _includeLines = includeLines)
    {
        includeLines = _includeLines;
        return includeLines;
    }
}
```

gives `{ "SalesId": "", "IncludeLines": false }` for that parameter. `SalesId` is an extended data type, so it gets an
empty string; fill in a value.

### Save as .http

**Save as .http** writes `.xpp/requests/<Service>.<operation>.http` in the first workspace folder and opens it:

```http
@baseUrl = https://yourenv.operations.dynamics.com
# @token: an access token for @baseUrl (for example from az account get-access-token --resource @baseUrl)

### ContosoOrderService.getOrderStatus
POST {{baseUrl}}/api/services/ContosoOrderServiceGroup/ContosoOrderService/getOrderStatus
Authorization: Bearer {{token}}
Accept: application/json
Content-Type: application/json

{
    "_contract": {
        "SalesId": "SO-000123",
        "IncludeLines": false
    }
}
```

The access token is never written. Define the `token` variable yourself (for example `@token = <access token>` in a
line you do not commit) to run the file with an `.http` client such as the REST Client extension. Saving again
overwrites the file.

## Options and settings

There are no settings. The URL comes from the active environment's configuration (`CloudInstanceURL`).

## How it works

[src/integration.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/integration.ts):

1. Reads the service with the bridge action `read_object` (`AxService`): its class and its operations (name and
   method name).
2. Reads the class with `read_object` (`AxClass`), takes the operation's method source and its parameter list.
3. For each parameter type that is not a primitive, tries to read a class of that name; when it is one, its
   `DataMember` methods become the object's properties.
4. Opens the body as an untitled JSON document.
5. On **Send** and **Call**, gets an access token from VS Code's Microsoft authentication provider for the scope
   `<origin>/.default` of the environment's web client URL, and sends
   `POST <origin>/api/services/<group>/<service>/<operation>` with `Authorization: Bearer <token>`,
   `Accept: application/json` and `Content-Type: application/json`.
6. Shows the response; JSON is pretty-printed, anything else as it came.
7. **Save as .http** writes the request in REST Client format with `{{baseUrl}}` and `{{token}}`.

Only the active environment's own origin is called. The token is kept in memory for the request only.

## Limitations

- Preview, not verified end to end on a live environment.
- The service group is not looked up; you type it.
- The body is a starting point. Extended data types, enums and collection types (`List`) get an empty string;
  fill them in. The body is built from the first parameter list in the method's source, so an attribute with
  arguments written before the method declaration can give a wrong body: check it against the method.
- No retries or paging. One call per run.
- The service runs with your account and its security: a missing privilege gives an error, not data.
- Service calls can change data. Use a development environment.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Service <Name> not found." | The service is not in your metadata | Check the name |
| The operation list is empty | The service has no operations | Add operations to the service |
| "A service group name." | The service group box contains spaces or other characters | Enter a single word |
| "The active environment has no web client URL (CloudInstanceURL)." | The configuration has no web client URL | Reconnect with [Connect to Environment](Connect-to-Environment) |
| `404 Not Found` | Wrong service group, or the group is not deployed | Check the group that holds the service; deploy it |
| `401 Unauthorized` | Your account has no access to the environment | Sign in with a user of the environment ([Sign-In and Authentication](Sign-In-and-Authentication)) |
| `500` with an X++ error in the body | The operation threw an error | Read the message; debug the operation ([Debugger](Debugger)) |
| A body property is `""` where a number is expected | Extended data types and enums are not resolved | Replace the value before sending |
| "Open a workspace folder to save requests." | No folder open | Open the project folder, then save again |

## Related

- [Try Data Entity (OData)](Try-Data-Entity-OData)
- [Wizard: Custom Service](Wizard-Custom-Service)
- [Deploy to Environment](Deploy-to-Environment)
- [Debugger](Debugger)
- [Sign-In and Authentication](Sign-In-and-Authentication)
- [Scenario: Expose Data to an Integration](Scenario-Expose-Data-to-an-Integration)
