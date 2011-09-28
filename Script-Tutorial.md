
## *Hello World* Script

The *Hello World* example script would be:

    task Hello {
        'Hello World'
    }

Assuming that the script is called *.build.ps1* and its directory is the
current PowerShell location, it is invoked simply as

    Invoke-Build

If there is no task specified then the `.` task is invoked if it is defined,
otherwise the first added task is invoked, that is the task *Hello*.

This build output looks like

    Build  @ .../.build.ps1
    Hello (1/1):
    Hello World
    Hello is done, 00:00:00.
    Build succeeded. 1 tasks, 0 errors, 0 warnings, 00:00:00.0468009.

## More Realistic Script

This script defines three tasks: the `Build` builds a C# project, `Clean`
removes temporary data, and the task `.` invokes `Build` and then `Clean`:

    use $null MSBuild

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
* `exec` is the alias of `Invoke-BuildExec` which helps to call an executable and checks for valid exit codes;
* Tasks `Build` and `Clean` consist of one script job and do not reference other tasks;
* The task `.` consists of two task jobs and does not have its own script jobs.
* The task `.` is invoked by default.

Any combination of defined tasks can be invoked. For example, there is no such
a task as *RebuildAll* in the script. But the equivalent action can be invoked:

    Invoke-Build Clean, Build

## Task Jobs are Other Tasks and Own Scripts

Invoke-Build task job lists combine dependent task references and own scripts
in any required order. For example, the task `.` in the previous example can be
extended with own scripts in this way:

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

In the previous example the task `Build` builds the *Release* configuration
only. The following slightly modified script makes this configurable:

    param
    (
        $Configuration = 'Release'
    )

    use $null MSBuild

    task Build {
        exec { MSBuild Project.csproj /t:Build /p:Configuration=$Configuration }
    }

The command `Invoke-Build Build` still builds the *Release* configuration due
to the default script parameter value. But it is now possible to specify and
build the *Debug* configuration as well:

    Invoke-Build Build .build.ps1 @{ Configuration = 'Debug' }

## Conditional Tasks

The task parameter `If` allows to specify a condition, either a value evaluated
on creation or a script block evaluated on invocation. If it is present and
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

## Protected Task References and Error Analysis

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

Not yet mentioned task parameters `Incremental` and `Partial` are used in order
to define incremental and partial incremental tasks:

* [Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Incremental-Tasks)
* [Partial Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks)
