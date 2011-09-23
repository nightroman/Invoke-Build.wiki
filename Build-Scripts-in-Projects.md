## Invoke-Build (this project, PowerShell)

[.build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/.build.ps1)

There is nothing to compile in this project, the script automates project
related tasks like tests, making release packages, etc.

## Mdbc (C#, PowerShell)

[.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

This script is an example of mixed build tools: Invoke-Build and MSBuild work
together and call each other. Among other tasks this script builds the related
C# project and at the same time contains the task *PostBuild* which is called
by *MSBuild* as the post-build event of this project.

## Helps (PowerShell)

[.build.ps1](https://github.com/nightroman/Helps/blob/master/.build.ps1)

There is nothing to compile in this project, the script automates project
related tasks like building help, tests, making release packages, etc.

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
