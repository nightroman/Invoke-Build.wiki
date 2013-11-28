
*Build.ps1* is a wrapper of *Invoke-Build.ps1* with several extra options and
features. It is specifically designed for interactive use from a command line.

Note that *Invoke-Build.ps1* is still preferable for use in scripts. With its
fewer features it is faster and it is less likely going to introduce breaking
changes. As far as *Build.ps1* is mostly for command lines it is assumed to be
relatively safe to change in the future.

----
## Dynamic Parameters

*Build.ps1* creates dynamic parameters from build script parameters. Namely, if
a build script parameter names do not conflict with *Build.ps1* parameter names
then script parameters can be specified for Build.ps1 itself.

Example. *My.build.ps1* has the following parameters:

    param(
        $Platform = 'Win32',
        $Configuration = 'Release'
    )

Then it is invoked with its parameters like this:

    Build task1 My.build.ps1 -Platform x64 -Configuration Debug

This syntax is natural and it is easier to type than using the alternative
syntax with `Parameters`:

    Build task1 My.build.ps1 -Parameters @{Platform = 'x64'; Configuration = 'Debug'}

Moreover, dynamic parameters are recognised and processed by *TabExpansion*
which improves discoverability of parameters and reduces typing even more.

NOTE: Dynamic parameters and `-Parameters @{...}` are mutually exclusive. If
`Parameters` is used then dynamic parameters are not created and attempts to
use them result in errors.

NOTE: `-Parameters @{...}` is the only way if a build script parameter names
intersect with *Build.ps1* parameter names.

----
## Additional Options

The script adds these features:

* If the parameter `File` is not specified and there is no _*.build.ps1_ found then
    * If the script `$env:InvokeBuildGetFile` exists then it is called in order to *suggest* a file.
    * If `File` is still not defined the script searches for _*.build.ps1_ candidates in the parent tree.
* The switch parameter `Summary` tells to show task summary after the build.
* The switch `Tree` tells to show task tree for the specified or all tasks.
* The switch `Comment` tells to show task comments in addition to the tree.

----
Example. The command

    Build Package -Summary

invokes the task `Package` and shows summary information after the build:

    ...
    Done /Package 00:00:01.5288000
    WARNING: Git status: M  .build.ps1, M  Build.ps1, M  Demo/Wrapper.test.ps1
    Build succeeded with warnings. 5 tasks, 0 errors, 1 warnings 00:00:01.8096000

    ---------- Build Summary ----------

    00:00:00.2808000 ConvertMarkdown C:\ROM\APS\Markdown.tasks.ps1:15
    00:00:00.8112000 Help C:\ROM\APS\Do\Invoke-Build\.build.ps1:56
    00:00:00.0936000 UpdateScript C:\ROM\APS\Do\Invoke-Build\.build.ps1:43
    00:00:00.0780000 GitStatus C:\ROM\APS\Do\Invoke-Build\.build.ps1:34
    00:00:01.5288000 Package C:\ROM\APS\Do\Invoke-Build\.build.ps1:63

----
Example. The command

    Build Package -Tree

shows the task tree:

    Package (NuGet, PackageTest)
        ConvertMarkdown (Package)
            {}
        Help (., Package)
            {}
        UpdateScript (Package, Test)
            {}
        GitStatus (Package)
            {}
        {}

----
Example. The command

    Build -Comment

also shows the tree and includes task comments:

    # Make the package directory z\tools for NuGet.
    Package (NuGet, PackageTest)
        <#
        Task: Convert markdown files to HTML files (using MarkdownDeep).
        Requires:
        * MarkdownDeep.dll and its environment variable $env:MarkdownDeep
            * NuGet install MarkdownDeep.NET
            * https://github.com/toptensoftware/MarkdownDeep
        Inputs: Markdown files in the current location.
        Outputs: *.htm files with same base names as input.
        #>
        ConvertMarkdown (Package)
            {}
        # Build the PowerShell help file in the working directory.
        Help (., Package)
            {}
        # Copy scripts and help from working location to the project.
        # Fail if the project files are newer, to be resolved manually.
        UpdateScript (Package, Test)
            {}
        # Warn about not empty git status if .git exists.
        GitStatus (Package)
            {}
        {}

----
