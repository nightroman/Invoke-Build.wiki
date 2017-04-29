
Long running or interactive workflows with expected interruptions can be
automated with persistent builds which allow resuming after interruptions.

---
### Starting persistent builds

In order to make a build persistent use the parameter `Checkpoint` with a path
to the checkpoint file. The file is written before processing of each task and
deleted if the build completes.

For example, this command starts a persistent build with the default initial
task and the default script:

```powershell
    Invoke-Build -Checkpoint checkpoint.clixml
```

---
### Resuming persistent builds

In order to resume an interrupted build use the same parameter `Checkpoint`
with an existing file which was created by a previously interrupted build and
specify the switch `Resume`. In interactive scenarios the switch can be simply
added to the failed command taken from history. Build parameters are ignored
and restored from the checkpoint file.

For example, this command resumes a build from the checkpoint file:

```powershell
    Invoke-Build -Checkpoint checkpoint.clixml -Resume
```

---
### Do not keep unused checkpoints

If a persistent build fails and it is not going to be resumed then the created
checkpoint file should be removed manually. Otherwise, there is a little chance
that it can be eventually used for resuming unintentionally.

---
### Preparing build scripts

Scripts which do not set data shared between tasks, like script variables,
global variables, etc. are ready for persistent builds unless they deal with
something changing between stopping and resuming.

Scripts which deal only with script scope variables set by tasks and used by
other tasks can make these variables persistent simply by declaring them as
script parameters, even if they are not actually used as parameters. Script
parameters are saved and restored by the engine.

If the above is not enough then a script should define blocks `Export-Build`
and `Import-Build` for maintaining persistence of build states between tasks.

The block defined by `Export-Build` is called before each task. It outputs data
exported to a checkpoint file. The block defined by `Import-Build` is called
once on resuming. Its single argument is the data imported from a checkpoint
file. It is called in the script scope, so that for restoring script scope
variables it does not have to use the prefix `script`.

For example, a script uses two variables `$Version` and `$Archive` which are
calculated by the task *SetVariables*:

```powershell
    # It is a good idea to declare them always, for Set-StrictMode or to hide
    # existing in parent scopes and avoid export/import of irrelevant data

    $Version = $null
    $Archive = $null

    task SetVariables {
        $script:Version = ...
        $script:Archive = ...
    }
```

Other tasks reference this task and use these variables assuming they are set.
If a persistent build is interrupted after *SetVariables* then on resuming the
build the variables will not be set for those tasks. `Export-Build` and
`Import-Build` solve this problem:

```powershell
    Export-Build {
        $Version
        $Archive
    }

    Import-Build {
        $Version, $Archive = $args[0]
    }
```

As mentioned before, in this particular case it is possible and perhaps better
to make `$Version` and `$Archive` persistent by declaring them as parameters:

```powershell
    param(
        # true used parameters
        $Platform,
        ...
        # just for persistence
        $Version,
        $Archive
    )
```

This is it, if there is nothing else to persist then custom export and import
are not needed, persistence of parameters is performed by the engine.

---
### Caution

- Think carefully of what the persistent build state is.
- Some data are not suitable for persistence in clixml files.
- Changes in stopped build scripts may cause incorrect resuming.
- Checkpoint files must not be used with different engine versions.

---
