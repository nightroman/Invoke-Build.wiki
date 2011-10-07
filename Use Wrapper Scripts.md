
The script *Invoke-Build.ps1* is designed for build *automation* in the first
place and provides only very basic features needed on interactive calls from
the command prompt:

    # Shows version and help summary:
    . Invoke-Build

    # Shows available task information:
    Invoke-Build ? ...

    # Shows what is going to be invoked:
    Invoke-Build ... -WhatIf

More features can be added to wrapper scripts specifically designed for
interactive calls, build issues analysis, performance analysis, and etc.

## *Build.ps1*

This script is one of such wrappers. It is included into the package only as an
example, something mostly for personal use. But it is fully functional. Drop it
to the path, rename it (one calls it *x.ps1*), clone and modify it, ...

The script adds these features:

* The switch parameter `Summary` tells to show task summary after the build.
* If the parameter `File` is not specified and there is no _*.build.ps1_ files found then
    * If the script `$env:InvokeBuildGetFile` exists then it is called in order to *suggest* a file.
    * If `File` is still not defined the script searches for _*.build.ps1_ candidates in the parent tree.
