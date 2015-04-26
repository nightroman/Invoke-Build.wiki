
[Show-BuildGraph.ps1]: https://github.com/nightroman/Invoke-Build/blob/master/Show-BuildGraph.ps1

The script *[Show-BuildGraph.ps1]* visualizes build script task dependencies
using *dot.exe*, the tool from [Graphviz](http://graphviz.org).

For example, here is the build task graph created for the build script of this
project. Note that tasks with own code are shown as boxes, tasks that simply
trigger other tasks are shown as ovals.

![Invoke-Build](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphThis.png)

This example ([Mdbc's build script](https://github.com/nightroman/Mdbc/blob/master/.build.ps1))
shows some more features provided by *Show-BuildGraph.ps1*:

- Task call numbers can be shown.
- Call edges can go from top to bottom.
- Safe references are shown as dotted edges.

![Mdbc](https://raw.githubusercontent.com/wiki/nightroman/Invoke-Build/images/BuildGraphMdbc.png)

---
