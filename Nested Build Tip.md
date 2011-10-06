
Invoke-Build is designed for nested calls from build scripts and tasks. Calls
can be nested as deep as the PowerShell call stack allows. For example the
build script *Demo/.build.ps1* calls other build scripts, each of them contains
a group of test tasks. Another example is a hierarchy of projects where build
scripts of parent projects dispatch tasks to build scripts of child projects
(see FarNet scripts in
[Build Scripts in Projects](https://github.com/nightroman/Invoke-Build/wiki/Build-Scripts-in-Projects)).

**Tip:** Consider to invoke nested builds by the alias `Invoke-Build`
(pre-defined by the engine), not by the name `Invoke-Build.ps1`.

There are at least two reasons:

* Call by the alias `Invoke-Build` is faster than by the name `Invoke-Build.ps1`.
The alias is defined by the engine as the full script path, PowerShell does not
have to search for it. In contrast, the command `Invoke-Build.ps1` makes
PowerShell to search through files in the path, this takes time. Example:
*Demo/.build.ps1* takes 10% less time with this alias introduced.
* The script *Invoke-Build.ps1* does not have to be located in the path.
This also allows to archive or deploy build scripts with a copy of the script
*Invoke-Build.ps1* and then be able to invoke builds using that copy without
conflicts with, say, a newer version of *Invoke-Build.ps1* in the path.

**Example**

The task *Test* simply dispatches the job to other scripts:

    # .build.ps1

    $TestScripts = ('SmokeTest.build.ps1', 'MoreTests.build.ps1', ...)

    task Test {
        foreach($_ in $TestScripts) {
            Invoke-Build Test $_
        }
    }

As far as this script uses the alias `Invoke-Build` then it should work even if
*Invoke-Build.ps1* is not in the path:

    C:\Scripts\ToolsNotInThePath\Invoke-Build.ps1 Test .build.ps1

Even if there is a copy of *Invoke-Build.ps1* in the path it is not called. But
it would be called if the above script uses `Invoke-Build.ps1` for nested calls.
