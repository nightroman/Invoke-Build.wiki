
Scripts Invoke-Build.ps1 (engine) and Invoke-Builds.ps1 (parallel engine) are
designed to call each other directly or indirectly via build scripts. Such
typical scenarios do not have any issues if both scripts are in the path.

But if this pair of scripts is not in the path then there are some challenges:

* How to invoke *Invoke-Build.ps1* from tasks, that is, call it nested?
* How to invoke parallel builds by *Invoke-Builds.ps1* from tasks?
* How to avoid calls to other versions in the path (if any)?

All these challenges are resolved with the aliases defined by the engine:

* `Invoke-Build` is a self-alias of the currently called script *Invoke-Build.ps1*
* `Invoke-Builds` is an alias of the script *Invoke-Builds.ps1* in the same directory.

Build scripts and tasks should follow the simple rule. They should use aliases
instead of script names, that is `Invoke-Build` (not `Invoke-Build.ps1`) and
`Invoke-Builds` (not `Invoke-Builds.ps1`). In other words, tasks should call
these scripts **just by names without file extensions**.

As for the script *Invoke-Builds.ps1* (parallel engine), it simply expects the
build engine script *Invoke-Build.ps1* to be in the same directory. Another
version in the path, if any, is not invoked.

**Example**

Given the build script *.build.ps1*. The task *Test* simply dispatches the job
to other scripts:

    $TestScripts = ('SmokeTest.build.ps1', 'MoreTests.build.ps1', ...)

    task Test {
        foreach($_ in $TestScripts) {
            Invoke-Build Test $_
        }
    }

Suppose *Invoke-Build.ps1* is not in the path, so that it is called using its
full path:

    C:/Scripts/ToolsNotInThePath/Invoke-Build.ps1 Test .build.ps1

As far as the example build script uses the alias `Invoke-Build` then nested
calls work fine even though the build engine is not in the path.

Even if there is yet another copy of *Invoke-Build.ps1* in the path, say, a
newer version then this copy in the path it is not called. But it would be
called if the above script uses `Invoke-Build.ps1` for nested calls.
