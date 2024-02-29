
[Show-BuildDgml.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildDgml.ps1
[Show-BuildGraph.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildGraph.ps1
[Show-BuildMermaid.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildMermaid.ps1

Build task graphs can be visualized by the following scripts

- *[Show-BuildGraph.ps1]* generates and shows HTML, PDF or images using [Viz.js](https://github.com/mdaines/viz.js) or [Graphviz](http://graphviz.org)
- *[Show-BuildMermaid.ps1]* generates and shows HTML using [Mermaid](https://mermaid.js.org)
- *[Show-BuildDgml.ps1]* generates DGML and opens it in Visual Studio (Visual Studio features: Individual components / Code tools / DGML editor).

See scripts help comments for the details and available customizations.

These commands use web resources by default and may be used right away

```powershell
Show-BuildGraph.ps1
Show-BuildMermaid.ps1
```

Here is the task graph created for the build script of this project. Tasks with
own code are shown as boxes, tasks that simply trigger other tasks are shown as
ovals.

```powershell
Show-BuildGraph.ps1
```

![Invoke-Build](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphThis.svg)

This example ([Mdbc's build script](https://github.com/nightroman/Mdbc/blob/master/.build.ps1))
shows some more features

- Task call numbers can be shown.
- Call edges can go from top to bottom.
- Safe references are shown as dotted edges.

```powershell
Show-BuildGraph.ps1 -Number -Code ""
```

![Mdbc](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphMdbc.svg)

SVG images for this page were created using Graphviz dot by commands like

```powershell
Show-BuildGraph.ps1 -Dot -Output MyBuild.svg
```
