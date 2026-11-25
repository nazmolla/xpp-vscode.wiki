# Test Explorer

F&O Studio adds your project's SysTest classes to VS Code's Testing view (the Test Explorer). Each test class is a node,
each test method a child. Run a method, a class or all of them with **Run on environment**: the tests run on your
unified developer environment through the same runner as [Run Tests](Run-Tests), and each method shows passed, failed
or skipped with its duration and failure message. This is the VS Code counterpart of Visual Studio's Test Explorer for
X++ tests.

## When to use it

- To see all test methods of your project at a glance and run any subset.
- To rerun only the failed tests after a fix.
- To read the assertion message and Infolog of a failed test next to the test.

## Before you start

- An open D365FO project that contains your test classes (see [D365FO Projects](D365FO-Projects)). Discovery reads the
  project's classes.
- A unified developer environment (UDE), selected and signed in. Discovery works on any environment, but running needs
  a UDE.
- The tests must be built and deployed: they run against the code deployed to the environment. See
  [Build Project and Model](Build-Project-and-Model) and [Deploy to Environment](Deploy-to-Environment).
- Test classes extend a class whose name contains `Test` (for example `SysTestCase`); test methods are public and start
  with `test` or carry `[SysTestMethod]`. See [Run Tests](Run-Tests) for an example.

## How to use it

1. Open the Testing view (the beaker icon in the activity bar, or **View: Show Testing**).
2. The **X++ tests** controller lists the test classes of the open project. Expand a class to see its test methods.
   - Discovery runs when the Testing view first loads the tests.
   - After you add test classes or methods, click **Refresh Tests** in the Testing view's title bar.
3. Run tests:
   - hover a method or class and click its run button;
   - or click **Run Tests** at the top of the view to run everything;
   - or right-click and choose **Run Test**.
   The run profile is called **Run on environment**; it is the default (and only) profile.
4. While the tests run, the items show as queued, then running. The **Test Results** panel shows
   the same progress lines as the **X++ Tests** output of [Run Tests](Run-Tests), followed by the summary.
5. When results arrive, each method shows:
   - **passed**, with its duration;
   - **failed**, with the assertion message and, when there is one, "Infolog: ..." below it;
   - **skipped**, when the environment did not execute it or returned no result for it.
6. Click a test item's **Go to Test** to open the class's code view.

### What a run includes

- Running a class runs all its test methods, except methods you excluded in the request.
- Running a method runs only that method.
- When you run methods of several classes, all selected methods go to the environment in one test suite.

### A typical loop

1. Write or change a test class in your project (or let the **F&O Test Engineer** agent write it; see
   [Generate SysTest Class](Generate-SysTest-Class)).
2. Build the project (`Ctrl+Shift+B` in the code view).
3. Deploy the package ([Deploy to Environment](Deploy-to-Environment)); check that the project item in the status bar no
   longer shows the cloud-upload icon.
4. Click **Refresh Tests** if you added methods, then run the class.
5. Open a failed test's message to read the assertion and the Infolog, fix the code, and repeat from step 2.
6. Use VS Code's **Rerun Failed Tests** to run only the failures again.

## Options and settings

There are no Test Explorer settings. VS Code's own testing settings (for example whether the Testing view opens on a
failure) apply as usual.

## How it works

[src/testExplorer.ts](https://github.com/nazmolla/xpp-vscode/blob/main/src/testExplorer.ts) creates a VS Code test
controller `xppTests` ("X++ tests"):

- **Discovery** calls the same `discoverTests` as [Run Tests](Run-Tests) with no classes, so it reads the classes of the
  open project through the metadata server (`read_object`) and keeps public `test*` or `[SysTestMethod]` methods of
  classes that extend a `*Test*` class. Classes become items with the id `<Class>`, methods items with the id
  `<Class>.<method>`. Both point at the class's code view.
- **Running** first checks the environment: on a cloud-hosted or VHD environment every selected test errors with "Tests
  run through Dataverse, which only unified developer environments have." Otherwise it passes the selected classes and
  method names to `runTests`
  ([core/src/tests.ts](https://github.com/nazmolla/xpp-vscode/blob/main/core/src/tests.ts)), which uploads the suite to
  Dataverse, starts `msprov_unittestexecutiononfinopsasync`, polls, and downloads the `.trx` result. See
  [Run Tests](Run-Tests) for those steps.
- **Matching results.** TRX test names are `Class.method`, sometimes with a namespace in front; a result matches a test
  item when its name equals the item id or ends with `.<id>` (case-insensitive).
- **Outcomes.** `Passed` becomes passed with the duration converted from the TRX format `hh:mm:ss.fffffff`; `NotExecuted`
  and `Skipped` become skipped; every other outcome becomes failed with the message and Infolog. A test without a result
  is skipped.
- **Errors.** If the run itself fails (no environment selected, sign-in, timeout, the suite failed on the environment),
  every selected test errors with that message.

## Differences from the Run Tests command

| | Test Explorer | Run Tests command | `xpp_run_tests` |
|---|---|---|---|
| Choose tests | Any methods or classes | The project's tests, or one class from a context menu | `classes`, `methods` |
| Built-versus-deployed warning | No | Yes (**Deploy First** / **Continue**) | Yes, in the result text |
| Results | Per test item | **X++ Tests** output and a message | Text for the agent |
| Timeout | 30 minutes | 30 minutes | `timeoutMinutes`, default 30 |

Because the Test Explorer does not warn when your build is newer than the last deploy, check the project item in the
[Status Bar](Status-Bar) first: a cloud-upload icon means the environment runs older code.

## Limitations

- UDEs only for running; on cloud-hosted and VHD environments, run tests from Visual Studio on the VM.
- Only the open project's classes are discovered. Test classes outside the project do not appear.
- There is no debug profile and no coverage profile.
- Items open the class code view, not the method line.
- Tests run the deployed code; a build alone does not change what is tested.
- Cancelling stops waiting; the run may continue on the environment.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A single item "Discovery failed: Pass test classes, or open a D365FO project whose test classes should run." | No project is open. | Open the project, then click **Refresh Tests**. |
| The Testing view is empty | The project has no class that matches the discovery rules. | Check that the class extends `SysTestCase` (or a `*Test*` base) and its methods are public and start with `test`. |
| A new test method is missing | Discovery runs on load and on refresh only. | Click **Refresh Tests**. |
| Every test errors with the same message | The run failed as a whole (environment, sign-in, timeout). | Read the message; see [Run Tests](Run-Tests) troubleshooting. |
| Tests are skipped | The environment returned no result for them. | Check that the package is deployed and the classes exist on the environment. |
| A fixed test still fails | The fix is built but not deployed. | Deploy, then run again. |

## Related

- [Run Tests](Run-Tests)
- [Generate SysTest Class](Generate-SysTest-Class)
- [Deploy to Environment](Deploy-to-Environment)
- [Status Bar](Status-Bar)
- [Agents for Developers](Agents-for-Developers)
