
Here are some guidelines based on exploring public Invoke-Build scripts.
They are not rules, scripts may work fine even if they do not follow.
But sometimes scripts may be simpler, more effective and flexible.

***
### Use Enter-Build for initialization code

Build scripts may require some initialization code, e.g. for loading modules
and assemblies, preparing and checking the build environment, etc. It looks
tempting to use a special task `Init` and reference it from all other tasks.
This works and many scripts use this approach.

There is a simpler way. The special block `Enter-Build` is always invoked
before tasks. It is similar to a task `Init` but you do not have to care
of adding it to other tasks.

Another reason why `Enter-Build` may be better than a task `Init` is the scope.
`Enter-Build` is invoked in the build script scope. Thus, variables, functions,
aliases created in it are available for tasks. In contrast, a task `Init` is
invoked in its own scope. Creation of script scope items is possible but you
must use the prefix `script` and dot-sourcing into the script is not easy.

DO

```powershell
Enter-Build {
    'Loading modules...'
}

task Task1 {
    'Doing Task1...'
}

task Task2 {
    'Doing Task2...'
}
```

DO NOT

```powershell
task Init {
    'Loading modules...'
}

task Task1 Init, {
    'Doing Task1...'
}

task Task2 Init, {
    'Doing Task2...'
}
```


***
### Use the predefined or custom $BuildRoot

Use the predefined variable `$BuildRoot`. Avoid similar variables, especially
newly created. By default `$BuildRoot` is the build script directory but this
is configurable, scripts can change it once on loading.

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

***
### Redundant hooks in template scripts

A pattern recently emerged in build script templates: predefined extensions
tasks (hooks). They are defined as empty tasks and a user is supposed to
add some code to them when needed.

**Template with redundant hooks**

The main task is *Bar*. A user may add code to empty tasks *BeforeBar* and
*AfterBar*. When *Bar* is invoked user hooks are invoked before and after
predefined *CoreBar*.

Note that four tasks are defined in order to make *Bar*.

```powershell
### main part, normally not modified by a user

    task Bar BeforeBar, CoreBar, AfterBar

    task CoreBar {
        # making Bar...
    }

### user part with predefined dummy hooks

    task BeforeBar {}
    task AfterBar {}
```

**Template with commented out hooks**

There is a simpler pattern. Instead of dummy *BeforeBar* and *AfterBar* a
script may provide commented out hooks with parameters `-Before Bar` and
`-After Bar`.

Note that one task is originally defined instead of four, *Bar*. At the same
time a user is able to inject hooks, i.e. uncomment and implement provided
hints.

```powershell
### main part, normally not modified by a user

    task Bar {
        # making Bar...
    }

### user part with commented out hooks

    #task BeforeBar -Before Bar {}
    #task AfterBar -After Bar {}
```

**Remarks**

The first example with four tasks still makes some sense if *CoreBar* is
supposed to be invoked alone in some cases, i.e. as *Bar* without hooks.

The second example with one original task may support this scenario, e.g. a
hook task may have a condition depending on a build property, so that it is
invoked or skipped optionally:

```powershell
### main script

    task Bar {
        # making Bar...
    }

### extensions

    task AfterBar -After Bar -If (...) {
        # completing Bar...
    }
```

Which way is better in such special cases? It is up to an author to choose.
The second approach looks cleaner. We add extensions only when they are
needed. If they are not always needed then we add them with conditions.
And there is no need to provide commented out hints for each task, one
example is enough. In contrast, the first approach must have dummies.
