
PowerShell v3 provides powerful code completion tools and ability to customize
and extend them even though official guidelines are seemingly missing.

One known from the Web way is to replace the built-in function `TabExpansion2`
with slightly modified. The new one exposes options and provides extension
mechanisms, e.g. via profile scripts. Included to the package
*TabExpansionProfile.Invoke-Build.ps1* is such a script.

Here is the ready to use
[TabExpansion2.ps1](https://farnet.googlecode.com/svn/trunk/PowerShellFar/TabExpansion2.ps1)
which is compatible with *TabExpansionProfile.Invoke-Build.ps1* right away. How to use it:

- Put *TabExpansionProfile.Invoke-Build.ps1* in the system path.
- Invoke *TabExpansion2.ps1*, normally in the beginning of a PowerShell session from a profile script.

This is it. Custom completers for *Build.ps1* and *Invoke-Build.ps1* should
start to work. Namely:

- `Task` - Task names are completed from the default or specified build script.
- `File` - `[Tab]`, if nothing is yet specified, expands to *.build.ps1* and *.test.ps1* files.

NOTE: Another useful feature is ability to complete dynamic parameters of
[Build.ps1](https://github.com/nightroman/Invoke-Build/wiki/Build.ps1)
that come from a build script, the default or specified. This feature
is built-in and should work right away.
