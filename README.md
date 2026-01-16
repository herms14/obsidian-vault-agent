# 🤖 Obsidian Vault Agent

> **AI-powered vault maintenance for Obsidian using Claude Code**

Transform your Obsidian vault management with intelligent automation. This skill pack gives Claude Code the ability to maintain, organize, and optimize your knowledge base.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-blue)](https://claude.ai/code)
[![Obsidian](https://img.shields.io/badge/Obsidian-Compatible-purple)](https://obsidian.md)

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🏥 **Vault Health Check** | Comprehensive analysis of orphan notes, broken links, frontmatter issues |
| 📋 **Auto Changelog** | Automatically document vault changes with smart categorization |
| 🔍 **Orphan Detection** | Find unlinked notes with intelligent suggestions |
| 📝 **Frontmatter Fix** | Validate and auto-fix metadata across your vault |
| 🗺️ **MOC Sync** | Keep Maps of Content up-to-date automatically |
| 📚 **Learning Tracker** | Track certification study progress and schedules |
| 📅 **Weekly Review** | Generate comprehensive weekly activity summaries |
| 🔗 **Link Suggestions** | AI-powered connection recommendations |
| ⚡ **Quick Capture** | Rapidly create notes with proper templates |

---

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- [Obsidian](https://obsidian.md) vault
- Basic familiarity with command line

### Installation

1. **Clone this repository** into your Obsidian vault:
   ```bash
   cd "path/to/your/obsidian/vault"
   git clone https://github.com/herms14/obsidian-vault-agent .claude
   ```

   Or **copy manually**:
   - Copy the `commands/` folder to `.claude/commands/` in your vault
   - Copy `CLAUDE.md` to your vault root

2. **Start Claude Code** from your vault directory:
   ```bash
   cd "path/to/your/obsidian/vault"
   claude
   ```

3. **Run your first command**:
   ```
   /vault-agent
   ```

---

## 📖 Available Commands

### Core Commands

| Command | Description |
|---------|-------------|
| `/vault-agent` | 🤖 Main menu - see all available options |
| `/vault-health` | 🏥 Run comprehensive vault health check |
| `/update-changelog` | 📋 Document recent changes to your vault |

### Organization Commands

| Command | Description |
|---------|-------------|
| `/orphan-check` | 🔍 Find notes with no incoming links |
| `/frontmatter-fix` | 📝 Validate and fix note metadata |
| `/moc-sync` | 🗺️ Synchronize Maps of Content |
| `/suggest-links` | 🔗 Get AI-powered link recommendations |

### Productivity Commands

| Command | Description |
|---------|-------------|
| `/learning-status` | 📚 Check study/certification progress |
| `/weekly-review` | 📅 Generate weekly activity summary |
| `/quick-capture` | ⚡ Quickly create a new note |

---

## 🎯 Use Cases

### Daily Workflow
```
/learning-status today
```
Start your day by checking what you planned to study or work on.

### After Making Changes
```
/update-changelog
```
Document what you changed so you have a history.

### Weekly Maintenance
```
/weekly-review
```
Get a summary of your week's activity and pending items.

### Monthly Deep Clean
```
/vault-health
/frontmatter-fix
/orphan-check
/moc-sync all
```
Keep your vault organized and healthy.

---

## 🏥 Vault Health Check

The health check analyzes your entire vault and reports:

```markdown
# 🏥 Vault Health Report

**Date**: 2026-01-16
**Total Notes**: 450
**Health Score**: 87/100

## Summary

| Category | Status | Count |
|----------|--------|-------|
| Orphan Notes | 🟡 | 12 |
| Broken Links | 🟢 | 0 |
| Frontmatter Issues | 🟡 | 8 |
| Empty Notes | 🟢 | 2 |

## 🔴 Critical Issues
- Missing frontmatter in `inbox/quick-note.md`

## 🟡 Warnings
- 12 orphan notes found - consider linking or archiving

## 🟢 Suggestions
- Consider linking [[Note A]] to [[Related Note]]
```

### Health Score Calculation

| Score | Meaning |
|-------|---------|
| 90-100 | 🟢 Excellent - minor suggestions only |
| 70-89 | 🟡 Good - some warnings to address |
| 50-69 | 🟠 Fair - several issues need attention |
| Below 50 | 🔴 Poor - critical issues present |

---

## 📋 Automatic Changelog

Never forget what you changed! The changelog follows [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
## [2026-01-16] - Learning System Updates

### Added
- New certification study dashboard
- Weekly review template

### Changed
- Updated MOC structure for better navigation

### Fixed
- Broken link in career development notes
```

---

## 🔗 Smart Link Suggestions

Get AI-powered recommendations for connecting your notes:

```markdown
# 🔗 Link Suggestions for [[Kubernetes Security]]

## 🎯 Strong Matches (Score 8+)

### [[Container Security Best Practices]]
**Score**: 9 | **Why**: Shares tags `#kubernetes`, `#security`
**Suggested Context**: Add in "Related Topics" section

### [[CKS Certification Notes]]
**Score**: 8 | **Why**: Same certification domain
**Suggested Context**: Reference in prerequisites
```

---

## ⚙️ Configuration

### Reducing Permission Prompts

Add to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Read(path/to/vault/**)",
      "Write(path/to/vault/**)",
      "Edit(path/to/vault/**)",
      "Glob(**)",
      "Grep(**)"
    ]
  }
}
```

### Customizing for Your Vault

Edit `CLAUDE.md` in your vault root to customize:
- Folder structure mapping
- Tag hierarchy
- MOC relationships
- Frontmatter requirements

---

## 📁 File Structure

```
your-vault/
├── .claude/
│   ├── commands/
│   │   ├── vault-agent.md      # Main menu
│   │   ├── vault-health.md     # Health check
│   │   ├── update-changelog.md # Changelog
│   │   ├── orphan-check.md     # Orphan finder
│   │   ├── frontmatter-fix.md  # Metadata fixer
│   │   ├── moc-sync.md         # MOC sync
│   │   ├── learning-status.md  # Learning tracker
│   │   ├── weekly-review.md    # Weekly review
│   │   ├── suggest-links.md    # Link suggestions
│   │   └── quick-capture.md    # Quick capture
│   └── settings.local.json     # Permission template
└── CLAUDE.md                   # Vault configuration
```

---

## 🎨 Customization

### Adding New Commands

Create a new `.md` file in `.claude/commands/`:

```markdown
# My Custom Command

Description of what it does.

## Instructions

Detailed instructions for Claude to follow...

## Arguments

- `/my-command` - Default behavior
- `/my-command arg` - With argument
```

### Modifying Existing Commands

Edit any `.md` file in `.claude/commands/`. Changes take effect immediately.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Obsidian](https://obsidian.md) - The amazing knowledge base app
- [Claude Code](https://claude.ai/code) - AI-powered coding assistant
- [Keep a Changelog](https://keepachangelog.com/) - Changelog format inspiration

---

## 📬 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/herms14/obsidian-vault-agent/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/herms14/obsidian-vault-agent/discussions)
- 🐦 **Reddit**: r/ObsidianMD

---

<p align="center">
  Made with ❤️ for the Obsidian community
</p>
