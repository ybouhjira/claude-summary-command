# Claude Summary Command

A slash command for [Claude Code](https://claude.ai/claude-code) that generates comprehensive project status summaries.

## Installation

Copy `summary.md` to your Claude Code commands directory:

```bash
# Create commands directory if it doesn't exist
mkdir -p ~/.claude/commands

# Copy the command
cp summary.md ~/.claude/commands/
```

## Usage

In Claude Code, run:

```
/summary
```

## What It Shows

| Section | Details |
|---------|---------|
| 📁 **Project Info** | Directory, git branch, remote, tech stack |
| 🔄 **Work in Progress** | Uncommitted changes, commits ahead/behind |
| 📝 **Recent Activity** | Today's commits, open PRs |
| 🏥 **Code Health** | TODO/FIXME counts, test status |

## Example Output

```
📁 Project: my-app
🌿 Branch: feature/auth → origin/feature/auth
🛠️ Stack: TypeScript, React, Node.js

🔄 Work in Progress
├── 3 files modified
├── 1 file staged
└── 2 commits ahead of origin

📝 Recent Activity
├── feat: add login page (2h ago)
└── fix: validation bug (4h ago)

🏥 Code Health
├── 5 TODOs found
└── Tests: 42 passing
```

## License

MIT
