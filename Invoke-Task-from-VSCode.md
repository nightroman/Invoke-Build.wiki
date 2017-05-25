
[Invoke-TaskFromVSCode.ps1]: https://www.powershellgallery.com/packages/Invoke-TaskFromVSCode

The script [Invoke-TaskFromVSCode.ps1] invokes the current task from the build
script edited in VSCode. It is invoked either in the session or in an external
PowerShell console.

The script requires the VSCode PowerShell extension.

The current task is the task at the caret or above. If none is found
then the default task is invoked. Currently the script should be saved
manually ([#258](https://github.com/PowerShell/PowerShellEditorServices/issues/258)).

Invoke the script directly from the integrated console or register it for
*PowerShell.ShowAdditionalCommands*. Create or open the VSCode profile:

```
    C:\Users\...\Documents\WindowsPowerShell\Microsoft.VSCode_profile.ps1
```

and add commands:

```powershell
    Register-EditorCommand -Name IB1 -DisplayName 'Invoke task' -ScriptBlock {
        Invoke-TaskFromVSCode.ps1
    }

    Register-EditorCommand -Name IB2 -DisplayName 'Invoke task in console' -SuppressOutput -ScriptBlock {
        Invoke-TaskFromVSCode.ps1 -Console
    }
```

Specify the full path if *Invoke-TaskFromVSCode.ps1* is not in the path.

You can add a keyboard shortcut for *PowerShell.ShowAdditionalCommands*.
