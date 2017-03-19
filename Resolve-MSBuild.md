
[Resolve-MSBuild.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/Resolve-MSBuild.ps1
[VSSetup]: https://github.com/Microsoft/vssetup.powershell
[#47]: https://github.com/Microsoft/vswhere/issues/47
[Resolve-MSBuild]: https://www.powershellgallery.com/packages/Resolve-MSBuild

For many years MSBuild could be discovered using registry keys, namely, for
versions 2.0 - 14.0. Starting from 15.0 this is not the case. Build script
commands like `use 15.0 MSBuild` or `use * MSBuild` are not going to work.
The first will fail and the second will not find 15.0+.

For PowerShell scripts Microsoft recommends the module [VSSetup]. It is handy
but it does not give the MSBuild path directly. And the proper code for this
is not obvious. Also, this code may not work with future versions, see [#47].

The script *[Resolve-MSBuild.ps1]* is designed to find the specified or latest
version of MSBuild. All known MSBuild versions are covered and the script is
supposed to evolve and work with future versions, too. It is recommended for
use in *Invoke-Build* scripts. And it may be used in other scripts.

For the moment it is distributed as a separate PSGallery script [Resolve-MSBuild].
More likely, it will be packaged with *Invoke-Build* and connected via an alias.

**Examples**

Get various MSBuild paths:

````powershell
    # get the latest installed MSBuild, one of 4.0 - 15.0+
    Resolve-MSBuild *

    # get MSBuild with the specified version
    Resolve-MSBuild 15.0
    Resolve-MSBuild 4.0
````

In build scripts, consider to use `Resolve-MSBuild` in the beginning and set an
alias available for all tasks. For example:

````powershell
    Set-Alias MSBuild (Resolve-MSBuild)

    task Build {
        exec { MSBuild MyProject.csproj /t:Build }
    }

    task Clean {
        exec { MSBuild MyProject.csproj /t:Clean }
    }
````

Alternatively, use a variable with the resolved path and invoke it using `&`:

````powershell
    $MSBuild = Resolve-MSBuild

    task Build {
        exec { & $MSBuild MyProject.csproj /t:Build }
    }

    task Clean {
        exec { & $MSBuild MyProject.csproj /t:Clean }
    }
````
