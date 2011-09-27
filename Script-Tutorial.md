## *Hello World* Script

The *Hello World* example script would be:

    task Hello {
        'Hello World'
    }

Assuming that the script is called *.build.ps1* and its directory is the
current PowerShell location, it is invoked simply as

    Invoke-Build

If no task is specified then the . task is invoked if it is defined, otherwise
the first task is invoked, that is the task *Hello* in this example.

This build output looks like

    Build  @ .../.build.ps1
    Hello (1/1):
    Hello World
    Hello is done, 00:00:00.
    Build succeeded. 1 tasks, 0 errors, 0 warnings, 00:00:00.0468009.

## More Realistic Script

This script defines three tasks: the `Build` builds the C# project, `Clean`
removes temporary directories, and the task `.` invokes `Build` and then
`Clean`:

    use $null MSBuild

    task Build {
        exec { MSBuild Project.csproj /t:Build /p:Configuration=Release }
    }

    task Clean {
        Remove-Item bin, obj -Recurse -Force -ErrorAction 0
    }

    task . Build, Clean

Now the command `Invoke-Build` without parameters by the convention invokes the
default task `.`, that is, it builds the project and cleans after that.

Points of interest:

* `use` is the alias of `Use-BuildAlias` which is used in order to simplify calls to external tools like MSBuild;
* `exec` is the alias of `Invoke-BuildExec` which invokes an executable and checks for valid exit codes;
* `Build` and `Clean` are trivial tasks which consist of single script jobs;
* The task `.` consists of two jobs defined as references to existing tasks.
* The task `.` is invoked by default.

Any combination of defined tasks can be invoked. For example, there is no
*Rebuild All* task in the script (yet). But the equivalent action can be
already invoked:

    Invoke-Build Clean, Build

## Jobs are Tasks and Scripts

Invoke-Build task job lists combine dependent task references and own scripts
in any required order. For example, the `.` task from the previous example can
be extended with own scripts in this way:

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
which is hardcoded. The modified script makes this configurable:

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

    Invoke-Build Build { . ./.build.ps1 -Configuration Debug }

The construct `{ . <script> ... }` is used in order to specify a script and its
parameters. This script block is invoked internally by the build engine. Note:
the engine requires this block to start with `. <script>`, i.e. the operator
`.` and the script name, a literal string or a variable.

## Conditional Tasks

The task parameter `If` allows to specify a task condition, either a value
evaluated on task creation or a script block evaluated on task invocation. If
it is present and evaluated to false then the task jobs are not invoked.

In this example `MakeHelp` is invoked only if the current configuration is
*Release*:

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
true. Thus, other tasks may refer to it, like the task `Build` above.

If a condition is a script block and a task is called more than once then it is
possible that it is skipped at first due to its condition evaluated to false
but still invoked later when its condition finally gets true.

## Protected Task References and Error Analysis

If a task throws an exception or writes a terminating error then the entire
build fails unless the task is referenced as protected (`@{Task = 1}`) by the
calling task and all other tasks having a chance to be invoked in this build.

The `error` (alias of `Get-BuildError`) is used in order to analyse errors of
protected task calls. Note: `error` is useless for regular task calls, it is
just not invoked if a failure happens there.

In this example `Task2` calls `Task1` as protected and then analyses its error:

    task Task1 {
        # potential failure to be analysed by Task2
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
jobs in special cases, normally when direct changes in task jobs are not
suitable or possible.

    task Build {
        # original Build code
    }

    task BeforeBuild -Before Build {
        # when Build is called this code is invoked before it
    }

    task AfterBuild -After Build {
        # when Build is called this code is invoked after it
    }

When the build engine preprocesses the tasks the task `Build` is actually
transformed into a task like this:

    task Build {
        # when Build is called this code is invoked before it
    }, {
        # original Build code
    }, {
        # when Build is called this code is invoked after it
    }

## Incremental Tasks

Not yet mentioned task parameters `Inputs` and `Outputs` are used in order to
define incremental tasks. They are discussed in here:

* [Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Incremental-Tasks)
* [Partial Incremental Tasks](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks)
