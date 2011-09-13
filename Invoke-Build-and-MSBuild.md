*Invoke-Build*'s PowerShell scripts and *MSBuild*'s XML scripts are quite
different. But the concepts of these build tools are very similar:

    MSBuild                      Invoke-Build
    -------                      ------------
    Default build file           A single *.build.ps1 or the .build.ps1
    DefaultTargets               "." is the default task
    Import                       . or & script
    Target                       Task
    Condition                    -If
    Inputs, Outputs              -Inputs, -Outputs
    DependsOnTargets             -Jobs, referenced task names
    Tasks                        -Jobs, PowerShell code in script blocks
    AfterTargets, BeforeTargets  -After, -Before
