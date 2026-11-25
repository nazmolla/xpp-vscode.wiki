# Run Tests

**Run Tests** runs X++ SysTest classes on your unified developer environment (UDE), the way Visual Studio's Test
Explorer does for UDEs: F&O Studio sends a test suite to the environment through Dataverse, the environment's cloud
runtime runs the tests against the code deployed there, and F&O Studio downloads and shows the result of every test
method. The same runner serves the **Run Tests** command, VS Code's [Test Explorer](Test-Explorer) and the Copilot tool
`xpp_run_tests`.

## When to use it

- After you build and deploy a change, to check it with your unit tests.
- When Copilot wrote or changed a SysTest class and should prove that it passes.
- To run one test class from the Application Explorer, the project view or the element designer.

## Before you start

- **A unified developer environment.** Tests run through Dataverse, which only UDEs have. On cloud-hosted and VHD
  environments the command is hidden; if you run it anyway it fails with "Tests run through Dataverse, which only
  unified developer environments have. On a cloud-hosted or VHD environment, run them from Visual Studio on the VM."
- **A selected environment you are signed in to.** See [Connect to Environment](Connect-to-Environment) and
  [Sign In and Authentication](Sign-In-and-Authentication).
- **An open D365FO project.** The tests run from the package of the project's model, even when you start them from a
  class elsewhere.
- **Built and deployed code.** The tests run against the code deployed to the environment, not your last build. Build
  ([Build Project and Model](Build-Project-and-Model)) and deploy ([Deploy to Environment](Deploy-to-Environment))
  first.
- **Test classes F&O Studio can find:**
  - the class declaration extends a class whose name contains `Test` (for example `SysTestCase`, or your own base
    class such as `ContosoTestBase`);
  - test methods are public (not `private` or `protected`) and either start with `test` or carry `[SysTestMethod]`.

Example test class:

```xpp
class ContosoOrderStatusTest extends SysTestCase
{
    public void testDefaultStatus()
    {
        ContosoOrderStatusTable record;
        record.initValue();
        this.assertEquals(ContosoOrderStatus::Open, record.Status);
    }

    [SysTestMethod]
    public void statusCanBeClosed()
    {
        this.assertTrue(ContosoOrderStatusHelper::canClose(ContosoOrderStatus::Open));
    }
}
```

To create a test class, see [Generate SysTest Class](Generate-SysTest-Class).

## How to use it

### Run the project's tests

1. Run **F&O Studio: Run Tests** from the command palette, click **Build and check > Run Tests** in the **Dynamics 365**
   view, or use **Check** > **Run Tests** in the title bar of the **D365FO Project** view.
2. If the project's model was built after its last deploy from this machine, a warning asks first:
   "<model> was built (...) after its last deploy (...). Running tests uses the deployed code."
   - **Deploy First** starts [Deploy Models to Environment](Deploy-to-Environment) and does not run the tests; run them
     again after the deploy.
   - **Continue** runs the tests against the code on the environment.
3. The **X++ Tests** output opens and a notification "Running X++ tests" shows progress. Click **Cancel** to stop
   waiting.
4. When the run ends, a message shows the first line of the summary: an information message when every test passed, an
   error message otherwise.

### Run one class

Right-click a class in the **Application Explorer** or the **D365FO Project** view, or right-click in the
[Element Designer](Element-Designer) of a class, and choose **Run Tests**. Only that class runs. If the class has no
test methods, the message is the "No tests found" text below.

### Read the result

The **X++ Tests** output shows the progress lines and a summary:

```text
Discovered 2 test(s) in 1 class(es).
Suite: ...\xpp-vscode-tests\1764090000000\ContosoExtensions_0_done.tsx
Uploading test suite to Dataverse...
Starting execution on the cloud runtime...
  status: <state> / <status>
  status: <state> / <status>
Downloading results...
TESTS FAILED: 1 passed, 1 failed, 0 skipped (of 2 requested) on https://yourorg.crm.dynamics.com.
  PASSED ContosoOrderStatusTest.testDefaultStatus (00:00:00.8120000)
  FAILED ContosoOrderStatusTest.statusCanBeClosed (00:00:01.0450000)
    <assertion message>
    Infolog: <Infolog text of the failed test>
```

- The first line counts passed, failed and skipped tests (NotExecuted and Skipped count as skipped).
- Each test has its outcome and duration; failures show the assertion message and the Infolog.
- If no results come back, the summary says: "No results were returned. Check that the package is deployed and the
  test classes exist on the environment."

The status lines show the state and status of the environment's test suite record; their exact text comes from the
environment.

