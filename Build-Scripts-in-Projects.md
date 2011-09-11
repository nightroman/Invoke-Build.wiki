## Invoke-Build (this project)

[Build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/Build.ps1)

This is an example of a *master* script which is called itself directly, not by
*Invoke-Build.ps1*.

## Mdbc (C#, PowerShell)

[.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

This script is an example of mixed build tools: *Invoke-Build* and *MSBuild*
work together and call each other.

Among other tasks this script builds the related C# project and at the same
time contains the task *PostBuild* which is called by *MSBuild* as the
post-build event of this project.

## Helps (pure PowerShell)

[.build.ps1](https://github.com/nightroman/Helps/blob/master/.build.ps1)

There is nothing to compile in this project, the script automates other typical
tasks like building help, tests, making the zip, etc.
