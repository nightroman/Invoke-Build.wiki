
Invoke-Build happens to be useful for test automation, especially in PowerShell
oriented projects. If one already uses Invoke-Build for build automation then
the test automation tool is also at hands.

It is easy and natural to organize PowerShell tests as tasks in build scripts.
The following supportive features are offered by the engine right away:

* Test start/end/output logging;
* Test duration time measurement;
* Tests may have dependencies and hierarchical structure;
* Tests are invoked individually or in batches (scripts or trees);
* Tests have easy access to input files using relative file paths;
* Tests are invoked at most once even if triggered by multiple parents;
* When called with `*`, all tests are invoked, nothing is missing by mistake.

At the same time Invoke-Build is not specifically designed to be a test system.
That is why there are shortcomings. Some of them are

* Log is just bulk of text and this is not quite configurable;
* Analysis of test results is possible but not right out-of-the-box;
* There is no time limit, the engine does not stop tests running too long [1];
* A failed test stops testing unless it is called protected by other tests [1].

[1] These issues can be partially bypassed by using several test scripts and
invoking them as parallel builds by *Invoke-Builds.ps1*.

## Invoke-Build is tested by itself

The Invoke-Build package includes a number of build scripts in *Demo*. They
represent the hierarchy of tests testing the build engine. The root script
*.build.ps1* with its default task `.` triggers all the tests. Tests are
grouped by categories in scripts. Some test sets are ordered using task
dependencies.

## The batch task *

The special task `*` is used in order to make invocation of tests easier. The
following command invokes all tasks (tests) defined in the script:

    Invoke-Build * InvalidTasks.build.ps1

With `*` there is no need to call tests individually or somehow register them
for testing. As soon as a test task is added to a script, it gets invoked when
a script is invoked with `*`. Note that dependencies are taken into account,
`*` invokes task trees starting from roots. As a result, explicitly defined
test order is preserved. Without dependencies tasks are invoked in their
natural order in scripts.
