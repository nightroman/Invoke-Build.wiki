
The following variable names are reserved by the build engine: `$WhatIf`,
`$BuildRoot`, `$BuildFile`, `$BuildTask`, and variables `${*...}`. Scripts
should not create such variables (including script parameters) and should not
change existing, except `$BuildRoot` in some special cases.

The special variable `$_` can be defined by the engine and visible. Scripts and
tasks can use it as their own, that is assign at first and then use. They must
not make any assumptions about its incoming value unless it is a special case.

---
### $WhatIf

It is the parameter `WhatIf` of *Invoke-Build.ps1*. It can designed for
scripts, not tasks, tasks are not supposed to be invoked when it is true.

`$WhatIf` is true in the following cases:

* The switch *WhatIf* is present on Invoke-Build invocation;
* Invoke-Build is invoked with the special task *?* (show/get tasks).

---
### $BuildRoot

By default it is the full path of the build script directory. Build scripts are
allowed to alter it in special cases, for example:

* It is not suitable to keep a build script in a directory where it works.
* A build script is designed to work for several or variable directories.

Example:

    param(
        # Custom build root. Let it still be $BuildRoot by default.
        $WorkingDirectory = $BuildRoot
    )

    # Alter the build root. Make sure it is the resolved provider path.
    $BuildRoot = Convert-Path (Resolve-Path -LiteralPath $WorkingDirectory)

    task ... # It is called with the current location set to the altered root

---
### $BuildFile

It is the full path of the build script. It can be used for reading.

---
### $BuildTask

It is the list of initial tasks being invoked. Normally it is the value of the
parameter *Task* of *Invoke-Build.ps1*. It can be used for reading.

---
### Variables and functions `*...`

Function and variable names starting with `*` are reserved for the engine. For
technical reasons they cannot be completely hidden from scripts. Scripts should
not use functions and variables with such names. It is unlikely that they ever
do this but this is possible and should be avoided.

---
