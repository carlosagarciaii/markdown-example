# Linking

Two link styles:

- **Relative markdown:** `[text](../folder/note.md)` — works in Obsidian and on GitHub.
- **Wikilink:** `[[Note Name]]` — Obsidian only, but shorter and supports aliases.

Type `[[` and Obsidian autocompletes across the whole vault. A link to a
missing note renders differently, which is a cheap way to spot gaps.

The point: links are just text. `git grep` finds them. A rename breaks them
loudly, which is better than silently.

See also: [Backlinks](../02-Power-Features/01-Backlinks.md)

Next: [Folders and Structure](03-Folders-and-Structure.md) · [Home](../00-Start-Here.md)