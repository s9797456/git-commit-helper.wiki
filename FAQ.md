# FAQ

### Does Commit Helper upload my whole repository?

No. It collects the changes checked in the commit panel, filters noise files and applies the configured character budget.

### Does it commit automatically?

Normal **Generate Commit Message** only writes the commit message box. **Suggest Commit Split → Apply this group** commits that selected group.

### Does it push automatically?

No. **Push** opens IntelliJ's native VCS Push page; you choose remote, branch and tag options there.

### Can I use it offline?

Yes. **Local only** mode produces deterministic grouping without network access. LLM wording requires a provider.

### Which providers are supported?

OpenAI-compatible, Anthropic, Gemini and local-only mode.

### Can the model see my API key?

The key is sent only in the provider request header/Auth mechanism. It is never written to settings or logs.

### Why does the split plan have one group?

The model determined the changes are one cohesive capability. You can still apply that group.

### Can I split one file into multiple commits?

Not in 0.3.0. Smart split is file-level. A file is assigned to one group.

### Where are VS Code builds published?

The VSIX is attached to GitHub Releases. VS Code Marketplace publication needs a registered publisher and access token.

