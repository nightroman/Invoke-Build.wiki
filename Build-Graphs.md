
The script *Show-BuildGraph.ps1* which is included in the package visualizes
build script task dependencies using *dot*, the tool from
[Graphviz](http://graphviz.org/).

For example, here is the build task graph created for the build script of this
project. Note that tasks with own code are shown as boxes, tasks that simply
trigger other tasks are shown as ovals.

![picture](https://github.com/downloads/nightroman/Invoke-Build/BuildGraphThis.png)

This example ([Mdbc's build script](https://github.com/nightroman/Mdbc/blob/master/.build.ps1))
shows some more features provided by *Show-BuildGraph.ps1*:

- Task call numbers can be shown.
- Call edges can go from top to bottom.
- Protected calls are shown as dotted edges.

![picture](https://github.com/downloads/nightroman/Invoke-Build/BuildGraphMdbc.png)

Such pictures are useful for build analysis, troubleshooting, refactoring, and
etc. For instance, it is easy to see that the *Pack* task and its related tasks
can be safely moved altogether to a separate build script in the second example
without changing its logic and duplicating code. In the first example this is
presumably not the case.
