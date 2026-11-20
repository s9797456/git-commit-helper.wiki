# Getting Started

## IntelliJ Platform

1. Install **Commit Helper** from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/34303-commit-helper), or install the signed ZIP from [GitHub Releases](https://github.com/s9797456/git-commit-helper/releases).
2. Open a Git project and make sure the **Commit** tool window is available.
3. Open **Settings | Tools | Commit Helper**.
4. Choose the output language and provider.
5. For a remote provider, enter the API key and use **Test connection**.
6. Select the files you want to include in the commit panel.
7. Run **Generate Commit Message** from the commit message toolbar.

The plugin writes only into the commit message box for normal generation. Review the message and commit with the IDE.

## VS Code

1. Download `commit-helper-0.1.0.vsix` from the [0.3.0 release](https://github.com/s9797456/git-commit-helper/releases/tag/v0.3.0).
2. Open **Extensions** → `...` → **Install from VSIX...**.
3. Open **Settings** and search for **Commit Helper**.
4. Run **Commit Helper: Set API Key** from the Command Palette.
5. Use **Commit Helper: Generate Commit Message** from the Command Palette or SCM title menu.

## First useful configuration

| Setting | Recommendation |
|---|---|
| Language | `Auto` follows recent commit messages; choose a fixed language if the repository is mixed |
| Provider | OpenAI-compatible for most gateways; Local only for an offline smoke test |
| Prompt profile | Select **Developer Summary** for feature-level developer output |
| Default template | `{subject}\n\n{items}` with item line `- [{type}]{scope} {text}` |
| Confirm before sending | Keep enabled until you trust the provider |

## Next

- [Configuration](Configuration)
- [Smart Commit Split](Smart-Commit-Split)
- [Troubleshooting](Troubleshooting)

