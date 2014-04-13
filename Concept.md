
Why are these build scripts? Why not just use normal scripts with functions
instead of scripts with tasks? This is a fair question, this is possible, and
in many cases this is the right choice. But in some scenarios scripts with
tasks are easier to compose and use due to special conventions and features.

---
### Typical scenarios for build scripts

There is a group of files in a directory and a series of repetitive operations
on these files. Such a directory is often called "project". The operations
should be automated and easily invoked one by one, by sets, or altogether.

This is a typical scenario where a build script with tasks may have advantages
over a normal script with functions, especially if its location is the project
directory.

---
### The current location is known

The current location is always set to `$BuildRoot`, the directory of a build
script being invoked, normally the project directory. This is done before
invoking any code: the script itself, tasks, conditions, events, inputs,
outputs, etc.

Thanks to this convention, tasks dealing with particular project files always
know how to access them, simply by their relative paths. External scripts in
the same project are also invoked easily by relative paths. Tasks can change
the current location and do not have to care of restoring it for other tasks.

This is not the case for normal scripts. The location of files has to be set
current manually or specified by a parameter or calculated. Invocation of
external scripts by relative paths also needs some coding. If a function
changes the current location then it may have to restore it for others.

---
### Tasks may have complex relations

Tasks may refer to other tasks to be invoked as well. Task relations allow easy
composition of complex task trees. The trees can be visualized with tools like
*Show-BuildGraph.ps1*.

A caller of the build script does not have to know all the relations. It just
specifies the root tasks to be invoked, their task trees will be built and
invoked by the engine automatically.

This is not the case for a set of functions in a normal script. All required
functions have to be known to a caller and invoked explicitly in a correct
order. This may be easy with a few functions but it is difficult and error
prone in complex scenarios with many related operations.

Of course, some functions may call other functions themselves, relations are
also possible, and a caller does not have to specify functions to be invoked
anyway. But...

---
### Tasks are invoked just once

A task may be referenced many times by other tasks in the task trees being
built. But as soon as it is invoked, it is never invoked again in the same
build.

This is not the case with functions which call other functions themselves.
Without extra coding any function works every time when it is invoked by the
others. This may be a problem difficult to ignore for expensive functions in
the first place. And some multiple calls should be avoided for other reasons.

---
### Default error action is Stop

The default PowerShell error action is *Continue*, so that not terminating
errors do not stop the command and the script. This is rather useful in
interactive mode when errors are analysed before typing next commands.

But in scripts *Continue* seems to be too dangerous. It is too easy to miss
errors that should have actually stopped the script. That is why the build
engine sets the default error action to *Stop*, for safety and certainty.

A build script may change it. But at least it knows that its default error
action is always *Stop*. It seems to be reasonable to keep it and specify
relaxed error action for particular commands, when really needed.

This is not the case for normal PowerShell scripts. The default error action is
unknown, it depends on a caller. Thus, carefully written normal scripts should
take care of this themselves if the default error action matters.

---
### Handy features and tools

Invocation of build scripts comes with simple and yet useful logging, with
colors in a console, task duration measurement, processing of failures with
shown error messages and the task stack. Warnings are collected and shown
separately after a build.

Incremental tasks provide effective ways to process files with out of date
output files and skip files with up to date output.

The build engine exposes a few tools which are pure helpers. Build scripts do
not have to use them. But they may relay on their presence and use them when
needed in order to avoid some tedious coding.

* **use** - helps to create aliases to often used external tools
* **exec** - invokes an application and checks its exit code
* **assert** - tests a condition and fails if it is not true
* **property** - gets a variable or an environment variable

---
