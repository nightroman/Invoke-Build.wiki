
Invoke-Build happens to be useful for test automation, especially in PowerShell
oriented projects. It is easy and natural to organize PowerShell tests as tasks
in build scripts. The following supportive features are offered right away:

* Built-in `assert` is a must have feature.
* Tests start, end, output, and duration logging.
* Tests are invoked individually or by sets (`*, **`).
* Tests may have dependencies and hierarchical structure.
* Tests have easy access to input files using relative file paths.
* Tests are invoked once even if referenced by multiple parents.

At the same time Invoke-Build is not specifically designed to be a test system.
Nevertheless, for small projects like itself it does the job very well. Small
or not, there are more than 200 test tasks and their maintenance is easy.

---
### The batch tasks * and **

The special tasks `*` and `**` are used in order to make invocation of tests
easy. The following command invokes all tasks (tests) defined in the script:

    Invoke-Build * Smoke.test.ps1

The task `**` invokes `*` for all files `*.test.ps1` found in the directory
*Tests* and its subdirectories:

    Invoke-Build ** Tests

With `*` and `**` there is no need to call tests individually or register them
for testing. As soon as a test task is added to a script, it gets invoked when
a script is invoked with `*`. Note that dependencies are taken into account,
`*` invokes task trees starting from roots. As a result, explicitly defined
test order is preserved. Without dependencies tasks are invoked in their
natural order in scripts.

Unlike `**`, the batch task `*` is found useful not just for tests. Some
scripts may be designed so that their tasks should be invoked together
(persistent step sequences, check-lists, schedules, etc.).

---
### Invoke-Build is tested by tasks

The build scripts in the project directory *Tests* represent the hierarchy of
tasks testing the build engine. The root script *.build.ps1* with its default
task "." triggers all the tests. Tests are grouped by categories in scripts.
Some test sets are ordered using task dependencies.

---
