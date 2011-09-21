## Invoke-Build (this project, PowerShell)

[.build.ps1](https://github.com/nightroman/Invoke-Build/blob/master/.build.ps1)

There is nothing to compile in this project, the script automates project
related tasks like tests, making release packages, etc.

## Mdbc (C#, PowerShell)

[.build.ps1](https://github.com/nightroman/Mdbc/blob/master/.build.ps1)

This script is an example of mixed build tools: *Invoke-Build* and *MSBuild*
work together and call each other.

Among other tasks this script builds the related C# project and at the same
time contains the task *PostBuild* which is called by *MSBuild* as the
post-build event of this project.

## Helps (PowerShell)

[.build.ps1](https://github.com/nightroman/Helps/blob/master/.build.ps1)

There is nothing to compile in this project, the script automates project
related tasks like building help, tests, making release packages, etc.
