
Invoke-Build was inspired by the great work of the [psake](https://github.com/psake/psake) team.
Unfortunately psake was not designed to work in all required scenarios and it was not easy to adjust.

As far as another tool was needed anyway, a new tool was born with some new
features, similar features implemented differently, and some features dropped.

[Convert-psake.ps1](https://github.com/nightroman/Invoke-Build/blob/master/Convert-psake.ps1)
converts psake scripts to Invoke-Build. Its comments provide conversion
guidelines for manual conversion or adjustments after automatic.

---
### Engine differences

- Invoke-Build is implemented as a script, not a module function. As a result,
  build scripts may have standard script parameters, variables, functions, and
  aliases, as if they are invoked by PowerShell. In a module this would not be
  possible because the script scope is a module scope, kind of global.

- Invoke-Build supports dynamic parameters coming from a build script being
  invoked. That is, if a script parameters do not conflict with Invoke-Build
  parameters then they are specified directly for Invoke-Build. TabExpansion
  also works for such parameters.

- Invoke-Build maintains its state in its current script scope. When a build
  completes all used data and service functions are gone. Also, environment
  variables, like *Path*, are not changed, even temporarily. In other words,
  nothing is changed in the session unless build scripts cause changes.

- Several build scripts can be invoked in parallel, for example by the utility
  *Invoke-Builds.ps1*. The engine is prepared to work in hosts like *Default
  Host* (new runspaces) or *ServerRemoteHost* (background jobs).

- Invoke-Build supports persistent builds for long running or interactive
  processes with expected interruptions. Such builds may be resumed at a
  stopped task. Not all builds can be persistent though.

- As many other build automation tools, Invoke-Build supports incremental tasks
  with inputs and outputs processed in effective ways.

- Invoke-Build can invoke all tasks (`*`) and all tasks in all `*.test.ps1`
  files (`**`). This is used for step sequences and tests defined as tasks.

- Invoke-Build can return information about defined tasks (e.g. for tasks
  visualization, TabExpansion) and build details for post-build analysis.

- Invoke-Build resolves default tasks and scripts differently. The default task
  is a normal task, either called "." or the first added. The default script is
  a single `*.build.ps1` or `.build.ps1` if there are more. The default script
  is searched in the current location first and then in its parent directories.

- Invoke-Build does not use the concept of a single *Framework* because scripts
  may use tools from several frameworks. Instead, it provides the command `use`
  which helps to create aliases for framework tools.

- `TaskSetup` and `TaskTearDown` are replaced with `Enter-*` and `Exit-*` for
  the build, each task, and each job. Unlike `TaskTearDown`, each `Exit-*` is
  called if its pair `Enter-*` is called, even on failures.

- Invoke-Build allows duplicated tasks, the last added wins. This is debatable
  but MSBuild allows this as well and PowerShell allows function redefinition,
  too. Ability to redefine is more useful than dangerous.

- Configuration files are not used. Custom output of task headers and footers
  is not used, `Enter-Task` and `Exit-Task` may output some data in addition.
  These features may be implemented on requests explaining their value.

- Invoke-Build takes care of hiding its variables from user code. Otherwise
  exposed variables in some cases affect user code unexpectedly.

- Invoke-Build allows definition of new tasks with specific features and new
  parameters, not necessarily designed for build scenarios. E.g. `check` for
  check-lists, `repeat` for schedules, `test` for testing.

---
### Task differences

- New parameters
    - `Inputs`, `Outputs`, and `Partial` are for incremental tasks.
    - `Before` and `After` allow alteration of other tasks.
    - `Data`, `Done`, and `Source` are for extensions.

- Parameters `Depends`, `PreAction`, `Action`, and `PostAction` are replaced
  with `Jobs` (the name is often omitted), the list of references and actions
  in required order. Note that referenced tasks may be specified after actions.

- The parameter `If` is used instead of `PreCondition`. In addition to a script
  block evaluated on task invocation it accepts objects, results of expressions
  evaluated on adding tasks. Such expressions may catch potential issues before
  invoking tasks.

- The `PostCondition` is not used. The similar action is an `assert` in the end
  of a task. It can be added as a separate job, too: `task ... {main code},
  {assert (...)}`.

- The `RequiredVariables` is not used. The command `property` called for each
  variable can be used instead in the beginning of a task code, in a separate
  job if it has to be called before referenced tasks.

- The `ContinueOnError` is not used. A task cannot decide whether or not its
  failure is fatal. It is a caller of the task decides, that is another task,
  and such an option is provided: `task ... (job MayFail -Safe), ...`

- The documentation comment `# Synopsis: ...` is used instead of `Description`.
  It is easier to compose and avoids data irrelevant for a build. Help task *?*
  returns objects, not text. They can be formatted further as required.

- `Alias`, `MaxRetries`, `RetryTriggerErrorPattern` are not used. They may be
  useful but they are not "must have". Keeping things simple is useful as well.
  It is difficult to say what is more important in this case.

---
