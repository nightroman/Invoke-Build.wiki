
## *Hello World* Script

    task Hello {
        'Hello World'
    }

If the script directory is the current PowerShell location and the script is
called *.build.ps1* (or *\*.build.ps1* and it is the only like *\*.build.ps1*
in its directory) then it is the default script invoked as

    Invoke-Build

If there is no task specified then the default task is invoked which is the `.`
task if it is defined, otherwise the first added task, `Hello` in this script.

Build output looks like

    Build  ...\.build.ps1
    /Hello (1/1):
    Hello World
    Done /Hello 00:00:00.01
    Build succeeded. 1 tasks, 0 errors, 0 warnings 00:00:00.02

## More Real Script

This script defines three tasks: `Build` builds a C# project, `Clean` removes
temporary data, and the task `.` invokes `Build` and then `Clean`:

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
* The task `.` references two other tasks and does not have its own script jobs.
* The task `.` is invoked by default.

Any combination of defined tasks can be invoked. For example, there is no such
a task as *RebuildAll* in the script. But the equivalent action can be invoked:

    Invoke-Build Clean, Build

## Task Script Blocks and References

Task jobs are defined by the parameter `Jobs` with its name often omitted. Jobs
are script blocks and references to other tasks. For instance, the task `.` in
the previous example may have its own scripts in addition to task references:

    task . {
        # do some job before the Build
    },
    Build, {
        # do some job after the Build
    },
    Clean, {
        # do something after all
    }

## Script Parameters For Tasks

Build script parameters are standard PowerShell script parameters. They are
available for the script code for reading and writing as `$var` and for all
tasks for reading as `$var` and for writing as `$script:var`.

Note: script parameters are usual script variables (see later). The only
difference is that their values can be assigned via the Invoke-Build's
parameter `Parameters` on script invocation.

In the previous example the task `Build` builds the *Release* configuration
only. This slightly modified script makes this configurable:

    param (
        $Configuration = 'Release'
    )

    use Framework\v4.0.30319 MSBuild

    task Build {
        exec { MSBuild Project.csproj /t:Build /p:Configuration=$Configuration }
    }

The command `Invoke-Build Build` still builds the *Release* configuration due
to the default script parameter value. But it is now possible to specify and
build *Debug* as well:

    Invoke-Build Build -Parameters @{ Configuration = 'Debug' }

## Script Variables For Tasks

Build script variables are standard PowerShell variables in the script scope.
Variables are available for the script code for reading and writing as `$var`
and for all tasks for reading as `$var` and for writing as `$script:var`.

**Example:** The variable `$Tests` is defined in the script scope and available
for all tasks (even defined before because tasks are invoked after the script):

    $Tests = 'SmokeTests.build.ps1', 'MoreTests.build.ps1'

    task Test {
        foreach($_ in $Tests) {
            Invoke-Build * $_
        }
    }

**Note:** The special task `*` invokes all tasks starting from roots. It is
normally used on testing with tests defined as build tasks. Tests are often
invoked altogether.

Nested scripts invoked by Invoke-Build have their own script scopes with their
own parameters and variables. Parent variables can be accessed, normally for
reading. For example, the variable `$Tests` is available in the parent scope
for the nested scripts *SmokeTests.build.ps1* and *MoreTests.build.ps1*.

Tasks may use existing script variables or create new. New script variables are
normally created for use in other tasks.

**Example:** The task `Version` gets the file version and stores it in the
script variable as `$script:Version = ...`. Tasks `Zip` and `NuGet` reference
this task before their own scripts. Thus, the scripts assume existence of the
script variable `$Version` and use it for package names:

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

This is the main rule of build flows. A task can be referenced by other tasks
many times. But as soon as it is invoked, its contribution to a build is over.

When the task `PackAll` is invoked in the previous example then `Version` is
referenced twice by the tasks scheduled for the build: at first by `Zip` and
then by `NuGet`. But in fact it is invoked only when `Zip` calls it.

## Build "Properties"

The helper `property` (alias of `Get-BuildProperty`) is inspired by MSBuild.
But Invoke-Build's concept of properties is different. This is one of just a
few conceptual differences.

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
in three ways: as script parameters, as variables defined in a parent scope,
and as existing environment variables. Note: if nothing of that is the case
then `(property DevModuleDir)` throws an exception because there is no default
value specified. But `(property Configuration Release)` does not fail, it uses
the default value `Release`.

    param (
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
evaluated to false then the task is not invoked.

In the following example the task `MakeHelp` is invoked only if the current
configuration is *Release*:

    param (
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

## Protected Task References and Errors

If a task throws an exception or writes a terminating error then the whole
build fails unless the task is referenced as protected (`@{Task = 1}`) by the
calling task and all other tasks having a chance to be invoked in this build.

The helper `error` (alias of `Get-BuildError`) is used in order to get errors
of protected tasks. `error` is useless with not protected tasks, it is not
invoked because the whole build is stopped on failures.

In this example `Task2` calls `Task1` protected and then analyses its errors:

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

## Task Jobs Altered by Other Tasks

The task parameters `After` and `Before` are used in order to alter build task
jobs in special cases when direct changes of task jobs are not suitable.

    task Build {
        # original Build code
    }

    task BeforeBuild -Before Build {
        # when Build is called this code is invoked before it
    }

    task AfterBuild -After Build {
        # when Build is called this code is invoked after it
    }

When the build engine preprocesses tasks the task `Build` is transformed into a
task which is equivalent to this:

    task Build BeforeBuild, <original task jobs>, AfterBuild

## Incremental Tasks

Other task parameters `Inputs`, `Outputs`, and the switch `Partial` are used in
order to define incremental and partial incremental tasks. These techniques are
described in here:

* [Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Incremental-Tasks)
* [Partial Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks)
