
Build and task failures are various exceptions and terminating errors. Not
terminating PowerShell errors are not failures, they are completely ignored.
Note that the engine sets `$ErrorActionPreference = 'Stop'`, so that errors by
default are terminating unless error action preference is changed or specified
explicitly as something else on cmdlet invocations.

Invoke-Build invokes build scripts and their tasks, catches their failures and
basically re-throws them after logging and doing some extra checks for tasks
(tasks do not fail the build if their references are protected: `@{Task=1}`).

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

One special use case is invoking Invoke-Build from MSBuild using the task
*Exec*. Nothing special is needed for failure detection, this task fails due to
not zero exit code when Invoke-Build fails.

    <Exec Command='PowerShell.exe -NoProfile "Invoke-Build ..."'/>

Another MSBuild use case is *PostBuildEvent* in Visual Studio projects (their
are also MSBuild scripts). Nothing special is needed for failure detection,
too. The post build event fails if Invoke-Build fails.

    <PropertyGroup>
        <PostBuildEvent>PowerShell.exe -NoProfile "Invoke-Build ..."</PostBuildEvent>
        <RunPostBuildEvent>OnBuildSuccess</RunPostBuildEvent>
    </PropertyGroup>
