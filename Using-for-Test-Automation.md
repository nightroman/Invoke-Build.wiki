
Invoke-Build happens to be useful for test automation, especially in PowerShell
oriented projects. It is easy and natural to organize PowerShell tests as tasks
in build scripts. The following supportive features are offered right away:

* `assert` and `equals` are must have features.
* Tests start, end, output, and duration logging.
* Tests are invoked individually or by sets (`*, **`).
* Tests may have dependencies and hierarchical structure.
* Tests have easy access to files using relative file paths.
* Tests are invoked once even if referenced by multiple parents.
* Build results can be obtained for detailed analysis and reports.

At the same time Invoke-Build is not specifically designed to be a test system.
Nevertheless, for small projects like itself it does the job very well. Small
or not, there are more than 200 test tasks and their maintenance is easy.

---
### The batch tasks * and **

The special tasks `*` and `**` are used in order to make invocation of tests
easy. The following command invokes all tasks (tests) defined in the script:

```powershell
    Invoke-Build * Smoke.test.ps1
```

The task `**` invokes `*` for all files `*.test.ps1` found in the directory
*Tests* and its subdirectories:

```powershell
    Invoke-Build ** Tests
```

When the switch `Safe` is used together with `**` then build failures stop
current test scripts, not the whole testing, invocation of remaining test
scripts continues:

```powershell
    Invoke-Build ** -Safe
```

Note that it makes sense to use `Safe` together with `Summary` or `Result`. The
switch `Summary` tells to print task info including errors after the build. The
parameter `Result` can be used in order to get build data for further detailed
analysis and reports, see [[Build Analysis]].

With `*` and `**` there is no need to call tests individually or register them
for testing. As soon as a test task is added to a script, it gets invoked when
a script is invoked with `*`. Note that dependencies are taken into account,
`*` invokes task trees starting from roots. As a result, explicitly defined
test order is preserved. Without dependencies tasks are invoked in their
natural order in scripts.

Unlike `**`, the batch task `*` is found useful not just for tests. Some
scripts may be designed so that their tasks should be invoked together.

---
### Examples in projects

Below is the list of some projects where all tests are implemented as tasks and
run by Invoke-Build exclusively. The links are project directories with tests.

- [Invoke-Build](https://github.com/nightroman/Invoke-Build/tree/master/Tests)
- [Mdbc](https://github.com/nightroman/Mdbc/tree/master/Tests)
- [PowerShelf](https://github.com/nightroman/PowerShelf/tree/master/Demo)
- [SplitPipeline](https://github.com/nightroman/SplitPipeline/tree/master/Tests)

Interestingly, these projects use Invoke-Build for its main goal, automation of
project tasks. It is very convenient that the tool which is already in use can
be used for running project tests as well. There is nothing new to learn for
this, in most cases tests are one action tasks with `assert` and `equals`
statements which compare test results with expected.

The project [PowerShellTraps](https://github.com/nightroman/PowerShellTraps) is
a collection of PowerShell traps, bugs, and oddities presented by demo scripts
and covered by tests. Tests are invoked by `Invoked-Build ** -Safe`.

---
