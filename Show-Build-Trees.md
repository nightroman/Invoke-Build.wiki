
The script *Show-BuildTree.ps1* which is included in the package visualizes
specified build task trees as indented text with optional code comments.

---

Example. The command

    Show-BuildTree Package

shows the task tree:

    Package (NuGet, PackageTest)
        ConvertMarkdown (Package)
            {}
        Help (., Package)
            {}
        UpdateScript (Package, Test)
            {}
        GitStatus (Package)
            {}
        {}

---

Example. The command

    Show-BuildTree Package -Comment

also shows the tree and includes task comments:

    # Make the package directory z\tools for NuGet.
    Package (NuGet, PackageTest)
        <#
        Task: Convert markdown files to HTML files (using MarkdownDeep).
        Requires:
        * MarkdownDeep.dll and its environment variable $env:MarkdownDeep
            * NuGet install MarkdownDeep.NET
            * https://github.com/toptensoftware/MarkdownDeep
        Inputs: Markdown files in the current location.
        Outputs: *.htm files with same base names as input.
        #>
        ConvertMarkdown (Package)
            {}
        # Build the PowerShell help file in the working directory.
        Help (., Package)
            {}
        # Copy scripts and help from working location to the project.
        # Fail if the project files are newer, to be resolved manually.
        UpdateScript (Package, Test)
            {}
        # Warn about not empty git status if .git exists.
        GitStatus (Package)
            {}
        {}

---
