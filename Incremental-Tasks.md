
Incremental tasks are used in order to improve build performance by skipping
jobs which output files are created or updated after the last modification of
corresponding input files.

Tasks with one-to-one correspondence between input and output files are called
*partial incremental* and they normally use the build pattern described in
[here](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks).
A typical example of a partial incremental task is conversion of a set of files
from one format into another using a tool which processes one file at a time.

The other incremental tasks do not have one-to-one input/output correspondence
but they still have a set of input files to be converted into one or more
output files. For example input is a set of *.cs* files and the output is an
assembly file (*.dll* or *.exe*) built from input.

Here is an incremental task template:

    task Name -Inputs ... -Outputs ... {
        ...
    }

It normally defines at least these three pieces: the `Inputs`, the `Outputs`,
and the script that produces the output files from the input.

## The *Inputs*

This parameter is a list of input file paths or file system items or a script
block that gets them. For example, for all *.cs* files in the build directory
it can be:

    -Inputs { Get-Item *.cs }

A list of known file paths/names will do as well:

    -Inputs Class.cs, AssemblyInfo.cs

Whatever the `Inputs` returns is finally resolved by the engine into the full
paths to be represented by the automatic variable `$Inputs`. All input files
must exist, otherwise the task fails.

## The *Outputs*

For a full (not partial) incremental task it has to be a single string or a
string list telling what the output paths are. If any output item is missing
the task scripts are invoked. Otherwise the engine compares timestamps. If the
minimum of outputs is less than the maximum of inputs then the task scripts are
invoked.

    -Outputs Library.dll

## The Script

The script builds the output files from the input files. There are two helper
automatic variables defined: the `$Inputs` (array of resolved full input paths)
and the `$Outputs` (exactly the value of the `Outputs` parameter). But scripts
do not have to use them, like in this example:

    {
        exec { csc /optimize /target:library /out:Library.dll *.cs }
    }

## Full Example

Here is the build script with an incremental task combined from the pieces above:

    # Use the compiler from the current .NET framework runtime
    use $null csc

    # Build the Library.dll if it is missing or out-of-date.
    task Build -Inputs { Get-Item *.cs } -Outputs Library.dll {
        exec { csc /optimize /target:library /out:Library.dll *.cs }
    }

## More Examples

The script [PowerShellFar.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/PowerShellFar.build.ps1)
contains two incremental tasks *BuildFarMacroHelp* and *BuildPowerShellFarHelp*.
They build PowerShell help files (XML) only when they are out-of-date with
respect to their sources.
