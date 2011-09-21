
Partial incremental tasks are used in order to improve build performance in
scenarios with one-to-one correspondence between input and output files. The
build engine checks for output files existence and compares their timestamps
with input timestamps. Finally, only input files with missing or out-of-date
outputs are passed in task scripts. If all outputs are up-to-date then task
scripts are not invoked at all.

Here is a partial incremental task template:

    task Name `
    -Inputs ... `
    -Outputs { process { ... } } `
    {
        process { ... }
    }

It normally defines at least these three pieces: the `Inputs`, the `Outputs`,
and the script with the `process` block.

## The *Inputs*

This parameter is a list of input file paths or file system items or a script
block that gets them. For example, for all markdown files in the build
directory it can be:

    -Inputs { Get-Item *.md, *.markdown }

A list of known file paths/names will do as well:

    -Inputs README.md, 'Release Notes.md'

Whatever the `Inputs` returns is finally resolved by the engine into the full
paths to be passed in the `Outputs` (all of them) and in the task script (some
of them). All input files must exist, otherwise the task fails.

## The *Outputs*

For a partial incremental task it has to be exactly a script block. That is how
the engine distinguish partial incremental tasks and full incremental tasks.

The engine invokes the `Outputs` script block and pipes the full paths obtained
from the `Inputs` to it. The goal of the script is to transform each input path
into its output pair. For example, on converting markdown files to HTML files
it might be:

    -Outputs { process { [System.IO.Path]::ChangeExtension($_, 'htm') } }

Note use of the `process` block. It is called for every input path represented
by the automatic variable `$_` in it. The script processes the current `$_` and
emits the corresponding output path.

A fixed list of known file names will do as well but the task still has to
define it as a script block (otherwise it will not be recognized and processed
as partial incremental):

    -Outputs { 'README.htm', 'Release Notes.htm' }

## The Script

Though it is not mandatory, it is typical for partial incremental task scripts
to have the `process` block. Unlike the `Outputs` block which is called with
full input piped, this block is called only with input paths with missing or
out-of-date output. The current input and output paths are represented by the
automatic variables `$_` and `$$` respectively. The script processes the input
file `$_` and creates/updates the output file `$$`:

    {
        process {
            # convert the file $_ into the file $$
            ...
        }
    }

The script may also have the `begin` and/or `end` blocks called once before and
after the `process` iterations. They can use the automatic variables `$Inputs`
(array of resolved full input paths) and `$Outputs` (exact output of the
`Outputs` script block).

    {
        begin {
            # init: load assemblies, import modules, dot-source scripts, etc.
            ...
        }
        process {
            # convert the file $_ into the file $$
            ...
        }
        end {
            # clean-up
            ...
        }
    }

Note: in PowerShell if a script block is just code with no `begin`, `process`,
and `end` blocks then it is treated as the `end` block. A partial incremental
task can be defined in this way but the code has to deal with entire `$Inputs`
and `$Outputs` instead of `$_` and `$$`.

    {
        # convert all $Inputs files into $Outputs files
        ...
    }


## Examples

The build script of this project
[*.build.ps1*](https://github.com/nightroman/Invoke-Build/blob/master/.build.ps1)
uses the task `ConvertMarkdown` which converts markdown files in the current
location to HTML files (for example, in order to be included into the released
package instead of the original markdown files).

The task script *Markdown.tasks.ps1* is not included into the project. There
are choices:

* [Task script using *MarkdownSharp*](https://gist.github.com/1223828)
* [Task script using *Markdown.pl*](https://gist.github.com/1225405)

*MarkdownSharp* version works fine with UTF8 and Unicode but one has to build
the assembly from the sources ([here](http://code.google.com/p/markdownsharp/)).

*Markdown.pl* ([here](http://daringfireball.net/projects/markdown/))
requires *perl*. Note: *msysgit* includes *perl* but an alias `perl` has to be
defined if it is not in the path.
