*Invoke-Build* PowerShell scripts and *MSBuild* XML scripts are quite
different. But the concepts of these build tools are almost the same:

    MSBuild                      Invoke-Build
    -------                      ------------
    Default build script         A single *.build.ps1 or .build.ps1
    InitialTargets               Whatever build scripts invoke
    DefaultTargets               The "." task is the default
    Import                       Dot-source or invoke
    Target                       Task
    Condition                    -If
    Inputs, Outputs              -Inputs, -Outputs
    DependsOnTargets             -Jobs, referenced task names
    Tasks                        -Jobs, PowerShell script blocks
    AfterTargets, BeforeTargets  -After, -Before

One conceptual difference is that Invoke-Build task jobs combine two MSBuild
target features together: dependent targets and own target tasks. The `Jobs`
parameter is a list of strings (dependent task names, analogue of dependent
targets) and script blocks (analogue of own target tasks). Thus, `Jobs` can
define classic MSBuild scenarios (dependent tasks first, own tasks second)
and scenarios with dependent tasks invoked after or between script jobs.

Another difference is that tasks added to another task jobs by the `Before`
parameter are invoked before original jobs of the altered task. In contrast,
MSBuild invokes `BeforeTargets` after dependent targets and before own tasks.