### Run tests with Copilot

The language model tool `xpp_run_tests` (reference it in chat as `#xppRunTests`) runs the same tests. VS Code asks you
to confirm first: "The tests run on the connected environment against the deployed code and may create test data
there." Inputs:

| Input | Effect | Default |
|---|---|---|
| `classes` | Test class names. | Every test class of the active project |
| `methods` | Only these test methods of the given classes. | All test methods |
| `timeoutMinutes` | How long to wait for results. | 30 |

When the build is newer than the last deploy, the tool's result starts with a warning that the tests ran against the
deployed code. The **F&O Test Engineer** agent writes SysTest classes and runs them this way; see
[Agents for Developers](Agents-for-Developers).

## Options and settings

There are no test-specific settings. The run uses the selected environment and the open project.

## How it works

The runner is in the VS Code-free core library,
[core/src/tests.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/tests.ts); the command and the agent
tool are registered in [src/tests.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/tests.ts).

1. **Discovery.** Without classes in the request, the test classes are the classes of the open project. Each class is
   read through the metadata server (bridge action `read_object`). Classes whose declaration does not extend a `*Test*`
   class are skipped; public methods that start with `test` or carry `[SysTestMethod]` are tests.
2. **Test suite.** F&O Studio writes a test suite file `<model>_0_done.tsx` in `%TEMP%\xpp-vscode-tests\<timestamp>`, in
   the XML format of Visual Studio's test adapter: one `TestCaseInformation` per test with the name `Class.method`, the
   fully qualified name `Dynamics.AX.Application.Class.method`, the executor `executor://SysTestExecutor/v1` and the
   test source `<runtime packages folder>\<model>\bin\Dynamics.AX.<model>.dll`.
3. **Upload.** It creates an `msprov_unittestsuites` record in the environment's Dataverse and uploads the suite into
   its `msprov_unittestsuiteconfig` file column.
4. **Execution.** It calls the Dataverse action `msprov_unittestexecutiononfinopsasync` with the suite, which starts a
   system job.
5. **Polling.** Every 5 seconds it reads the system job (`asyncoperations`) and the suite record's state and status,
   until the suite is completed or inactive, the job fails, or the timeout (30 minutes by default) passes.
6. **Results.** It downloads `msprov_unittestresult` (a zip with `.trx` files, or one `.trx`), extracts it and reads
   every `UnitTestResult`: test name, outcome, duration, message and Infolog.

Sign-in uses your Microsoft account in VS Code (a Dataverse token for the selected environment). The
built-versus-deployed warning comes from the deploy state that F&O Studio records on this machine (see
[Status Bar](Status-Bar)).

## Limitations

- UDEs only. On cloud-hosted and VHD environments, run tests from Visual Studio on the VM.
- Tests run the deployed code. A build alone does not change what is tested.
- The test package is always the package of the open project's model.
- Discovery is by name pattern: a test class whose base class name does not contain `Test` is not found.
- Cancelling stops waiting; the test run may continue on the environment.
- Tests may create data on the environment; write tests that create their own data.
- There is no debug run profile; **Run Tests** only runs.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Tests run through Dataverse, which only unified developer environments have." | Cloud-hosted or VHD environment. | Run tests from Visual Studio on the VM. |
| "Open a D365FO project first: tests run from the package of the project's model." | No project is open. | Open the project that holds the tests. |
| "No tests found. Test classes must extend SysTestCase (or a subclass) and test methods must be public and start with "test" or carry [SysTestMethod]." | Discovery found no test methods. | Check the class declaration and method names. |
| "Class <name> not found." | A class passed to the tool does not exist. | Check the class name. |
| "No environment selected." | No environment is selected in this window. | Run **Connect to Environment** or **Select Environment**. |
| "Timed out after 30 minutes waiting for test results" | The run took longer than the timeout. | Pass a larger `timeoutMinutes` to the agent tool, or run fewer tests. |
| "Test execution job failed (...)" or "Test suite ended with status ..." | The environment could not run the suite. | Check that the package is deployed; deploy and run again. |
| Old behaviour is tested | The build is newer than the deploy. | Choose **Deploy First**, then run the tests again. |

## Related

- [Test Explorer](Test-Explorer)
- [Generate SysTest Class](Generate-SysTest-Class)
- [Deploy to Environment](Deploy-to-Environment)
- [Status Bar](Status-Bar)
- [Agent Tools: Build and Data](Agent-Tools-Build-and-Data)
- [Scenario: Build a Feature End to End](Scenario-Build-a-Feature-End-to-End)
