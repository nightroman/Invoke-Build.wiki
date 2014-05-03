
This page could be also called "Not so frequently asked questions".

---
### Minimalistic output

Invoke-Build, in spite of the name, is not necessarily for building something.
In fact, it introduces task based programming in PowerShell and scripts with
tasks are often easier to compose and use than traditional scripts with
functions, see [[Concepts]].

In many cases it is more important to see individual tasks output clearly than
verbose details from the engine and the whole build summary. Thus, the engine
outputs just a little: task names, durations, and one line summary.

Custom event functions `Enter-*` and `Exit-*` can be used in order to add more
details to the output.

---
### Why is it a script?

Why is the command `Invoke-Build` implemented as a script, i.e. not a function
of a script module or library?

The main reason which overweights all disadvantages is that a script has its
own scope with the name "script" which can be referenced in variable names
using the prefix, i.e. "$script:variable". As a result, tasks may maintain
their common data in a very natural way, as script scope variables.

Yet another reason is that the script can be called directly without loading a
module or dot-sourcing a script library. Yes, in PowerShell v3.0+ loading of a
module is not always needed but PowerShell v2.0 may be still in use and
auto-loading of modules may be disabled for some reasons.

There are minor acknowledged disadvantages of this approach. One of them is not
the best possible performance on multiple calls. The script is parsed on every
call, a function would be parsed once on loading. But the cost is small.
Besides, invoked build scripts are parsed on every call anyway.

Another disadvantage (vs. being a module function) is inability to have service
functions not exposed to user code. The work around this is use of weird names,
see below. Thus, in fact this is not really a big issue in practice.

---
### Continue on error

Tasks do not have an option like "continue on error". This is by design, a task
cannot judge itself if its failure is fatal for a build or not. It is a caller
of a task decides, i.e. another task, and such an option is provided.

Example. A task *Help* which makes help files is referenced by two other tasks:

    task Help {<make help files>}

    task Package ..., Help, {<make a package>}

    task Test ..., (job Help -Safe), {<invoke tests>}

The task *Package* is supposed to fail if help files are not created for some
reasons, that is if *Help* fails. So *Package* references *Help* normally.

The task *Test* is not supposed to fail if help files are not created, tests
should be invoked anyway. That is why *Test* uses a safe reference to *Help*.

---
### Weird internal names

Invoke-Build uses internal functions and variables. Even being declared private
some of them are exposed to various code defined in build scripts because such
a code is sometimes invoked in the current scope, the same scope where internal
names are used. In order to minimize chances of conflicts weird internal names
starting with `*` are used.

---
### Removed parameters

Why do some commands like *Invoke-Build* and *Invoke-BuildExec* copy their
parameters to private variables and remove parameter variables after that?

This is done in order to hide the engine presence from a user code as much as
possible, as if this code is invoked directly in PowerShell, not by the engine.

Not removed parameters of *Invoke-Build* and other build functions would be
exposed to a user code with adverse effects.

For example the parameter *Checkpoint* would hide a parent scope variable
*Checkpoint* which is supposed to be used in a build script.

Or a user task may use its own local variable *Checkpoint*. If by mistake or
not it is used uninitialised then the value of not removed parameter
*Checkpoint* would be used unintentionally.

---
