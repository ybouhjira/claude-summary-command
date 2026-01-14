# Session Summary

Provide a comprehensive project status summary.

## Instructions

Generate a summary covering:

1. **Project Info**
   - Current directory and project name
   - Git branch and remote
   - Tech stack (detect from package.json, Cargo.toml, etc.)

2. **Work in Progress**
   - Uncommitted changes (staged/unstaged/untracked)
   - Commits ahead/behind remote
   - Any stashed changes

3. **Recent Activity**
   - Today's commits (last 5)
   - Open PRs (if GitHub repo)

4. **Code Health**
   - TODO/FIXME counts
   - Test status if easily checkable

Format the output with clear sections and emojis. Keep it scannable.
