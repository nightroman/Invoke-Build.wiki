
The Invoke-Build parameter `Result` is used to tell where to store build
results like invoked task objects, error and warning messages, error and
warning counts, and an error that stops a build.

For example, if a build script have tasks which are called protected (notation
`@{Task=1}`), then the build may succeed, that is complete without terminating
errors, but it still may have some tasks failed. A caller may want to get this
information and perform some actions on errors:

    # Build
    Invoke-Build Test Tests.build.ps1 -Result Result

    # Analyse the ErrorCount
    if ($Result.ErrorCount) {
        Write-Warning "Some tests failed."
        ...
    }
    else {
        Write-Host "All tests succeeded."
        ...
    }

In addition to the main script data `Tasks`, `Messages`, `ErrorCount`, and
`WarningCount` the result contains aggregate data of all invoked build scripts
including the main and all nested. Such result properties are `AllTasks`,
`AllMessages`, `AllErrorCount`, `AllWarningCount`. If in the above example
*Tests.build.ps1* tasks call Invoke-Build with other test scripts then a caller
may want to check for `$Result.AllErrorCount` in order to be sure that nothing
has failed, even in nested builds.

## Example: Show All Tasks Summary

This code snippet shows all tasks summary after the build (even failed).

    try {
        # Invoke the build and keep results in the variable Result
        Invoke-Build -Result Result
    }
    finally {
        # Show task summary information after the build
        $Result.AllTasks |
        Format-Table Elapsed, Name, Error -AutoSize |
        Out-String
    }

## Example: Show Task Durations and Script Names

This code snippet shows all tasks ordered by the `Elapsed` times and adds task
`ScriptName`s to task names (this is useful if different scripts have same task
names, e.g. typical: `Build`, `Clean`, `Test`, ...).

    # Invoke the build and keep results in the variable Result
    Invoke-Build -Result Result

    # Show invoked tasks ordered by Elapsed with ScriptName included
    $Result.AllTasks |
    Sort-Object Elapsed |
    Format-Table -AutoSize Elapsed, @{
        Name = 'Task'
        Expression = {$_.Name + ' @ ' + $_.InvocationInfo.ScriptName}
    } |
    Out-String

## See Also

The included into the package script
[Build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/Build.ps1)
also uses the parameter `Result` in order to show task summary information if
the switch `Summary` is present.

----
