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

This build outputs look like

    Build  @ .../.build.ps1
    Hello (1/1):
    Hello World
    Hello is done, 00:00:00.
    Build succeeded. 1 tasks, 0 errors, 0 warnings, 00:00:00.0468009.

## More Realistic Script

This script defines three tasks: the `Build` builds the C# project, `Clean`
removes temporary directories, and the task `.` does nothing itself but it
invokes the `Build` and then `Clean`:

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

## Script Parameters

In the previous example the task `Build` builds the *Release* configuration
which is hardcoded. This version makes it configurable:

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
build the *Debug* configuration as well (both commands are the same in for this
example):

    Invoke-Build Build { . ./.build.ps1 Debug }
    Invoke-Build Build { . ./.build.ps1 -Configuration Debug }

The construct `{ . <script> ... }` is used in order to specify a script and its
parameters. This script block is invoked internally by the build engine. Note:
the engine requires this block to start with `. <script>`, i.e. the operator
`.` and the script name, a literal string or a variable.
