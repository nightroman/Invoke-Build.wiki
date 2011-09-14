
Invoke-Build invokes the build script specified by the `BuildFile` parameter.
The script does whatever is coded there but the goal is to add at least one
build task (`task`) and optionally set script variables to be used by tasks.

Then Invoke-Build invokes the tasks and their jobs as follows:

1) Tasks specified by the `BuildTask` parameter are invoked. If no tasks are
specified: if the "." task exists then it is invoked, otherwise the first added
task is invoked.

2) The `If` condition of the task is evaluated. If it is present and evaluates
to false, the task is not invoked and has no further affect on the build unless
the task is called again later and the `If` condition evaluates to true.

3.1) Task jobs specified by the `Jobs` parameter are invoked. The job list
contains the jobs defined by this task and may contain references to tasks
which have added themselves by the `Before` and `After` parameters.

3.2) Before the first *script* job is invoked, the `Inputs` and `Outputs`
parameters are evaluated and compared. If they are not specified or outputs are
out-of-date with respect to the corresponding inputs, then the script jobs are
invoked. Otherwise (all outputs are up-to-date), the script jobs are ignored
but the referenced tasks, if any, are still invoked.

As soon as a task gets invoked and completes or fails, its contribution to the
current build is over, the task itself and its parts are not invoked again.

If a task fails (throws an exception or writes a terminating error) then the
entire build fails unless the task is referenced as protected (`@{Task = 1}`)
by the calling task and all other tasks that have a chance to be invoked.
