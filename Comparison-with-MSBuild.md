*Invoke-Build* PowerShell scripts and *MSBuild* XML scripts use different
syntax. But build flow, scripts structure, and concepts are very similar:

    MSBuild                      Invoke-Build
    -------                      ------------
    Default build script         A single *.build.ps1 or .build.ps1
    InitialTargets               Whatever a build script invokes
    DefaultTargets               The . or the first added task
    Properties                   Script/environment variables
    Import                       Dot-source or invoke
    Target                       Task
    Condition                    -If
    Inputs, Outputs              -Incremental or -Partial
    DependsOnTargets             -Jobs, referenced task names
    Tasks                        -Jobs, PowerShell script blocks
    AfterTargets, BeforeTargets  -After, -Before

One noticeable difference is that Invoke-Build task jobs combine two MSBuild
target features together: dependent targets and own target tasks. The `Jobs`
parameter is a list of strings (dependent task names, analogue of dependent
targets) and script blocks (analogue of own target tasks). Thus, `Jobs` can
define classic MSBuild scenarios (dependent tasks first, own scripts second)
and other scenarios with dependent tasks invoked after or even between script
jobs.

Invoke-Build concept of properties is slightly different. Properties are just
standard PowerShell variables. Some of them can be specified as build script
parameters, somewhat similar to MSBuild properties specified in command lines.
But environment variables are not used automatically in Invoke-Build scripts.
They have to be either referenced explicitly as `$env:Name` or a variable value
should be defined by the helper function `Get-BuildProperty` (`property`) which
allows to inherit an existing PowerShell or environment variable value or use a
default value.
