
**NOTE** Consider naming build scripts like `ProjectName.build.ps1` instead of
`.build.ps1`. The latter was historically used in some projects and was fine
for Windows. PowerShell 6.0 is cross-platform and on `*nix` systems `.*` files
are hidden from `ls` by default.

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
* Create packages

---
### SplitPipeline, Mdbc (C#, PowerShell modules)

* [SplitPipeline/.build.ps1](https://github.com/nightroman/SplitPipeline/blob/master/.build.ps1)
* [Mdbc/.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

These scripts are examples of mixed build tools: Invoke-Build and MSBuild work
together and call each other. See how the configuration parameter is passed in
both directions.

The task *Build* calls MSBuild in order to build the C# project:

```powershell
exec { MSBuild Src\Mdbc.csproj /t:Build /p:Configuration=$Configuration }
```

The task *PostBuild* is called by MSBuild as the post-build event, it copies
the just built module and its satellite files to one of the PowerShell module
directories, so that it is ready to use/debug after the build. The post-build
command line is:

    PowerShell.exe -NoProfile Invoke-Build PostBuild $(ProjectDir)\..\.build.ps1 -Configuration $(ConfigurationName)

Or even simpler with *ib.cmd* which also bypasses execution policy restrictions:

    ib PostBuild $(ProjectDir)\..\.build.ps1 -Configuration $(ConfigurationName)

Other tasks are typical: clean, test, build and test help, create packages.
Both projects use Invoke-Build for testing, each test is represented by a task
in a test build script.

---
### Format PowerShell Code Module

[zloeber/FormatPowershellCode/.build.ps1](https://github.com/zloeber/FormatPowershellCode/blob/master/.build.ps1)

It is one of the most evolved Invoke-Build scripts.
It puts together a lot of typical project tasks with complex relations.
Here is its impressive [task graph](https://i1.wp.com/www.the-little-things.net/wp-content/uploads/2016/07/buildgraph.gif).

---
### lzybkr/PSReadLine

A bash inspired readline implementation for PowerShell.

[PSReadline.build.ps1](https://github.com/lzybkr/PSReadLine/blob/master/PSReadLine.build.ps1)

- The script uses incremental tasks to avoid unnecessary build steps.
- Splatting of `Inputs` and `Outputs` is used for better task readability.

---
### PowerShellTraps

[PowerShellTraps/.build.ps1](https://github.com/nightroman/PowerShellTraps/blob/master/.build.ps1)

This project is a collection of PowerShell issues described by markdown files,
demo scripts, and test scripts. There is nothing to "build" here. The build
script is for testing, generating the index, and other routine tasks.

---
### FarNet family (C++, C#, PowerShell)

This project maintains the complex build system where Invoke-Build and MSBuild
work together in the hierarchy of projects with Invoke-Build scripts, MSBuild
scripts (C++ and C# projects), and Visual Studio solutions.

Parent project scripts dispatch common tasks like *Build*, *Install*, *Clean*
to child scripts, some of them dispatch these tasks further to their children.

One of the scripts in this hierarchy is a build task library which is imported
by other build scripts. Another point of interest is use of `property`. It gets
parent script values in child scripts, parents do not have to specify them
explicitly on task dispatching.

* [.build.ps1 - root build script dispatches tasks to 2 child projects](https://github.com/nightroman/FarNet/blob/master/.build.ps1)
    * [PowerShellFar.build.ps1](https://github.com/nightroman/FarNet/blob/master/PowerShellFar/PowerShellFar.build.ps1)
    * [FarNet.build.ps1 - dispatches tasks to 11 child projects](https://github.com/nightroman/FarNet/blob/master/FarNet/FarNet.build.ps1)
        * [FarNet/.build.ps1](https://github.com/nightroman/FarNet/blob/master/FarNet/FarNet/.build.ps1)
        * [FarNetMan/.build.ps1](https://github.com/nightroman/FarNet/blob/master/FarNet/FarNetMan/.build.ps1)
        * [FarNet.tasks.ps1 - task library imported by build scripts](https://github.com/nightroman/FarNet/blob/master/FarNet/FarNet.tasks.ps1)
            * [FarNet.Settings/.build.ps1 - trivial with all tasks imported](https://github.com/nightroman/FarNet/blob/master/FarNet/FarNet.Settings/.build.ps1)
            * Other projects with trivial build scripts ...

---
### red-gate build scripts

Some red-gate projects use Invoke-Build scripts:

- [build-script-template/build.ps1](https://github.com/red-gate/build-script-template/blob/master/.build/build.ps1)
- [XmlDoc2CmdletDoc/build.ps1](https://github.com/red-gate/XmlDoc2CmdletDoc/blob/master/.build/build.ps1)
- [RedGate.ThirdParty.NodeJs/build.ps1](https://github.com/red-gate/RedGate.ThirdParty.NodeJs/blob/master/.build/build.ps1)

---
### PowerShell/vscode-powershell

[vscode-powershell.build.ps1](https://github.com/PowerShell/vscode-powershell/blob/master/vscode-powershell.build.ps1)

PowerShell extension for Visual Studio Code.

---
### PowerShell/PowerShellEditorServices

[PowerShellEditorServices.build.ps1](https://github.com/PowerShell/PowerShellEditorServices/blob/master/PowerShellEditorServices.build.ps1)

Common functionality across multiple editors.

---
### PowerShell/Phosphor

[Phosphor.build.ps1](https://github.com/PowerShell/Phosphor/blob/master/Phosphor.build.ps1)

PowerShell module designed for generating user interfaces from PowerShell modules.

---
### MathieuBuisson/PSCodeHealth

[PSCodeHealth.build.ps1](https://github.com/MathieuBuisson/PSCodeHealth/blob/master/PSCodeHealth.build.ps1)

PowerShell module gathering PowerShell code quality and maintainability metrics.

---
### AtlassianPS/JiraPS

[JiraPS.build.ps1](https://github.com/AtlassianPS/JiraPS/blob/master/JiraPS.build.ps1)

PowerShell module to interact with Atlassian JIRA.

<!--
### OneBuild

[lholman/OneBuild/OneBuild.build.ps1](https://github.com/lholman/OneBuild/blob/master/OneBuild.build.ps1)

*OneBuild* is a modular set of convention based .NET solution build scripts
written in PowerShell, relying on *Invoke-Build* for task automation. See
[OneBuild](https://github.com/lholman/OneBuild) for more details.
-->

<!--
### PowerShell/PSScriptAnalyzer

[PowerShell/PSScriptAnalyzer/.build.ps1](https://github.com/PowerShell/PSScriptAnalyzer/blob/master/.build.ps1)

PSScriptAnalyzer is a static code checker for Windows PowerShell modules and scripts.
-->

<!--
### PowerShell/Polaris

[PowerShell/Polaris/Polaris.build.ps1](https://github.com/PowerShell/Polaris/blob/master/Polaris.build.ps1)

A cross-platform, minimalist web framework for PowerShell Core 6.
-->
