
[Show-BuildDgml.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildDgml.ps1
[Show-BuildGraph.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildGraph.ps1
[Show-BuildMermaid.ps1]: https://github.com/nightroman/Invoke-Build/blob/main/Show-BuildMermaid.ps1

Build task graphs can be visualized by the following scripts

- *[Show-BuildGraph.ps1]* generates and shows HTML, SVG, PNG, PDF, ... using [Viz.js](https://github.com/mdaines/viz.js) or [Graphviz](http://graphviz.org)
- *[Show-BuildMermaid.ps1]* generates and shows HTML using [Mermaid](https://mermaid.js.org)
- *[Show-BuildDgml.ps1]* generates DGML and opens it in Visual Studio (Visual Studio features: Individual components / Code tools / DGML editor).

See scripts help comments for the details and available customizations.

`Show-BuildGraph` is available at the [PSGallery](https://www.powershellgallery.com/packages/Show-BuildGraph) and may be installed and updated as

```powershell
Install-Script Show-BuildGraph
Update-Script Show-BuildGraph
```

These commands use web resources by default and may be used right away

```powershell
Show-BuildGraph
Show-BuildMermaid
```

SVG images for this page are created using Graphviz dot, e.g. by the command below.
Tooltips, e.g. task synopses, are not shown here but available for other renderers.

```powershell
Show-BuildGraph -Dot -Output MyBuildScript.svg
```

***
### Invoke-Build

Here is the task graph created for the build script of this project. Tasks with
own code are shown as boxes, tasks that simply trigger other tasks are shown as
ovals.

```powershell
Show-BuildGraph
```

![Invoke-Build](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/IB.svg)

***
### Mdbc

This example ([Mdbc's build script](https://github.com/nightroman/Mdbc/blob/master/.build.ps1))
shows some more features

- Task call numbers can be shown.
- Call edges can go from top to bottom.
- Safe references are shown as dotted edges.

```powershell
Show-BuildGraph -Number -Code ""
```

![Mdbc](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/Mdbc.svg)

***
### Pode

This example shows some more complex graph of [pode.build.ps1](https://github.com/Badgerati/Pode/blob/develop/pode.build.ps1)

![Pode](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/Pode.svg)

***
### FarNet

<!--Sync Build-Scripts-in-Projects.md-->
- [ReleaseFarNet.build.ps1](https://github.com/nightroman/FarNet/blob/main/Zoo/ReleaseFarNet.build.ps1)
    - `DC::` [Docs.build.ps1](https://github.com/nightroman/FarNet/blob/main/Docs/Docs.build.ps1)
    - `GH::` [Code.build.ps1](https://github.com/nightroman/FarNet/blob/main/Code.build.ps1)
        - `PS::` [PowerShellFar.build.ps1](https://github.com/nightroman/FarNet/blob/main/PowerShellFar/PowerShellFar.build.ps1)
        - `FN::` [FarNet.build.ps1](https://github.com/nightroman/FarNet/blob/main/FarNet/FarNet.build.ps1)
            - `FA::` [FarNetApi.build.ps1](https://github.com/nightroman/FarNet/blob/main/FarNet/FarNet/FarNetApi.build.ps1)
            - `FM::` [FarNetMan.build.ps1](https://github.com/nightroman/FarNet/blob/main/FarNet/FarNetMan/FarNetMan.build.ps1)

![FarNet](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/FarNet.svg)

***
