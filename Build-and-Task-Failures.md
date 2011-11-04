
Build and task failures are exceptions and terminating errors. Not terminating
errors are not failures, they are completely ignored. Note that the engine sets
`$ErrorActionPreference = 'Stop'`, so that errors are terminating by default.
But error action preference can be changed by build scripts for all its tasks
or error action can be specified on invocation of a command.

Invoke-Build invokes build scripts and their tasks, catches errors and mostly
re-throws them after logging and doing some extra checks for tasks (tasks do
not break builds if their references are protected as `@{Task=1}`).

## How To Fail

There are several ways to cause failures with more or less important
differences in errors.

### Assert

Use `assert` (`Assert-BuildTrue`) in order to check for a condition and fail
with the default or a custom message if a condition is not evaluated to true.

    task Example {
        assert ... "Something is wrong."
    }

Error messages from `assert` are distinctive, they emphasize the fact that an
error is due to unexpected conditions. Error source information points to the
line of code where `assert` fails.

### Throw

Use standard PowerShell `throw` in order to throw an exception from task code
(it is often just an error message).

    task Example {
        throw "Something is wrong."
    }

Error source information points to the code line where an error is thrown.

### Do Not Write-Error in Tasks

Do not use `Write-Error` in tasks. It works but error source information is
useless, it points to some engine code that calls a task, not actual error
source (still, information about failed task and its location is provided).

On the other hand, `Write-Error` can be useful in a function shared between
tasks if such errors should point to a task which calls a function and causes
its failure (for example, in case of invalid arguments it is important to know
where it is called from, so `Write-Error` is better than `throw` or `assert`).

    task Example {
        Test "invalid name"
    }

    function Test($Name) {
        if ($Name -NotMatch '^\w+$') {
            Write-Error "Invalid name." -ErrorAction Stop
        }
    }

## Build Failure Detection

**PowerShell script**

If Invoke-Build is called from PowerShell and a caller is about to process
failures then `try..catch` pattern should be used.

    try {
        Invoke-Build ...
    }
    catch {
        # build has failed, $_ is the error
        ...
    }

**Batch script**

If Invoke-Build is called by other applications with *PowerShell.exe* then a
caller analyses the exit code. It is 0 if a build succeeds. Other exit codes
(normally 1) are for failures.

    PowerShell.exe -NoProfile -Command "Invoke-Build ..."
    if ERRORLEVEL 1 goto fail

    echo Build succeeded.
    exit 0

    :fail
    echo Build FAILED.
    exit 1

**MSBuild script**

One use case is invoking Invoke-Build from MSBuild using the task *Exec*.
Nothing special is needed for failure detection, this task fails when
Invoke-Build fails (due to not zero exit code).

    <Exec Command='PowerShell.exe -NoProfile "Invoke-Build ..."'/>

Another MSBuild use case is *PostBuildEvent* in Visual Studio projects (their
are also MSBuild scripts). Nothing special is needed for failure detection,
too. The post build event fails if Invoke-Build fails.

    <PropertyGroup>
        <PostBuildEvent>PowerShell.exe -NoProfile "Invoke-Build ..."</PostBuildEvent>
        <RunPostBuildEvent>OnBuildSuccess</RunPostBuildEvent>
    </PropertyGroup>
