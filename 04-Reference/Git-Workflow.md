# Git Workflow

The vault is a normal repo. Commit notes, review diffs, branch for drafts.

- Rename with Obsidian, not `git mv` — it rewrites inbound links.
- Review link breakage in the diff; a broken relative link is visible as a
  deleted path.
- Keep attachments out of the repo or use Git LFS.
- `.obsidian/` is workspace config — commit it if the team shares settings,
  ignore it if not.

Home: [Start Here](../00-Start-Here.md)