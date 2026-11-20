# Smart Commit Split

Smart split helps turn a large checked change set into atomic commits.

## Flow

1. Check the files you want to split in the commit panel.
2. Run **Suggest Commit Split** from the commit message toolbar.
3. The plugin collects the checked changes and asks the configured LLM for 1–6 file-level groups.
4. Each group contains:
   - a business-facing name
   - a Conventional Commit subject
   - feature-level message lines
   - a list of files
5. Review the plan in the dialog. The message is editable.
6. Double-click a file in the lower file list to open the IDE's native **HEAD / working tree** diff.
7. When you apply a group:
   - the group message is committed with `git commit -- <group files>`
   - only that group's files are committed
   - other groups remain in the dialog
8. Use **Push** to open IntelliJ's native **VCS Push** page.

## Validation and fallback

- Every checked file must appear in exactly one group.
- Unknown, missing or duplicate files reject the plan.
- Invalid model output is retried once with a compact instruction.
- If it is still invalid, the plugin falls back to deterministic grouping and shows a warning.

## File status colors

| Status | Color |
|---|---|
| Added | Green |
| Modified | Blue |
| Deleted | Red |
| Renamed | Orange |

## Important boundaries

- Smart split is **file-level** in 0.3.0. It does not split individual hunks inside one file.
- Apply commits the selected group. Normal **Generate** does not commit.
- Internal `git add` is limited to the selected group; other staged files are not included in the commit.
- Push is delegated to the IDE, so remote selection, branch options and tags use IntelliJ's native Push page.
- If `git add` fails, the dialog shows Git's error text. Check the file path, repository root, index lock or hook output.

## Suggested prompt wording for split

The split prompt also receives the selected **Prompt profile** content, so team terminology, body style and business rules carry into each group. The group subject still follows the split task's own rule.

