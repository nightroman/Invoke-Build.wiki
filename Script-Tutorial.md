
## *Hello World* Script

The *Hello World* script would be:

    task Hello {
        'Hello World'
    }

Assuming that the script is called *.build.ps1* and its directory is the
current PowerShell location, it is invoked simply as

    Invoke-Build

By the convention, if there is no task specified then the `.` task is invoked
if it is defined, otherwise the first added task, `Hello` in this script.

Build output looks like

    Build  .../.build.ps1
    Hello (1/1):
    Hello World
    Done Hello, 00:00:00
    Build succeeded. 1 tasks, 0 errors, 0 warnings, 00:00:00.0468006

## More Real Script

This script defines three tasks: `Build` builds a C# project, `Clean`
removes temporary data, and the task `.` invokes `Build` and then `Clean`:

    use Framework\v4.0.30319 MSBuild

    task Build {
        exec { MSBuild Project.csproj /t:Build /p:Configuration=Release }
    }

    task Clean {
        Remove-Item bin, obj -Recurse -Force -ErrorAction 0
    }

    task . Build, Clean

Now the command `Invoke-Build` without parameters invokes the default task `.`
because it is defined. It builds the project and cleans after that.

Points of interest:

* `use` is the alias of `Use-BuildAlias` which is used in order to simplify calls to external tools like MSBuild;
* `exec` is the alias of `Invoke-BuildExec` which is used to call an executable and check for valid exit codes;
* Tasks `Build` and `Clean` consist of one script job and do not reference other tasks;
* The task `.` consists of two task jobs and does not have its own script jobs.
* The task `.` is invoked by default.

Any combination of defined tasks can be invoked. For example, there is no such
a task as *RebuildAll* in the script. But the equivalent action can be invoked:

    Invoke-Build Clean, Build

## Jobs Are References and Script Blocks

Task jobs are specified by the parameter `Jobs`. Its name can be omitted if it
is used as positional. This list combines references to other tasks and own
script blocks in required order. For instance, the task `.` in the previous
example may have its own scripts in addition to tasks:

    task . {
        # do some job before the Build
    },
    Build, {
        # do some job after the Build
    },
    Clean, {
        # do something after all
    }

## Script Parameters

Build script parameters are standard PowerShell script parameters. Invoke-Build
does not require anything special. Parameters are available for the script code
for reading and writing as `$var` and for all tasks for reading as `$var` and
for writing as `$script:var`.

Note: script parameters are just script variables (see later). The only
difference is that their values can be assigned via the Invoke-Build's
parameter `Parameters` on script invocation.

In the previous example the task `Build` builds the *Release* configuration
only. This slightly modified script makes this configurable:

    param
    (
        $Configuration = 'Release'
    )

    use Framework\v4.0.30319 MSBuild

    task Build {
        exec { MSBuild Project.csproj /t:Build /p:Configuration=$Configuration }
    }

The command `Invoke-Build Build` still builds the *Release* configuration due
to the default script parameter value. But it is now possible to specify and
build the *Debug* configuration as well:

    Invoke-Build Build -Parameters @{ Configuration = 'Debug' }

## Script Variables

Build script variables are standard PowerShell variables in the script scope.
Invoke-Build does not require anything special. Variables are available for the
script code for reading and writing as `$var` and for all tasks for reading as
`$var` and for writing as `$script:var`.

**Example:** The variable `$Tests` is defined in the script scope. It is
available for all tasks.

    $Tests = 'SmokeTests.build.ps1', 'MoreTests.build.ps1'

    task Test {
        foreach($_ in $Tests) {
            Invoke-Build * $_
        }
    }

**Note:** The special task `*` invokes all tasks starting from roots. It is
normally used for testing with tests defined as build tasks.

Nested scripts invoked by Invoke-Build have their own script scopes with their
own parameters and variables. Parent variables can be accessed, normally for
reading. For example, the variable `$Tests` is available in the parent scope
for the nested scripts *SmokeTests.build.ps1* and *MoreTests.build.ps1*.

Tasks may use existing script variables or create new. New script variables are
normally created for use in other tasks.

**Example:** The task `Version` gets the file version and stores it in the
script variable as `$script:Version = ...`. Others tasks `Zip` and `NuGet` has
this task included into their jobs before their own scripts. Thus, these
scripts can count on existence of the script variable `$Version` and use it for
package names:

    task Version {
        $script:Version = (Get-Item Project.dll).VersionInfo.FileVersion
    }

    task Zip Version, {
        exec { & 7z a Project.$Version.zip Project.dll }
    }

    task NuGet Version, {
        exec { NuGet pack Project.nuspec -Version $Version }
    }

    task PackAll Zip, NuGet

## Tasks Are Invoked Once

