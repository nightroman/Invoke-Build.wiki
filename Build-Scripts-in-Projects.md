
---
### Invoke-Build, Helps (PowerShell scripts)

* [Invoke-Build/.build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/.build.ps1)
* [Helps/.build.ps1](https://github.com/nightroman/Helps/blob/master/.build.ps1)

These scripts are for pure PowerShell script projects.
The following tasks are automated:

* Clean the project directory
* Run tests and compare results with expected
* Build the help file (PowerShell MAML format)
* Convert markdown files to HTML for packages
* Create NuGet/zip packages

---
### SplitPipeline, Mdbc (C#, PowerShell modules)

* [SplitPipeline/.build.ps1](https://github.com/nightroman/SplitPipeline/blob/master/.build.ps1)
* [Mdbc/.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

These scripts are examples of mixed build tools: Invoke-Build and MSBuild work
together and call each other. See how the configuration parameter is passed in
both directions.

The task *Build* calls MSBuild in order to build the C# project:

    exec { MSBuild Src\Mdbc.csproj /t:Build /p:Configuration=$Configuration }

The task *PostBuild* is called by MSBuild as the post-build event, it copies
the just built module and its satellite files to one of the PowerShell module
directories, so that it is ready to use/debug after the build. The post-build
command line is:

    PowerShell.exe -NoProfile Invoke-Build PostBuild $(ProjectDir)\..\.build.ps1 -Configuration $(ConfigurationName)

Other tasks are typical: clean, test, build and test help, create Zip and NuGet
packages. Both projects use Invoke-Build for testing, each test is represented
by a task in a test build script.

---
### OneBuild uses Invoke-Build

* [OneBuild.build.ps1](https://github.com/lholman/OneBuild/blob/master/OneBuild.build.ps1)

*OneBuild* is a modular set of convention based .NET solution build scripts
written in PowerShell, relying on *Invoke-Build* for task automation. See
[OneBuild](https://github.com/lholman/OneBuild) for more details.

---
### FarNet (C++, C#, PowerShell)

This is really a build system where Invoke-Build and MSBuild work together in
the hierarchy of projects with Invoke-Build scripts, MSBuild scripts (C++ and
C# projects), and Visual Studio solutions.

Parent project scripts dispatch common tasks like *Build*, *Install*, *Clean*
to child scripts, some of them dispatch these tasks further to their children.

One of the scripts in this hierarchy is a build task library which is imported
by 9 other build scripts. Another point of interest is use of `property`. It
gets parent script values in child scripts, parents do not have to to specify
them explicitly on task dispatching.

* [.build.ps1 - root build script dispatches tasks to 2 child projects](http://code.google.com/p/farnet/source/browse/trunk/.build.ps1)
    * [PowerShellFar.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/PowerShellFar.build.ps1)
    * [FarNet.build.ps1 - dispatches tasks to 11 child projects](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.build.ps1)
        * [FarNet/.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet/.build.ps1)
        * [FarNetMan/.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNetMan/.build.ps1)
        * [FarNet.tasks.ps1 - task library imported by 9 build scripts](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.tasks.ps1)
            * [FarNet.Settings/.build.ps1 - trivial script, all tasks are imported](http://code.google.com/p/farnet/source/browse/trunk/FarNet/FarNet.Settings/.build.ps1)
            * Another 8 simple projects with trivial scripts ...

---
