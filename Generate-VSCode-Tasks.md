
[New-VSCodeTask.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/New-VSCodeTask.ps1

The script *[New-VSCodeTask.ps1]* generates VSCode tasks bound to a specified
or default build script tasks and *Invoke-Build.ps1* as a task runner.

The default task becomes a so called VSCode build task which is invoked by
`[Ctrl-Shift-B]`. The default task is "." if it exists, otherwise it is the
first task.

In order to invoke another task from VSCode use `[Ctrl-P]` and type `task`.
Then type a task name or select it from the opened list of all tasks.

Only tasks with certain names are included. They contain alphanumeric
characters, "_", ".", and "-", with the first character other than "-".

**Handy output links**

If an error stops the build then VSCode output window shows the links to the
problem location. Use `[Ctrl-Click]` to open the problem source.

This feature can be used for something else. For example this function in a
build script outputs the location of every invoked task.

    function Enter-BuildTask {'{0}:{1}' -f $Task.InvocationInfo.ScriptName, $Task.InvocationInfo.ScriptLineNumber}

As a result, looking through the output even without errors it is possible to
navigate directly to a particular task in order to change something.

**How to use the script**

**Step 1.**
Change the current location to the VSCode workspace directory. The new file to
be created is *./.vscode/tasks.json*. The existing file, if any, is replaced.

**Step 2.**
Invoke *New-VSCodeTask.ps1*.

If the default build script is in the workspace root directory and
*Invoke-Build.ps1* is in the path then parameters are not needed:

    New-VSCodeTask

Otherwise specify the parameter `BuildFile` or `InvokeBuild` or both. If the
workspace directory is not going to be moved then absolute paths may be used.
Otherwise path relative to the workspace root should be be used. For example:

    New-VSCodeTask .\Scripts\Build.ps1 .\Tools\Invoke-Build\Invoke-Build.ps1

**IMPORTANT**

When you generate VSCode tasks for a workspace the first time make sure you do
not have *./.vscode/tasks.json* or anything important in it. The file is going
to be replaced.

When the file is generated do not edit it. Modify the specified build script
instead. *tasks.json* does not have to regenerated on every change. This is
needed only when tasks are added, removed, or renamed.

If reordering of tasks changes the default task then regeneration may be needed
as well, so that `[Ctrl-Shift-B]` is bound to the new first task. This only
makes sense if the first task changes and there is no "." task which is the
default regardless of the order.

---
