# Troubleshooting

## Empty commit message after generation

Check:

1. Format template contains `{items}`.
2. The model returned usable items; empty items is retried once.
3. The provider is reachable and the API key is valid.
4. The plugin did not fall back silently; a warning should identify the fallback.

If the result is still empty, run the action again and inspect the **Commit Helper** log entries in `idea.log`.

## Model connection OK but generation fails

Connection tests often use a short prompt. Generation uses the full prompt and diff, so check:

- model output token limit
- request timeout
- provider JSON-mode behavior
- prompt profile that requires a strict JSON envelope

## Smart split apply fails

The message includes Git's error text. Common causes:

- a file path no longer exists
- the repository root differs from the project root
- index lock
- a hook or credential prompt
- unsupported binary/rename state

Use **Suggest Commit Split** again after fixing the repository state.

## Push does not open

Push delegates to the IntelliJ action `Vcs.Push`. Make sure the IDE has a Git repository with a configured remote and that the VCS Push action is available.

## Notifications are missing

Check **Settings | Tools | Commit Helper | General** and the IDE notification settings. Generation failures are reported through the **Commit Helper** notification group.

## Log location

- IntelliJ: `Help | Show Log in Finder/Explorer`.
- VS Code: **View → Output → Commit Helper**.

