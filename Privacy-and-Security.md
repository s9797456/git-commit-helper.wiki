# Privacy and Security

## Data flow

- Only the changes checked in the commit panel are collected.
- The diff is filtered for noise files and capped by the configured character budget.
- A remote provider receives only what is needed for the generation request.
- **Local only** mode makes no network call.

## API keys

- IntelliJ: stored in the IDE credential store through `PasswordSafe`.
- VS Code: stored through `SecretStorage`.
- Keys are never written to plugin settings XML or logs.

## Logging

Generation logs contain provider, model, response length and timing. They do not contain the API key, full prompt or diff.

## Release-note privacy

Public release notes and documentation must not contain personal email addresses, account names, passwords, API keys or tokens.

Run before publishing:

`@bash
python3 scripts/check-release-notes.py
`@

The script scans Marketplace notes, README files, publishing docs and plugin metadata.

## Safety boundaries

- Normal generation only writes the commit message box.
- Smart split apply commits the selected group with its message.
- Push is handled by IntelliJ's native VCS Push page.
- The plugin does not push automatically.

