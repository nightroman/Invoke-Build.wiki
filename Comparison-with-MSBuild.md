*Invoke-Build* PowerShell scripts and *MSBuild* XML scripts are quite
different. But the concepts of these build tools are almost the same:

    MSBuild                      Invoke-Build
    -------                      ------------
    Default build script         A single *.build.ps1 or .build.ps1
    DefaultTargets               "." task is the default
    Import                       Dot-source or invoke
    Target                       Task
    Condition                    -If
    Inputs, Outputs              -Inputs, -Outputs
    DependsOnTargets             -Jobs, referenced task names
    Tasks                        -Jobs, PowerShell script blocks
    AfterTargets, BeforeTargets  -After, -Before
