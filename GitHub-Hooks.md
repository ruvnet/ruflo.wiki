# 🎉 GitHub Hooks - Automatic Checkpoint Releases

<div align="center">

[![🌟 Star on GitHub](https://img.shields.io/github/stars/ruvnet/claude-flow?style=for-the-badge&logo=github&color=gold)](https://github.com/ruvnet/claude-flow)
[![📦 Alpha Release](https://img.shields.io/npm/v/claude-flow/alpha?style=for-the-badge&logo=npm&color=orange&label=v2.0.0-alpha.80)](https://www.npmjs.com/package/claude-flow/v/alpha)
[![🐙 GitHub Integration](https://img.shields.io/badge/GitHub-Enhanced-purple?style=for-the-badge&logo=github)](https://github.com/ruvnet/claude-flow)

</div>

---

## 📋 Overview

Claude Flow v2.0.0 introduces **GitHub-Enhanced Hooks** that automatically create GitHub releases for every checkpoint in your development workflow. This powerful feature enables team collaboration, checkpoint sharing, and enhanced rollback capabilities through GitHub's release system.

## 🚀 Quick Start

### Standard Init (Local Checkpoints Only)
```bash
# For private/local projects without GitHub integration
npx claude-flow@alpha init
```

### GitHub-Enhanced Init (NEW!)
```bash
# For GitHub-hosted projects with automatic releases
npx claude-flow@alpha github init
```

## 🎯 Key Features

### 1. **Automatic GitHub Releases**
Every checkpoint automatically creates a GitHub release:
- 📝 **File Edit Checkpoints**: Tagged releases for every file modification
- 🎯 **Task Checkpoints**: Releases with task descriptions and full context
- 📊 **Session Summaries**: Comprehensive session-end releases with statistics

### 2. **Combined Hook System**
GitHub init preserves ALL Claude Flow functionality while adding GitHub features:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [
          {
            // Claude Flow hook for agent assignment & context
            "command": "npx claude-flow@alpha hooks pre-edit --file '{}' --auto-assign-agents true"
          },
          {
            // GitHub checkpoint hook for releases
            "command": "./.claude/helpers/github-checkpoint-hooks.sh pre-edit"
          }
        ]
      }
    ]
  }
}
```

### 3. **Team Collaboration Features**
- 🤝 Share checkpoints via GitHub releases
- 📥 Download team members' checkpoints
- 🔄 Rollback to any published release
- 📜 Comprehensive checkpoint history

### 4. **Enhanced Permissions**
GitHub init includes all standard permissions plus:
- `Bash(gh release *)` - Create and manage releases
- `Bash(gh pr *)` - Pull request integration
- `Bash(gh issue *)` - Issue management
- `Bash(gh workflow *)` - Workflow automation
- `Bash(gh repo *)` - Repository operations
- `Bash(gh api *)` - GitHub API access

## 📁 File Structure

```
.claude/
├── helpers/
│   ├── github-checkpoint-hooks.sh    # GitHub-specific checkpoint hooks
│   ├── standard-checkpoint-hooks.sh  # Standard Git-only hooks
│   └── checkpoint-manager.sh         # Checkpoint management utility
├── checkpoints/                      # Checkpoint metadata storage
└── settings.json                     # Combined Claude Flow + GitHub config
```

## 🔄 Hook Execution Flow

### Pre-Edit Phase
1. **Claude Flow**: Loads context and assigns appropriate agents
2. **GitHub Hook**: Creates pre-edit checkpoint branch
3. **Result**: Full context preserved before modifications

### Post-Edit Phase
1. **Claude Flow**: Updates memory and formats code
2. **GitHub Hook**: Creates tagged checkpoint with GitHub release
3. **Result**: Shareable checkpoint with full diff and metadata

### Task Initialization
1. **User**: Starts new task or feature
2. **GitHub Hook**: Creates task checkpoint with release notes
3. **Result**: Task context captured in GitHub release

### Session End
1. **Claude Flow**: Generates comprehensive session summary
2. **GitHub Hook**: Publishes session release with all checkpoints
3. **Result**: Complete session history in GitHub

## 💻 Usage Examples

### Initialize GitHub Hooks
```bash
# In any Git repository
npx claude-flow@alpha github init

# Output:
🐙 Initializing GitHub-specific hooks and checkpoint system...
✅ GitHub CLI detected
✅ Created GitHub checkpoint hooks
✅ Created checkpoint manager
✅ Created GitHub settings
🎉 GitHub hooks initialized successfully!
```

### Checkpoint Management Commands
```bash
# List all checkpoints (local + GitHub)
.claude/helpers/checkpoint-manager.sh list

# View GitHub releases
gh release list

# Show specific checkpoint details
.claude/helpers/checkpoint-manager.sh show checkpoint-20240130-143022

# Rollback to checkpoint
.claude/helpers/checkpoint-manager.sh rollback checkpoint-20240130-143022

# Download specific release
gh release download checkpoint-20240130-143022

# Clean old checkpoints
.claude/helpers/checkpoint-manager.sh clean
```

### Team Collaboration Workflow
```bash
# Your checkpoint is created automatically on file edits
# No manual action needed!

# Team member downloads your checkpoint
gh release download session-20240130-150000

# View all team checkpoints
gh release list --limit 50

# Get specific checkpoint with assets
gh release download checkpoint-20240130-143022 --dir ./checkpoints
```

## 🎨 Checkpoint Types

### 1. **Pre-Edit Checkpoints**
- Created before file modifications
- Stored as Git branches
- Metadata includes file path and timestamp

### 2. **Post-Edit Checkpoints**
- Created after successful file edits
- Tagged in Git with descriptive names
- GitHub release includes diff summary

### 3. **Task Checkpoints**
- Created when starting new tasks
- Includes task description in release notes
- Links to related checkpoints

### 4. **Session Summaries**
- Created at session end
- Comprehensive report of all changes
- Lists all checkpoints created in session

## 🔧 Configuration

### Environment Variables
```json
{
  "env": {
    "CLAUDE_FLOW_GITHUB_INTEGRATION": "true",
    "CLAUDE_FLOW_CHECKPOINTS_ENABLED": "true",
    "CREATE_GH_RELEASE": "true"
  }
}
```

### Checkpoint Metadata Format
```json
{
  "tag": "checkpoint-20240130-143022",
  "file": "src/api/users.js",
  "timestamp": "2024-01-30T14:30:22Z",
  "type": "post-edit",
  "branch": "feature/user-api",
  "diff_summary": "1 file changed, 42 insertions(+), 5 deletions(-)"
}
```

## 🔄 Migration Guide

### Upgrade: Standard → GitHub
```bash
# If you started with standard init
npx claude-flow@alpha github init --force

# This will:
# - Add GitHub checkpoint hooks
# - Update settings.json with GitHub permissions
# - Preserve existing checkpoints
# - Enable GitHub release creation
```

### Downgrade: GitHub → Standard
```bash
# To remove GitHub integration
npx claude-flow@alpha init --force

# This will:
# - Replace with standard checkpoint hooks
# - Remove GitHub CLI permissions
# - Keep existing checkpoints
# - Disable GitHub release creation
```

## 📊 Benefits

### For Individual Developers
- 🛡️ Never lose work with automatic checkpointing
- 🔄 Easy rollback to any previous state
- ☁️ GitHub backup of all checkpoints
- 📋 Rich checkpoint metadata and context

### For Teams
- 🤝 Share checkpoints across team members
- 📜 Review checkpoint history together
- 🎯 Coordinate through checkpoint releases
- 🔄 Maintain consistent project states

### For Projects
- 📊 Complete audit trail of all changes
- 🚀 Checkpoint-based deployment strategies
- 🔧 Integration with GitHub Actions
- 📈 Enhanced code review workflows

## 🚨 Requirements

- ✅ Git repository (required)
- ✅ GitHub CLI (`gh`) for full features
- ✅ GitHub repository (for release publishing)
- ✅ Write permissions to create releases

### Installing GitHub CLI
```bash
# macOS
brew install gh

# Windows
winget install --id GitHub.cli

# Linux
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo gpg --dearmor -o /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

## 🎯 Best Practices

### 1. **Choose Early**
Decide on standard vs GitHub init before starting your project

### 2. **Commit Regularly**
Both modes create automatic checkpoints on file edits

### 3. **Review Checkpoints**
Use checkpoint-manager.sh to review and clean old checkpoints

### 4. **Team Collaboration**
Use GitHub mode for shared projects and team coordination

### 5. **Security**
Use standard mode for sensitive projects where GitHub CLI access is restricted

### 6. **Checkpoint Naming**
Let the system auto-generate names for consistency

### 7. **Release Notes**
Task checkpoints automatically include descriptions

## 🔍 Troubleshooting

### GitHub CLI Not Found
```bash
# Warning displayed but init continues
⚠️  GitHub CLI not found. Some features will be limited.

# Solution:
# Install GitHub CLI from https://cli.github.com/
```

### Permission Denied
```bash
# If checkpoint hooks fail
chmod +x .claude/helpers/*.sh
```

### No Git Repository
```bash
# Both commands require Git
git init
```

### GitHub Authentication
```bash
# Authenticate GitHub CLI
gh auth login
```

## 🚀 Advanced Features

### Custom Release Notes
The GitHub hooks automatically generate release notes including:
- Task description
- Files changed
- Diff statistics
- Rollback instructions
- Timestamp and branch info

### Integration with CI/CD
GitHub releases can trigger workflows:
```yaml
# .github/workflows/checkpoint-deploy.yml
on:
  release:
    types: [created]
    tags:
      - 'checkpoint-*'
```

### Bulk Operations
```bash
# Download all checkpoints from today
for release in $(gh release list --limit 50 | grep "$(date +%Y%m%d)" | cut -f1); do
  gh release download "$release" --dir "./backups/$release"
done
```

## 📚 Related Documentation

- [GitHub Integration](GitHub-Integration) - Repository management with agents
- [Hooks System](Hooks-System) - Complete hooks documentation
- [Memory System](Memory-System) - Cross-session persistence
- [Agent System Overview](Agent-System-Overview) - 64 specialized agents

## 🔮 Future Enhancements

- [ ] Checkpoint compression for large files
- [ ] Selective checkpoint rules by file type
- [ ] Integration with GitHub Projects
- [ ] Checkpoint-based CI/CD triggers
- [ ] Team checkpoint analytics dashboard
- [ ] Automatic checkpoint pruning policies
- [ ] Cross-repository checkpoint sync

---

> 💡 **Pro Tip**: GitHub releases make it easy to share specific development states with your team, create deployment checkpoints, and maintain a complete history of your project evolution!

**Latest Version**: v2.0.0-alpha.80 | **Documentation**: [claude-flow.wiki](https://github.com/ruvnet/claude-flow/wiki) | **Issues**: [Report Bug](https://github.com/ruvnet/claude-flow/issues)