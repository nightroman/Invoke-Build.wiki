
PowerShell v3 has powerful code completion tools and ability to customize and
extend them even though official guidelines on how to do this are seemingly
missing.

One known from the Web way is to replace the built-in function `TabExpansion2`
with slightly modified which exposes options to be customized and provides
extension mechanisms, e.g. via profile scripts like included in the package
*TabExpansionProfile.Invoke-Build.ps1*.

Here is the ready to use
[TabExpansion2.ps1](https://farnet.googlecode.com/svn/trunk/PowerShellFar/TabExpansion2.ps1)
which is compatible with *TabExpansionProfile.Invoke-Build.ps1* right away. How to use it:

- Put *TabExpansionProfile.Invoke-Build.ps1* somewhere the system path.
- Invoke *TabExpansion2.ps1*, normally in the beginning of a PowerShell session from a profile script.

This is it. Custom completers for *Build.ps1* and *Invoke-Build.ps1* should
start to work. Namely:

- `Task` - Task names are completed from the default or specified build script.
- `File` - `[Tab]`, if nothing is yet specified, expands to *.build.ps1* and *.test.ps1* files.

NOTE: Another useful feature is ability to complete dynamic parameters of
[Build.ps1](https://github.com/nightroman/Invoke-Build/wiki/Build.ps1)
that actually come from a build script, the default or specified. This feature
is built-in and should work right away.
