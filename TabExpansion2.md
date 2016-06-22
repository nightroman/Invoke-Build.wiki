
[Invoke-Build.ArgumentCompleters.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/Invoke-Build.ArgumentCompleters.ps1

PowerShell v3+ provides powerful code completion tools and ability to customize
and extend them even though official guidelines are seemingly missing. The most
useful feature is custom argument completers.

The script [Invoke-Build.ArgumentCompleters.ps1] registers Invoke-Build
completers. In PowerShell v5 it can be installed to the path from PSGallery:

````powershell
    Install-Script Invoke-Build.ArgumentCompleters
````

or downloaded:

````powershell
    Save-Script Invoke-Build.ArgumentCompleters -Path .
````

Completers are defined for two parameters:

- `Task` - Task names are completed from the default or specified build script.
- `File` - For `**` gets directories otherwise directories and *.ps1* files.

Note that it is possible to complete Invoke-Build dynamic parameters which come
from a build script, the default or specified. This feature is built-in and it
should work right away without custom tools.

The script can be used in a few possible ways described below.

#### PowerShell v5 native `Register-ArgumentCompleter`

Simply invoke `Invoke-Build.ArgumentCompleters.ps1`, e.g. in a profile.

#### [TabExpansionPlusPlus](https://github.com/lzybkr/TabExpansionPlusPlus)

Put `Invoke-Build.ArgumentCompleters.ps1` to the TabExpansionPlusPlus module
directory in order to be loaded automatically. Or invoke it after importing
the module, e.g. in a profile.

#### [TabExpansion2.ps1](https://www.powershellgallery.com/packages/TabExpansion2)

Put `Invoke-Build.ArgumentCompleters.ps1` to the path in order to be loaded
automatically on the first completion. Or invoke after `TabExpansion2.ps1`,
e.g. in a profile.

---
