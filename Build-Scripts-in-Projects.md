
## Invoke-Build (this project, PowerShell)

[.build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/.build.ps1)

The script automates project tasks like:

* Clean the project directory
* Run tests and compare results with expected
* Build the help file (PowerShell MAML format)
* Convert markdown files to HTML for packages
* Create packages
    * zip for the project downloads
    * NuGet for the NuGet Gallery

## Mdbc (C#, PowerShell binary module)

[.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

This script is an example of mixed build tools: Invoke-Build and MSBuild work
together and call each other. See how the configuration parameter is passed in
both directions.

The task *Build* calls MSBuild in order to build the C# project:

    exec { MSBuild Src\Mdbc.csproj /t:Build /p:Configuration=$Configuration }

The task *PostBuild* is called by MSBuild as the post-build event, it copies
the just built module and its satellite files to one of the PowerShell module
directories, so that it is ready to use/debug after the build. The post-build
command line is:

    PowerShell.exe -NoProfile "Invoke-Build PostBuild $(ProjectDir)..\.build.ps1 @{Configuration='$(ConfigurationName)'}"

Other tasks are typical: clean, test, build help, create zip packages.

## Helps (PowerShell)

[.build.ps1](https://github.com/nightroman/Helps/blob/master/.build.ps1)

The script automates project tasks like:

* Clean the project directory
* Run tests
* Build help files (PowerShell MAML format)
* Convert markdown files to HTML for packages
* Create packages
    * zip for the project downloads
    * NuGet for the NuGet Gallery

## FarNet (C++, C#, PowerShell)

This is really a build system where Invoke-Build and MSBuild work together in
the hierarchy of projects with Invoke-Build scripts, MSBuild scripts (C++ and
C# projects), and Visual Studio solutions.

Parent project scripts dispatch common tasks like *Build*, *Install*, *Clean*
to child scripts, some of them dispatch these tasks further to their children.

One of the scripts in this hierarchy is a build task library which is imported
by 9 other build scripts. Another point of interest is use of the `property` in
many scripts; it allows to inherit some parent values in child scripts and not
to specify them explicitly in parent scripts on task dispatching.

* [.build.ps1 - root build script dispatches tasks to 2 child projects](http://code.google.com/p/farnet/source/browse/trunk/.build.ps1)
    * [PowerShellFar.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/PowerShellFar.build.ps1)
    * [FarNet.build.ps1 - dispatches tasks to 11 child projects](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.build.ps1)
        * [FarNet/.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet/.build.ps1)
        * [FarNetMan/.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNetMan/.build.ps1)
        * [FarNet.tasks.ps1 - task library imported by 9 build scripts](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.tasks.ps1)
            * [FarNet.Settings/.build.ps1 - trivial script, all tasks are imported](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.Settings/.build.ps1)
            * Another 8 simple projects with trivial scripts ...
