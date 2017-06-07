
---
### [Pask](https://github.com/lsgroi/Pask)

Task-oriented PowerShell build automation for .NET based on a set of conventions.
It leverages Invoke-Build and it consists of a set of predefined tasks and the
ability to create custom ones.

---
### [PSModuleBuild](https://github.com/zloeber/PSModuleBuild)

A scaffolding framework which can be used to kickstart a generic PowerShell
module project. It includes the base files and scripts required to perform
regular build releases, uploading to the powershell gallery, and other such
fun. All the hard work is done with the excellent invoke-build project engine,
a rather large set of build tasks for it, and a custom Plaster template.

---
### [OneBuild](https://github.com/lholman/OneBuild)

*OneBuild* is a modular set of convention based .NET solution build scripts
written in PowerShell, relying on *Invoke-Build* for task automation.

---
### [PowerTasks](https://github.com/shaynevanasperen/PowerTasks)

A PowerShell task runner based on *Invoke-Build*. PowerTasks was created in
order to remove the boilerplate code from build scripts.

---
### [VSTS Extension](https://marketplace.visualstudio.com/items?itemName=qetza.invokebuild)

A Visual Studio Team Services extension which contains a build task that runs
*Invoke-Build* build scripts.

---
### [red-gate/build-script-template](https://github.com/red-gate/build-script-template)

This repo contain an example/template that could be used when adding a build script to a project.

* We have a PowerShell script that runs the build. This script does everything,
  including gathering dependencies, generating version numbers, compiling,
  running tests, building and publishing NuGet packages. A build on TeamCity
  should, ideally, be a call to this script, and it should produce the same
  output as running it locally.
* We use [Invoke-Build](https://github.com/nightroman/Invoke-Build) as our 'make'.
* We have a `build\_init.ps1` script that defines the entry points for the PowerShell commands.
* We use [RedGate.Build](https://github.com/red-gate/RedGate.Build) as a useful library of build-related functions.
