
Invoke-Build happens to be useful for test automation, especially in PowerShell
oriented projects. If one already uses Invoke-Build for build automation then
the test automation tool is also at hands.

It is easy and natural to organize PowerShell tests as tasks in build scripts.
The following supportive features are offered by the engine right away:

* Test start/end/output logging;
* Test duration time measurement;
* `assert` is a little but handy feature;
* With `*` or `**` all tests are invoked easily;
* Tests may have dependencies and hierarchical structure;
* Tests are invoked individually or in batches (scripts or trees);
* Tests have easy access to input files using relative file paths;
* Tests are invoked once even if referenced by multiple parents.

At the same time Invoke-Build is not specifically designed to be a test system.
That is why there are some shortcomings:

* Log is just bulk of text and this is not quite configurable;
* Analysis of test results is possible but not right out-of-the-box;
* There is no timeout, tests running too long are not interrupted[1];
* A failed test stops testing unless it is called safe by other tests [1].

[1] These issues can be partially bypassed by using several test scripts and
invoking them as parallel builds by *Invoke-Builds.ps1*.

---
### The batch tasks * and **

The special tasks `*` and `**` are used in order to make invocation of tests
easier. The following command invokes all tasks (tests) defined in the script:

    Invoke-Build * InvalidTasks.test.ps1

The task `**` invokes `*` for all files `*.test.ps1` found in the directory
*Tests* and its subdirectories:

    Invoke-Build ** Tests

With `*` and `**` there is no need to call tests individually or register them
for testing. As soon as a test task is added to a script, it gets invoked when
a script is invoked with `*`. Note that dependencies are taken into account,
`*` invokes task trees starting from roots. As a result, explicitly defined
test order is preserved. Without dependencies tasks are invoked in their
natural order in scripts.

---
### Invoke-Build is tested by itself

The Invoke-Build package includes a number of build scripts in *Demo*. They
represent the hierarchy of tests testing the build engine. The root script
*.build.ps1* with its default task "." triggers all the tests. Tests are
grouped by categories in scripts. Some test sets are ordered using task
dependencies.

---
