
[Invoke-TaskFromVSCode.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/Invoke-TaskFromVSCode.ps1

The script [Invoke-TaskFromVSCode.ps1] invokes the current task from the build
script being edited in VSCode. It is invoked either in the VSCode session or in
an external PowerShell console.

The script requires the VSCode PowerShell extension installed.

The current task is the task at the caret line or above. If none is found
then the default task is invoked. Currently the script should be saved
manually before invoking ([#258](https://github.com/PowerShell/PowerShellEditorServices/issues/258)).

In order to register editor commands create or open the VSCode profile:

```
    C:\Users\...\Documents\WindowsPowerShell\Microsoft.VSCode_profile.ps1
```

and add two commands:

```powershell
    Register-EditorCommand -Name IB -DisplayName 'Invoke task' -ScriptBlock {
        param($Context)
        Invoke-TaskFromVSCode.ps1
    }

    Register-EditorCommand -Name IBConsole -DisplayName 'Invoke task in console' -SuppressOutput -ScriptBlock {
        param($Context)
        Invoke-TaskFromVSCode.ps1 -Console
    }
```

These commands assume that *Invoke-TaskFromVSCode.ps1* is in the path.
If this is not the case then specify the full script path.

In order to invoke these commands in VSCode, press <kbd>F1</kbd> or
<kbd>Ctrl+Shift+P</kbd> to open the command palette. Type the characters *addi*
until you see the item *PowerShell: Show Additional Commands*. Choose the
command and press <kbd>Enter</kbd>.
