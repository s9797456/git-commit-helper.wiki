# Configuration

## IntelliJ settings

**Settings | Tools | Commit Helper** has five tabs:

| Tab | Purpose |
|---|---|
| General | Action visibility, language, Skip CI, diff limits, behavior |
| LLM | Provider, Base URL, model, API key, timeout, token budget |
| Commit Content | Prompt profiles, commit templates, commit types |
| Project defaults | Per-project prompt/template selection |
| Guide | Setup walkthrough, placeholders, live self-check |

### Provider settings

- **OpenAI-compatible**: Base URL usually ends with `/v1`; model is provider-specific.
- **Anthropic**: Base URL `https://api.anthropic.com`.
- **Gemini**: Base URL `https://generativelanguage.googleapis.com`.
- **Local only**: no network; deterministic grouping only.

API keys are stored through the IDE credential store, not in `commit-helper.xml`.

### Prompt profile and template

A prompt profile controls what the model is asked to write. A commit template controls how the model answer is rendered.

- Format template placeholders: `{subject}`, `{items}`, `{issue}`, `{skeleton}`.
- Item line placeholders: `{type}`, `{scope}`, `{scopeRaw}`, `{text}`.
- Prompt placeholders: `{language}`, `{format}`, `{skeleton}`, `{diff}`, `{fileList}`, `{types}`, `{extraContext}`.

If a custom prompt omits `{diff}` or `{fileList}`, the plugin appends the checked file list and diff automatically.

### Project defaults

The fourth tab stores only the selected prompt and template IDs in `.idea/commit-helper.xml`. Empty means inherit the global default. Project selection wins over global selection.

## VS Code settings

Search for **Commit Helper** in Settings. Important keys:

- `commitHelper.provider`, `baseUrl`, `model`
- `commitHelper.language`, `scope`
- `commitHelper.confirmBeforeSending`, `includeDiff`
- `commitHelper.formatTemplate`, `itemLine`, `promptTemplate`
- `commitHelper.maxDiffChars`, `maxTokens`, `timeoutSeconds`

The API key is stored in VS Code SecretStorage.

## Output language

`Auto` detects Japanese, Korean, Chinese or English from recent commit subjects. A fixed language overrides detection. The four built-in UI languages are English, Chinese, Japanese and Korean.

