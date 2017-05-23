
Here are some guidelines based on exploring public Invoke-Build scripts.
They are not rules, scripts may work fine even if they do not follow.
But sometimes scripts may be simpler, more effective and flexible.

***
### Use the predefined or custom $BuildRoot

Use the predefined variable `$BuildRoot`. Avoid similar variables, especially
newly created. By default `$BuildRoot` is the build script directory but this
is configurable.

DO

```powershell
    task MyTask {
        Invoke-Something $BuildRoot
    }
```

DO NOT

```powershell
    $MyBuildDirectory = $PSScriptRoot

    task MyTask {
        Invoke-Something $MyBuildDirectory
    }
```

If the build root should be different then change `$BuildRoot` in the beginning
of your script. Then all tasks may rely on the new `$BuildRoot` maintained
current by the engine.

DO

```powershell
    $BuildRoot = <full directory path>

    task MyTask {
        Invoke-Something
    }
```

DO NOT

```powershell
    $MyBuildDirectory = <full directory path>

    task MyTask {
        Set-Location $MyBuildDirectory
        Invoke-Something
    }
```

***
### Use Set-Location instead of Push-Location and Pop-Location

In tasks, use `Set-Location` instead of `Push-Location` and `Pop-Location`. The
build engine takes care of restoring the location to `$BuildRoot`. Push-and-pop
makes sense only if the original location is needed in the same task later.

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

Besides, the above code is simplified and not safe. If an error breaks the task
before `Pop-Location` then the location stack remains not clean. The proper
code should be even more complex than the recommended *DO* version:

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

In functions called from tasks `Write-Error` is fine and even preferable if
errors should point to the calling task. Consider using `-ErrorAction Stop`
to make sure errors are terminating.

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
### Do not overuse -Before and -After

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
