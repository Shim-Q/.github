<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shim-Q/.github/main/profile/logo-dark.svg">
  <img alt="Shim-Q" src="https://raw.githubusercontent.com/Shim-Q/.github/main/profile/logo-light.svg" width="200">
</picture>

A ready-made workspace for teams that build Azure infrastructure with PowerShell, Bicep and Azure Pipelines. Every developer gets the same folder layout, the same editor settings and the same code validation, set up with one command.

## The workspace stack

| Repository | What it is |
| --- | --- |
| [workspace-base](https://github.com/Shim-Q/workspace-base) | The starting point. A template repository with the VS Code settings and the setup script that clones the other repositories, builds the shared modules and loads them in every PowerShell session. |
| [code-validation](https://github.com/Shim-Q/code-validation) | The coding guidelines for PowerShell, Bicep and Azure Pipelines, and the validation that enforces them: PSScriptAnalyzer settings, custom rules and Pester tests. |
| [pwsh-modules](https://github.com/Shim-Q/pwsh-modules) | The shared PowerShell modules of the team, with the build that turns their source into ready-to-load modules. |

## Getting started

1. Create a new repository from the [workspace-base](https://github.com/Shim-Q/workspace-base) template.
2. Clone it and follow its README to run the first setup.
3. List your own repositories in `.vscode/repositories.json` and they are cloned next to the others.

All repositories are licensed under the Apache License 2.0. You may use, change and sell the code, as long as you include the license and the credit to Edwin Goedhart (Shim-Q) when you pass it on.
