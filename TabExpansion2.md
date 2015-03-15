
PowerShell v3.0+ provides powerful code completion tools and ability to
customize and extend them even though official guidelines are seemingly
missing.

One known way is to replace the built-in function `TabExpansion2` with slightly
modified. The new one exposes options and provides extension mechanisms, e.g.
via profile scripts. *TabExpansionProfile.Invoke-Build.ps1* is such a script.

Here is the ready to use
[TabExpansion2.ps1](https://github.com/nightroman/FarNet/blob/master/PowerShellFar/TabExpansion2.ps1)
which is compatible with *TabExpansionProfile.Invoke-Build.ps1* right away. How to use it:

- Put *TabExpansionProfile.Invoke-Build.ps1* in the path.
- Invoke *TabExpansion2.ps1*, normally in the beginning of a PowerShell session from a profile script.

This is it. Custom completers for *Invoke-Build.ps1* should start to work.
Namely:

- `Task` - Task names are completed from the default or specified build script.
- `File` - For `**` gets directories otherwise directories and *.ps1* files.

Another useful feature is ability to complete *Invoke-Build.ps1* dynamic
parameters which come from a build script, the default or specified.
This feature is built-in and should work right away.

---
