
Invoke-Build invokes the build script specified by the `BuildFile` parameter.
The script does whatever is coded there but the goal is to add at least one
build task (`task`) and optionally set script variables to be used by tasks.
Note: if the script does anything else then it makes sense to check for the
`$WhatIf` value and to skip some jobs if it is true.

Then Invoke-Build invokes the tasks and their jobs as follows:

1) Tasks specified by the `BuildTask` parameter are invoked. If no tasks are
specified: if the "." task exists then it is invoked, otherwise the first added
task is invoked.

2) The `If` condition of the task is evaluated. If it is present and evaluates
to false, the task is not invoked and has no further affect on the build unless
the task is called again later and the `If` condition evaluates to true that
time.

3) The task jobs are invoked. The jobs are the original jobs defined by the
`Jobs` parameter and task references added by other tasks by the `Before` and
`After` parameters. `Before` tasks are inserted before the first script job.
`After` tasks are inserted after the last script job. If there is not a script
job then all extra tasks are invoked after the original jobs.

4) Before the first script job is invoked, the `Inputs` and `Outputs` are
evaluated and compared. If they are not specified or outputs are out-of-date
then the script jobs are invoked together with other jobs. Otherwise the script
jobs are ignored, only referenced task jobs are invoked.

As soon as a task gets invoked and completes or fails, its contribution to the
current build is over, the task itself and its parts are not invoked again.

If a task throws an exception or writes a terminating error then the entire
build fails unless the task is referenced as protected (`@{Task = 1}`) by the
calling task and all other tasks having a chance to be invoked in this build.