This is the main principle of build flows. A task can be referenced by other
tasks many times. But as soon as it is invoked once, its contribution to the
build is over.

When the task `PackAll` is invoked in the previous example then `Version` is
referenced twice by the tasks scheduled for the build: at first by `Zip` and
then by `NuGet`. But in fact it is invoked only when `Zip` calls it.

Imagine, instead of the above *build script* the classic *function library
script* is used:

    function Get-Version {
        (Get-Item Project.dll).VersionInfo.FileVersion
    }

    function New-Zip {
        & 7z a Project.$(Get-Version).zip Project.dll
    }

    function New-NuGet {
        NuGet pack Project.nuspec -Version $(Get-Version)
    }

    function PackAll {
        Zip; NuGet
    }

The function `PackAll` calls the functions `New-Zip` and `New-NuGet`, each of
them calls `Get-Version`. The script scenario is similar to the build example.
But `Get-Version` is invoked twice doing the same job. This double job can be
avoided but the script needs some work. With tasks in build scripts this work
is done by the engine.

## Build "Properties"

Although the helper `property` (alias of `Get-BuildProperty`) is inspired by
MSBuild, Invoke-Build's concept of build properties is different (this is one
of just a couple of conceptual differences).

Invoke-Build properties are usual PowerShell script variables and parameters,
just like MSBuild properties defined in XML scripts (variables) and properties
that come from command lines (parameters).

But MSBuild also deals with environment variables using the same syntax. In
contrast, Invoke-Build scripts do not use environment variables in the same
way. These variables should be either referenced explicitly as `$env:var` or
obtained by the helper `property`. It gets a value of session or environment
variable or a default value. Note: nulls are treated as not defined, so that
`property` never gets nulls, it fails if nothing is defined.

**Example:** `$DevModuleDir` or `$Configuration` may come to the script below
in these three ways: as script parameters, as variables defined in a parent
scope, and as existing environment variables. Note: if nothing of that is the
case then `(property DevModuleDir)` throws an exception because there is no
default value specified. But `(property Configuration Release)` does not fail,
it uses the default value `Release`.

    param
    (
        $DevModuleDir = (property DevModuleDir),
        $Configuration = (property Configuration Release)
    )

    task Install {
        Copy-Item Bin/$Configuration/MyModule.dll $DevModuleDir/MyModule
    }

**Caution:** Such build "properties" should be used sparingly with carefully
chosen names that unlikely can already exist and be not related to the build.

## Conditional Tasks

The task parameter `If` specifies a condition, either a value evaluated on
creation or a script block evaluated on invocation. If it is present and
evaluated to false then the task jobs are not invoked.

In the following example the task `MakeHelp` is invoked only if the current
configuration is *Release*:

    param
    (
        $Configuration = 'Release'
    )

    task MakeHelp -If ($Configuration -eq 'Release') {
        ...
    }

    task Build {
        ...
    },
    MakeHelp

Note that the task `MakeHelp` is still defined even if its condition is not
true. Thus, other tasks may refer to it, like the task `Build` does.

If a condition is a script block and a task is called more than once then it is
possible that it is skipped at first due to its condition evaluated to false
but still invoked later when its condition gets true.

## Protected Tasks and Error Analysis

If a task throws an exception or writes a terminating error then the whole
build fails unless the task is referenced as protected (`@{Task = 1}`) by the
calling task and all other tasks having a chance to be invoked in this build.

The `error` (alias of `Get-BuildError`) is used in order to analyse errors of
protected task calls. Note: `error` is useless after not protected task calls,
it is not invoked if a failure happens there because the build is stopped.

In this example `Task2` calls `Task1` as protected and then analyses its error:

    task Task1 {
        # code with potential failures
        ...
    }

    task Task2 @{Task1 = 1}, {
        if (error Task1) {
            # Task1 failed
            ...
        }
        else {
            # Task1 succeeded
            ...
        }
    }

## Tasks Jobs Altered by Other Tasks

The task parameters `After` and `Before` are used in order to alter build task
jobs in special cases, normally when direct changes of task job sequences are
not suitable.

    task Build {
        # original Build code
    }

    task BeforeBuild -Before Build {
        # when Build is called this code is invoked before it
    }

    task AfterBuild -After Build {
        # when Build is called this code is invoked after it
    }

When the build engine preprocesses tasks the task `Build` is actually
transformed into a task like this:

    task Build {
        # when Build is called this code is invoked before it
    }, {
        # original Build code
    }, {
        # when Build is called this code is invoked after it
    }

## Advanced Incremental Tasks

Not yet mentioned task parameters `Inputs`, `Outputs`, and the switch `Partial`
are used in order to define incremental and partial incremental tasks. These
advanced techniques are described in here:

* [Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Incremental-Tasks)
* [Partial Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks)
