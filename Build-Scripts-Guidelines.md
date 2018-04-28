
Here are some guidelines based on exploring public Invoke-Build scripts.
They are not rules, scripts may work fine even if they do not follow.

***
### Use Enter-Build or check $WhatIf for initialization

Build scripts often use some initialization code invoked before tasks. If it is
just about setting a few script scope variables then it's fine to do this in
the script body, usually before the first task.

But for heavier jobs like loading modules or changing something outside the
script consider using `Enter-Build`, the special block invoked before tasks.
Note that it is invoked the script scope, almost as if its code is there.
Alternatively, you may check the build variable `$WhatIf -eq $false` for
invoking your initialization code.

Why is this needed? Because build scripts are not always invoked for running.
They may be invoked just for getting task information or code completion.

**Example with `Enter-Build`**

```powershell
Enter-Build {
    'Prepare for tasks...'
}

task Task1 {
    'Doing Task1...'
}
```

**Example with `$WhatIf`**

```powershell
if (-not $WhatIf) {
    'Prepare for tasks...'
}

task Task1 {
    'Doing Task1...'
}
```

***
### Use the default or custom $BuildRoot

For getting the build directory, use the predefined variable `$BuildRoot`.
Avoid similar variables, especially newly created, for the same thing.

The engine sets the current location to `$BuildRoot` before invoking tasks.
That is why use of `$BuildRoot` is more consistent than use of other variables.

By default `$BuildRoot` is the build script directory. If it should be
different then change `$BuildRoot` in the beginning of your script. Then all
tasks may rely on the new custom `$BuildRoot` maintained current by the engine.

DO

```powershell
$BuildRoot = ...

task MyTask {
    Invoke-Something
}
```

DO NOT

```powershell
$MyBuildDirectory = ...

task MyTask {
    Set-Location $MyBuildDirectory
    Invoke-Something
}
```

***
### Use Set-Location instead of Push-Location and Pop-Location

In tasks, use `Set-Location` instead of `Push-Location` and `Pop-Location`. The
build engine takes care of restoring the location to `$BuildRoot`.

Push-and-pop makes sense only if the original location is needed in the same
task later. But the original location of a task is always `$BuildRoot`, so
that `Set-Location $BuildRoot` will do the same (but safer, see later).

DO

```powershell
task MyTask {
    Set-Location ...
    ...
}
```

DO NOT

```powershell
task MyTask {
    Push-Location ...
    ...
    Pop-Location
}
```

Besides, the above code is not safe. If an error happens before `Pop-Location`
then the location stack remains not clean. The proper code should be:

```powershell
task MyTask {
    Push-Location ...
    try {
        ...
    }
    finally {
        Pop-Location
    }
}
```

***
### Consider throw instead of Write-Error

Consider using `throw` instead of `Write-Error` in task code. `throw` results
in error information pointing to the line with it which is useful for analysis
and jumping to the source, e.g. from VSCode output with <kbd>Ctrl+Click</kbd>.
In contrast, `Write-Error` errors point to the calling engine code which is
useless for troubleshooting.

DO

```powershell
task MyTask {
    if (...) {
        throw 'Something is wrong'
    }
}
```

DO NOT

```powershell
task MyTask {
    if (...) {
        Write-Error 'Something is wrong'
    }
}
```

CAVEAT

In functions called from tasks, `Write-Error` is fine and even preferable if
errors should point to the calling task.

***
### Avoid Write-Host

Avoid `Write-Host` unless you deliberately target some messages for console
only and do not need them in the redirected output, e.g. in build log files.

Use `Write-Build` for colored console output which is not lost on redirection.
For not colored messages from tasks just output text directly or write by
`Write-Output`.

DO

```powershell
    task MyTask {
        'Message 1'
        Write-Output 'Message 2'
        Write-Build Green 'Green message'
    }
```

DO NOT

```powershell
    task MyTask {
        Write-Host 'Message 1'
        Write-Host 'Message 2'
        Write-Host 'Green message' -ForegroundColor Green
    }
```

CAVEAT

Remember that only tasks and `Enter/Exit-*` blocks may output freely, with or
without `Write-Build`. Functions with their own returned data cannot. This is
not about Invoke-Build, this is PowerShell.

***
### Avoid -Before and -After

Unless there are reasons, avoid using `-Before` and `-After` in order to define
task relations. The normal way to define task relations is to list them in the
parameter `-Jobs`, with the parameter name normally omitted. `-Before` and
`-After` are for special cases when tasks cannot be modified directly.

DO

```powershell
task MyTask1 {
    ...
}

task MyTask2 Task1, {
    ...
}
```

DO NOT

```powershell
task MyTask1 -Before MyTask2 {
    ...
}

task MyTask2 {
    ...
}
```
