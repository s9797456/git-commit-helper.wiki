# Commit Helper

Commit Helper turns the changes checked in your commit panel into a ready-to-commit message: a subject line plus a feature-level body.

It is built around a simple principle: **deterministic local grouping first; optional LLM wording second.** If the model is unavailable, the plugin falls back to a local grouping result instead of failing.

## Why Commit Helper

- **Local first** — collects the checked diff, groups related files and renders a message even without network access.
- **Optional LLM** — OpenAI-compatible, Anthropic, Gemini or local-only mode.
- **Developer-facing output** — feature-level descriptions instead of per-file or per-class lists.
- **Explicit actions** — normal generation only writes the commit message box; smart-split apply commits one selected group; push uses IntelliJ's native VCS Push page.
- **Privacy by default** — API keys live in the IDE credential store; no telemetry.

## Install

### IntelliJ Platform (2024.1+)

- [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/34303-commit-helper)
- Or install the signed ZIP from the [latest GitHub release](https://github.com/s9797456/git-commit-helper/releases/latest).

### VS Code

Install the VSIX from the [0.3.0 GitHub release](https://github.com/s9797456/git-commit-helper/releases/tag/v0.3.0) asset `commit-helper-0.1.0.vsix`.

> VS Code Marketplace publication is not yet available; the VSIX is the current install path.

## Quick start

1. Open **Settings | Tools | Commit Helper** (IntelliJ) or **Commit Helper** settings (VS Code).
2. Select a language and provider, then set the API key.
3. Check the files in the commit panel.
4. Run **Generate Commit Message**, or **Suggest Commit Split** for a multi-commit change set.
5. Review the message, edit it if needed, then commit or use the IDE's Push page.

## Documentation

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Smart Commit Split](Smart-Commit-Split)
- [Developer Summary](Developer-Summary)
- [Privacy and Security](Privacy-and-Security)
- [Troubleshooting](Troubleshooting)
- [Build and Release](Build-and-Release)
- [Release History](Release-History)
- [FAQ](FAQ)

## Current release

**0.3.0** adds file-level smart commit splitting, a prompt-profile-aware split suggestion, native HEAD/working-tree file preview, file status colors and IntelliJ native Push.

See [Release History](Release-History) for details.

## License

Apache-2.0. Source: [s9797456/git-commit-helper](https://github.com/s9797456/git-commit-helper).
