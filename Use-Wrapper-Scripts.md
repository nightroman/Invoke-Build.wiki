
The script *Invoke-Build.ps1* is designed for build *automation* in the first
place and provides only very basic features needed on interactive calls from
the command prompt:

    # Shows version and help summary:
    . Invoke-Build

    # Shows available task information:
    Invoke-Build ? ...

    # Shows what is going to be invoked:
    Invoke-Build ... -WhatIf

More features can be added to wrapper scripts designed for interactive calls,
task analysis, build issues or performance analysis, and etc. For example, a
wrapper may use the `Result` parameter.

In order to get all tasks for analysis without invoking anything:

    Invoke-Build ? -Result Result

In order to invoke build as usual and get the results:

    Invoke-Build Task ... -Result Result

## *Build.ps1*

This script is such a wrapper. It is included into the package as an example,
something mostly for personal use. But it is fully functional. Drop it to the
path, rename it (one calls it *x.ps1*), clone and modify it, ...

The script adds these features:

* If the parameter `File` is not specified and there is no _*.build.ps1_ files found then
    * If the script `$env:InvokeBuildGetFile` exists then it is called in order to *suggest* a file.
    * If `File` is still not defined the script searches for _*.build.ps1_ candidates in the parent tree.
* The switch parameter `Summary` tells to show task summary after the build.
* The switch `Tree` tells to show task tree for the specified or all tasks.

----
**Example:**

    Build Pack -Tree

shows the task tree for the task `Pack`

    Pack
        Zip (Pack)
            Package (NuGet, Zip)
                ConvertMarkdown (Package)
                    {..}
                Help (., Package)
                    {..}
                UpdateScript (Package, Test)
                    {..}
                GitStatus (Package)
                    {..}
                {..}
            {..}
        NuGet (Pack)
            Package (NuGet, Zip)
                ConvertMarkdown (Package)
                    {..}
                Help (., Package)
                    {..}
                UpdateScript (Package, Test)
                    {..}
                GitStatus (Package)
                    {..}
                {..}
            {..}

----
**Example:**

    Build Pack -Summary

invokes the task `Pack` and shows summary information:

    ...
    Pack/NuGet (2/2) is done.
    Pack/NuGet is done, 00:00:00.6708012
    Pack is done, 00:00:02.2620039
    WARNING: Git status: MM Build.ps1, M  Demo/.build.ps1, M  Invoke-Build.ps1, ...
    Build succeeded with warnings. 8 tasks, 0 errors, 1 warnings, 00:00:02.4024042
    00:00:00.2184003 ConvertMarkdown c:/rom/aps/Markdown.tasks.ps1:15
    00:00:00.7800014 Help C:/PS/Invoke-Build/.build.ps1:60
    00:00:00.1248003 UpdateScript C:/PS/Invoke-Build/.build.ps1:47
    00:00:00.1560002 GitStatus C:/PS/Invoke-Build/.build.ps1:38
    00:00:01.4352025 Package C:/PS/Invoke-Build/.build.ps1:68
    00:00:01.5756027 Zip C:/PS/Invoke-Build/.build.ps1:90
    00:00:00.6708012 NuGet C:/PS/Invoke-Build/.build.ps1:99
    00:00:02.2620039 Pack C:/PS/Invoke-Build/.build.ps1:96

----
