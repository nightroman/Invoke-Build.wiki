
***
### `Resolve-MSBuild` (*Resolve-MSBuild.ps1*)

- [#55 Cannot resolve '15.0' with MSBuild version 15](https://github.com/nightroman/Invoke-Build/issues/55)
- [#57 Added ability to resolve path to Build Tools installed in non-standard directory](https://github.com/nightroman/Invoke-Build/pull/57)

Functions are used for mocks on testing.

**Get-MSBuild15VSSetup**

We get `[0]` index because VSSetup seems to get in this order:
*Enterprise*, *Professional*, *Community*.

**Get-MSBuild15Guess**

Why we get `[-1]` index.
The expected order is:

- *BuildTools*
- *Community*
- *Enterprise*
- *Professional*

We are more likely correct giving *BuildTools* and *Community* less precedence.

If *Enterprise* and *Professional* both exist we chose the less suitable, perhaps.
But this is unlikely an issue. Besides this case is probably rare.

***
### `Write-Warning` wraps and extends warnings

    function Write-Warning([Parameter()]$Message)

It replaces the native cmdlet and provides the same parameters as the main
native parameters. Common native parameters are ignored.

This function extends warning information and makes build analysis easier,
either with the build result object or just with the log. When the build is
over, collected warnings are printed together with task names and script paths.

When `Write-Warning` is called the native warning is still written as

    $PSCmdlet.WriteWarning($Message)

In addition to this, we collect warning information in the result list.
The stored warning object properties

    Message = $Message # warning message
    File = $BuildFile  # current build file
    Task = ${*}.Task   # current build task or null

***
