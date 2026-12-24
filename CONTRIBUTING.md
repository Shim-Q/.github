# Contributing

Thank you for helping to improve the Shim-Q workspace. This guide applies to every Shim-Q repository.

## Set up

Set up the workspace as described in the README of [workspace-base](https://github.com/Shim-Q/workspace-base). It clones the
repositories, builds the shared modules and gives you the same editor settings and code validation as everybody else.

## Make a change

1. For a larger change, open an issue first, so we can agree on the approach before you start.
2. Create a branch from `main` with a short name, for example `fix-module-build`.
3. Follow the coding guidelines in [code-validation/docs](https://github.com/Shim-Q/code-validation/tree/main/docs).
4. Run the code validation before you push, for example `Invoke-WorkspaceValidation -Path <repository folder>`. Your change must
   pass it.
5. Add one line under **Unreleased** in `CHANGELOG.md` that says what changed.

## Open a pull request

- Open the pull request against `main` and describe what changed and why.
- Add one label, so the change lands in the right section of the release notes:

  | Label | Use for |
  | --- | --- |
  | `breaking` | A change that breaks existing setups |
  | `enhancement` | Something new |
  | `bug` | A fix |
  | `skip-changelog` | A change that does not belong in the release notes |

- A maintainer reviews the pull request. When it is approved, it is squash merged and the branch is deleted.

## License

By contributing, you agree that your contribution is licensed under the Apache License 2.0 of the repository.
Start a new script with the same copyright lines as the existing scripts.
