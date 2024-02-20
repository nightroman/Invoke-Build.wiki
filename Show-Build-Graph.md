
[Show-BuildDgml.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildDgml.ps1
[Show-BuildGraph.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildGraph.ps1
[Show-BuildMermaid.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildMermaid.ps1

Build task graphs can be visualized by the following scripts

- *[Show-BuildGraph.ps1]* generates and shows PDF or images using *dot.exe* of
  [Graphviz](http://graphviz.org) or HTML using
  [viz.js](https://github.com/mdaines/viz.js).
- *[Show-BuildMermaid.ps1]* generates and shows HTML using
  [Mermaid](https://mermaid.js.org).
- *[Show-BuildDgml.ps1]* generates DGML and opens it in Visual Studio (see
  Visual Studio features: Individual components / Code tools / DGML editor).

These commands use web resources and may be used right away:

```powershell
Show-BuildGraph.ps1 -JS *
Show-BuildMermaid.ps1
```

Others have some local requirements, see script help or comments.

Here is the task graph created for the build script of this project. Note that
tasks with own code are shown as boxes, tasks that simply trigger other tasks
are shown as ovals.

![Invoke-Build](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphThis.png)

This example ([Mdbc's build script](https://github.com/nightroman/Mdbc/blob/master/.build.ps1))
shows some more features:

- Task call numbers can be shown.
- Call edges can go from top to bottom.
- Safe references are shown as dotted edges.

![Mdbc](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphMdbc.png)
