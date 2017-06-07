
Invoke-Build features can be imported to the current scope by dot-sourcing

    . Invoke-Build [<root>]

This command does not make sense in build scripts but it can be useful in a
console or in normal scripts.

In an interactive PowerShell console this command is normally invoked in order
to import build commands for getting help. For example

    PS> . Invoke-Build
    PS> help task -full
    PS> Get-Command *-Build* -Type Function
    PS> ...

Dot-sourcing is also designed for use in normal scripts. When Invoke-Build is
dot-sourced in a script it makes a task-like environment. Namely, it

- sets `$ErrorActionPreference` to *Stop*
- sets `$BuildFile` to the invoked script path
- sets `$BuildRoot` to the script directory or `<root>`
- sets the current PowerShell location to `$BuildRoot`
- imports utility commands
    - `assert`
    - `equals`
    - `exec`
    - `property`
    - `requires`
    - `use`
    - `Write-Build`

Other build commands (`task`, `job`, `error`, etc.) are available only for
getting help, they are designed for build scripts, not normal scripts.

Invoke-Build dot-sourcing may simplify development of normal scripts, including
temporary utilities or a task-to-be code. Dot-sourcing makes it easier to move
pieces of code between build scripts and normal scripts.

**Avoid variable conflict**

On dot-sourcing Invoke-Build parameters become variables in the current scope
and override existing variables with the same names. Therefore such variables
should not be created before dot-sourcing. They may be created or used after
dot-sourcing. Invoke-Build removes its parameters in order to avoid pollution
of the current scope and hiding of parent scope variables with the same names.

---
