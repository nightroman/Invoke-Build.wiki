
Incremental tasks are used in order to improve build performance by skipping
jobs which output files are created or updated after the last modification of
the corresponding input files.

Tasks with one-to-one correspondence between input and output files are called
*partial incremental* and they normally use the build pattern described in
[here](https://github.com/nightroman/Invoke-Build/wiki/Partial-Incremental-Tasks).
A typical example of a partial incremental task is conversion of files from one
format into another.

The other incremental tasks do not have one-to-one input-output correspondence
but they still have input files to be converted into one or more output files.
For example input is a set of *.cs* files and the output is an assembly file
(*.dll* or *.exe*) built from input.

Here is an incremental task template:

    task Name -Incremental @{<inputs> = <outputs>} [-Jobs] {
        ...
    }

It normally defines at least these three pieces: the inputs and outputs
expressions and the script that produces the output files from the input.

## The Inputs

It is a list of input file items or paths or a script block which gets them.
For example, for all *.cs* files in the build directory it can be:

    -Incremental @{ (Get-Item *.cs) = ... }

or almost the same with a script block:

    -Incremental @{ {Get-Item *.cs} = ... }

The main difference between the first and the second is that the first input is
evaluated on task creation (always) and the second only on task invocation. If
a task is not always invoked then the second form may improve performance. But
the first form catches potential issues earlier, before any task is invoked.

A fixed list of known absolute or relative file paths will do as well:

    -Incremental @{ @('Class.cs', 'AssemblyInfo.cs') = ... }

The inputs are finally resolved by the engine into the full paths represented
by the automatic variable `$Inputs`. All input files must exist, otherwise the
task fails.

## The Outputs

It is a list of output file paths or a script block which gets them. A single
file path is allowed, too. Empty output is not allowed.

If any of output items is missing then the task scripts are invoked. Otherwise
the engine compares timestamps. If the minimum of outputs is less than the
maximum of inputs then the task scripts are invoked.

    -Incremental @{ ... = 'Library.dll' }

## The Script

The script builds the output files from the input files. There are two helper
automatic variables defined: the `$Inputs` (array of resolved full input paths)
and the `$Outputs` (exactly as it was defined or returned by a script block).
Scripts can but do not have to use them, like in this example:

    {
        exec { csc /optimize /target:library /out:Library.dll *.cs }
    }

## Full Example

Here is the build script with an incremental task combined from the pieces above:

    # Use the compiler from the current .NET framework
    use $null csc

    # Build the Library.dll if it is missing or out-of-date.
    task Build -Incremental @{{ Get-Item *.cs } = 'Library.dll'} {
        exec { csc /optimize /target:library /out:Library.dll *.cs }
    }

## More Examples

The script [PowerShellFar.build.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/PowerShellFar.build.ps1)
contains two incremental tasks *BuildFarMacroHelp* and *BuildPowerShellFarHelp*.
They build PowerShell help files (XML) only when they are out-of-date with
respect to their sources.
