
Invoke-Build invokes the build script specified by the parameter `Script` with
the current location set to the script directory. The script does whatever is
coded there but the goal is to define parameters, set script variables, and add
at least one build task (`task`). Note: if the script does anything else then
it makes sense to check for the build variable `$WhatIf` and skip some jobs if
its value is true.

Then Invoke-Build invokes the tasks and their jobs as follows:

1) Tasks specified by the parameter `Task` are invoked. If the parameter is not
specified: if the `.` task exists then it is invoked, otherwise the first added
task is invoked.

2) The task parameter `If` is evaluated. If it exists and evaluates to false,
the task is not invoked and has no further affect on the build unless it is
called again later and `If` evaluates to true that time.

3) The task jobs are invoked. The jobs are the original jobs defined by the
parameter `Jobs` and task references added by other tasks using `Before` and
`After`. `Before` tasks are inserted before the first script job. `After` tasks
are inserted after the last script job. If a task has no own script jobs then
extra tasks are added to the end.

4) Before the first script job is invoked, if any, the parameters `Inputs` and
`Outputs` are evaluated and compared. If they are not specified or outputs are
out-of-date then the script jobs get invoked. Otherwise the script jobs are
ignored, only referenced task jobs are invoked.

Before any task script is invoked (`If`, `Inputs`, `Outputs`, and `Jobs`), the
current location is set to the build script directory. Scripts may change it
and they do not have to care of restoring it.

As soon as a task gets invoked and completes or fails, its contribution to the
current build is over, the task itself and its parts are not invoked again.

If a task throws an exception or writes a terminating error then the entire
build fails unless the task is referenced as protected (`@{Task = 1}`) by the
calling task and all other tasks having a chance to be invoked in this build.
