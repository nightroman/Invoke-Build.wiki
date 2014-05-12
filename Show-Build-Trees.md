
The script *Show-BuildTree.ps1* which is included in the package visualizes
specified build task trees as indented text with brief task details.

**Example**

This command invoked for the build script of this project

    Show-BuildTree NuGet

shows the following task tree with brief details

    NuGet (PushNuGet) - Make the NuGet package.
        Version (NuGet, PushRelease, Zip) - Set $script:Version.
            {}
        Package (NuGet, Zip) - Make the package directory z\tools for NuGet.
            ConvertMarkdown (Package)
                {}
            Help (., Package) - Build the PowerShell help file.
                {}
            UpdateScript (Package, Test) - Copy scripts and help from working location to the project.
                {}
            GitStatus (Package) - Warn about not empty git status if .git exists.
                {}
            {}
        {}

---
