# Generate SysTest Class

Generate SysTest Class creates a unit test class for an X++ class: a `SysTestCase` subclass with one test method per
public method, each laid out as Arrange, Act and Assert. The variant **Generate SysTest Class with Test Data (ATL)**
also creates test data (customers, vendors, items, warehouses, sites) with Microsoft's Acceptance Test Library and
adds the model references it needs. Visual Studio has no generator for X++ tests; you write the class from scratch.

## When to use it

- You wrote a class and want a test skeleton for every public method in one step.
- You want to start testing an existing class and need a structure to fill in.
- The class works with customers, vendors, items, warehouses or sites and you want test records without writing the
  setup code.

## Before you start

- The class to test must exist and have at least one public method (other than `new`, `classDeclaration` and
  `main`).
- The test class is created in your project's model, or in one of your models that you pick.
- For the ATL variant, your model must reference the packages `AtlFoundation` and `AtlApplicationSuite`. F&O Studio
  offers to add them.
- To run the tests you need [Run Tests](Run-Tests) or the [Test Explorer](Test-Explorer). On a UDE tests run against
  the deployed code, so deploy first.

## How to use it

1. Start the command:
   - Right-click a class in **Application Explorer** or the **D365FO Project** view and choose
     **Generate SysTest Class** or **Generate SysTest Class with Test Data (ATL)**.
   - Right-click the root node of a class in the [Element Designer](Element-Designer) and choose
     **Generate SysTest Class**.
   - Run **F&O Studio: Generate SysTest Class** or **F&O Studio: Generate SysTest Class with Test Data (ATL)** from
     the Command Palette. If a class is open in the code view, that class is used; otherwise you type part of a class
     name and pick the class.
2. If you have no active project, pick the model for the test class.
3. Enter the test class name. The default is `<Class>Test`. The name must not exist yet.
4. For the ATL variant, if your model lacks the ATL references, a message says
   `<model> needs references to AtlFoundation and AtlApplicationSuite to use the Acceptance Test Library.` Click
   **Add References** to add them to the model (see [Models and Model Dependencies](Models-and-Model-Dependencies)).
5. F&O Studio creates the class, adds it to the project and opens it in the code view. The status bar shows
   `Created <TestClass> with N test method(s). Fill in the expected values, then run it with Run Tests.`
6. Fill in the expected values and the checks, build, and run the tests.

## What is generated

### The class

```xpp
[SysTestTarget(classStr(ContosoCreditCheck), UtilElementType::Class)]
public final class ContosoCreditCheckTest extends SysTestCase
{
}
```

The `SysTestTarget` attribute links the test class to the class under test.

### One test method per public method

For each public method of the class itself (not inherited ones), a method `test<MethodName>` with the
`[SysTestMethod]` attribute. When two methods would get the same name, a number is added (`testPost2`).

- **Arrange**
  - For an instance method, the object under test: `<Class>::construct()` when the class has a public static
    `construct()` without parameters, otherwise `new <Class>()`.
  - A local variable for each parameter, named after the parameter without the leading `_`. Parameters with a
    default value get it; `boolean`, `int`, `int64`, `real` and `str` get a sample value (`true`, `1`, `1`, `1.0`,
    `"Test"`); other types are declared without a value.
  - For methods that return a primitive type, a variable `expected` for you to fill in.
- **Act**: the call, with the result stored in `result` when the method returns a value.
- **Assert**
  - `void` methods: a comment where you check the side effects.
  - Primitive return types (`int`, `str`, `boolean`, `date`, `real`, `utcdatetime`, `container`, `guid`, `RecId`
    and similar): `this.assertEquals(expected, result, '<method> returns the expected value');`
  - Other return types (tables, classes, EDTs, enums): `this.assertNotNull(result, '<method> returns a value');`.
    Types are recognized by name, so a method returning an EDT such as `CustAccount` gets `assertNotNull`; change it
    to `assertEquals` when you compare values.

Example for a class with the method `public boolean isOnHold(CustAccount _accountNum)`:

```xpp
[SysTestMethod]
public void testIsOnHold()
{
    // Arrange
    ContosoCreditCheck target = ContosoCreditCheck::construct();
    CustAccount accountNum;
    boolean expected;

    // Act
    boolean result = target.isOnHold(accountNum);

    // Assert
    this.assertEquals(expected, result, 'isOnHold returns the expected value');
}
```

### With test data (ATL)

The ATL variant reads the source of the class and looks for these table names. For each one found, every test method
gets a record from the Acceptance Test Library:

| Table in the class's code | Variable | Expression |
|---|---|---|
| `CustTable` | `customer` | `data.cust().customers().default().record()` |
| `VendTable` | `vendor` | `data.vend().vendors().default().record()` |
| `InventTable` | `item` | `data.products().items().default()` |
| `InventLocation` | `warehouse` | `data.invent().warehouses().default()` |
| `InventSite` | `site` | `data.invent().sites().default()` |

A parameter of one of these types is passed the ATL variable instead of an empty local. The class also gets a member
`AtlDataRootNode data;` and a `setUp` method:

```xpp
/// <summary>
/// Test data from the Acceptance Test Library, created in the test's transaction and rolled back after it.
/// </summary>
public void setUp()
{
    super();
    data = AtlDataRootNode::construct();
}
```

Example for `public boolean isOnHold(CustTable _custTable)` in a class whose code uses `CustTable`:

```xpp
[SysTestMethod]
public void testIsOnHold()
{
    // Arrange
    CustTable customer = data.cust().customers().default().record();
    ContosoCreditCheck target = ContosoCreditCheck::construct();
    boolean expected;

    // Act
    boolean result = target.isOnHold(customer);

    // Assert
    this.assertEquals(expected, result, 'isOnHold returns the expected value');
}
```

## Options and settings

There are no settings. The test class name is asked each time.

## How it works

1. [src/productivity/generateTests.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/productivity/generateTests.ts)
   gets the class from the tree node, the code view or a picker.
2. It reads the class's members with the bridge action `type_members` and keeps public methods owned by the class.
   Method headers are parsed to get parameters, default values and the return type.
3. For the ATL variant it reads the class source (`read_object`) to find the table names, and the model's references
   (`get_model`); **Add References** calls `update_model`.
4. It checks that the test class name is free (`find_object`), builds the declaration and the methods, and creates the
   class with `create_object` through the metadata API, then `add_to_project`.
5. The new class opens in the [X++ Code View](XPP-Code-View).

## Limitations

- Classes only. Tables, forms and other element types are not supported.
- The generated tests compile but test nothing until you fill in the expected values and assertions.
- Protected, private and inherited methods get no test.
- ATL data covers five tables only, with the library's default records.
- Non-primitive parameters (other than the ATL tables) are declared but not created; set them up yourself.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Tests can be generated for classes only.` | The element is not a class. | Run it on a class. |
| `<class> has no public methods to test.` | All methods are protected, private, inherited, or `new`/`main`. | Add public methods, or write tests by hand. |
| `Class <name> already exists. Choose another name.` | The test class name is taken. | Enter another name. |
| Build errors about `AtlDataRootNode` | The model does not reference the ATL packages. | Run the ATL variant again and click **Add References**, or add `AtlFoundation` and `AtlApplicationSuite` in [Models and Model Dependencies](Models-and-Model-Dependencies). |

## Related

- [Run Tests](Run-Tests)
- [Test Explorer](Test-Explorer)
- [Build Project and Model](Build-Project-and-Model)
- [Models and Model Dependencies](Models-and-Model-Dependencies)
- [Run Snippet](Run-Snippet)
- [Agents for Developers](Agents-for-Developers)
