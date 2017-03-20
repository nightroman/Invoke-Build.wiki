
[Resolve-MSBuild.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/Resolve-MSBuild.ps1
[VSSetup]: https://github.com/Microsoft/vssetup.powershell
[#47]: https://github.com/Microsoft/vswhere/issues/47
[Resolve-MSBuild]: https://www.powershellgallery.com/packages/Resolve-MSBuild

For many years MSBuild could be discovered using the registry, namely, for
versions 2.0 - 14.0. With MSBuild 15.0 which comes with Visual Studio 2017
this is not the case.

For PowerShell scripts Microsoft recommends the module [VSSetup]. It is handy
but it does not give the MSBuild path directly. And the proper code for this
is not obvious. Also, this code may not work with future versions, see [#47].

The script *[Resolve-MSBuild.ps1]* is designed to find the specified or latest
version of MSBuild. All known MSBuild versions are covered and the script is
supposed to evolve and work with future versions, too.

Build scripts may use *Resolve-MSBuild.ps1* either directly by the provided
alias `Resolve-MSBuild` or by the older command `use <version> MSBuild`.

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
