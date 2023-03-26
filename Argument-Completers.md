
[Invoke-Build.ArgumentCompleters.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Invoke-Build.ArgumentCompleters.ps1

PowerShell provides powerful code completion tools and extensions.
One of the useful features is custom argument completers.

The script [Invoke-Build.ArgumentCompleters.ps1] registers `Invoke-Build`
completers. You may install it from PSGallery (included to the path):

````powershell
Install-Script Invoke-Build.ArgumentCompleters
````

or download and choose your own location:

````powershell
Save-Script Invoke-Build.ArgumentCompleters -Path .
````

Completers are defined for two `Invoke-Build` parameters:

- `Task` - Task names are completed from the default or specified build script.
- `File` - For `**` gets directories otherwise directories and *.ps1* files.

Note that completion of dynamic parameters coming from a build script also
works, with or without custom completers. This feature is built-in.

### How to use with different completion engines

#### PowerShell v5+ native `Register-ArgumentCompleter`

Invoke installed or downloaded completers, e.g. in your PowerShell profile, see
the variable `$PROFILE`

```
Invoke-Build.ArgumentCompleters.ps1
```

#### [TabExpansionPlusPlus](https://github.com/lzybkr/TabExpansionPlusPlus) (module)

Put `Invoke-Build.ArgumentCompleters.ps1` to the TabExpansionPlusPlus module
directory in order to be loaded automatically. Or invoke it after importing
the module, e.g. in your PowerShell profile.

#### [TabExpansion2.ps1](https://www.powershellgallery.com/packages/TabExpansion2) (script)

Put `Invoke-Build.ArgumentCompleters.ps1` to the path in order to be loaded
automatically on the first completion. Or invoke after `TabExpansion2.ps1`,
e.g. in your PowerShell profile.

### Use Enter-Build or $WhatIf in build scripts

This is recommended for all build scripts, especially for scripts designed for
task name completion and other introspections. Any significant script level
code should be wrapped by `Enter-Build {...}` or `if (!$WhatIf) {...}`.
Otherwise the code is invoked on task name completion and tools like
`Invoke-Build ?`, `Invoke-Build -WhatIf`, and etc.
