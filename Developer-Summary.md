# Developer Summary

**Developer Summary** is a built-in prompt profile focused on feature-level commit messages rather than file/class lists.

## Output contract

- First line: Conventional Commit subject, at most 72 characters, no trailing period.
- Body: 1–8 bullet lines, preferably 3–8 for multiple features.
- One bullet = one business capability, not one file, class, DTO or module.
- For a fix, explain in natural language: what failed, trigger conditions, cause and solution when the diff supports them. Omit details that cannot be confirmed.
- No fixed section headings or labels such as `新增功能` / `影响点` / `触发条件`.
- No personal email, account, password or API key.
- Write in the selected output language.

## How to use

1. Open **Settings | Tools | Commit Helper**.
2. Go to **Commit Content**.
3. Select **Developer Summary** as the default prompt profile.
4. Generate a commit message.

Existing custom profiles are not overwritten. New installations default to **Developer Summary**; existing users keep their current selection.

## Format action

**Format Commit Message** remains a JSON-structured reformatting action. Developer Summary only affects generation from a change set; it does not turn Format into free text.

