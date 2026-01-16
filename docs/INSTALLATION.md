# Installation Guide

> Complete guide to installing and configuring Obsidian Vault Agent

## Prerequisites

Before installing, ensure you have:

- ✅ **Claude Code** installed ([Get it here](https://claude.ai/code))
- ✅ **Obsidian** vault set up ([Download Obsidian](https://obsidian.md))
- ✅ **Git** (optional, for cloning)
- ✅ Basic command line familiarity

---

## Installation Methods

### Method 1: Git Clone (Recommended)

```bash
# Navigate to your Obsidian vault
cd "path/to/your/obsidian/vault"

# Clone the repository into .claude folder
git clone https://github.com/herms14/obsidian-vault-agent .claude

# Copy CLAUDE.md to vault root
cp .claude/CLAUDE.md ./CLAUDE.md
```

### Method 2: Manual Download

1. **Download** the repository as ZIP from GitHub
2. **Extract** the contents
3. **Copy** the `commands/` folder to `.claude/commands/` in your vault
4. **Copy** `CLAUDE.md` to your vault root

### Method 3: Copy Individual Files

If you only want specific commands:

1. Create `.claude/commands/` folder in your vault
2. Copy only the command files you want:
   - `vault-health.md` - Health check
   - `update-changelog.md` - Changelog management
   - etc.

---

## Folder Structure After Installation

Your vault should look like this:

```
your-vault/
├── .claude/
│   ├── commands/
│   │   ├── vault-agent.md
│   │   ├── vault-health.md
│   │   ├── update-changelog.md
│   │   ├── orphan-check.md
│   │   ├── frontmatter-fix.md
│   │   ├── moc-sync.md
│   │   ├── learning-status.md
│   │   ├── weekly-review.md
│   │   ├── suggest-links.md
│   │   ├── quick-capture.md
│   │   └── README.md
│   └── settings.local.json
├── CLAUDE.md                    # ⬅️ Important! Must be in vault root
└── ... (your vault contents)
```

---

## Configuration

### Step 1: Customize CLAUDE.md

Edit `CLAUDE.md` in your vault root to match your setup:

```markdown
## Vault Overview

**Name**: Your Vault Name
**Owner**: Your Name
**Purpose**: Your vault's purpose

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `notes/` | General notes |
| `projects/` | Project documentation |
| ... | ... |
```

### Step 2: Configure Permissions (Optional but Recommended)

To avoid permission prompts every time, add to `~/.claude/settings.json`:

**Windows**: `%USERPROFILE%\.claude\settings.json`
**Mac/Linux**: `~/.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Read(C:/path/to/your/vault/**)",
      "Write(C:/path/to/your/vault/**)",
      "Edit(C:/path/to/your/vault/**)",
      "Glob(**)",
      "Grep(**)"
    ]
  }
}
```

Replace `C:/path/to/your/vault/` with your actual vault path.

### Step 3: Verify Installation

```bash
# Navigate to vault
cd "path/to/your/vault"

# Start Claude Code
claude

# Test the installation
> /vault-agent
```

You should see the main menu with all available commands.

---

## Platform-Specific Notes

### Windows

- Use forward slashes `/` or escaped backslashes `\\` in paths
- Settings file: `C:\Users\YourName\.claude\settings.json`
- Example vault path: `C:/Users/YourName/Documents/Obsidian/MyVault/**`

### macOS

- Settings file: `~/.claude/settings.json`
- Example vault path: `/Users/YourName/Documents/Obsidian/MyVault/**`

### Linux

- Settings file: `~/.claude/settings.json`
- Example vault path: `/home/YourName/Documents/Obsidian/MyVault/**`

---

## Troubleshooting

### Commands Not Showing

**Problem**: Slash commands don't appear or don't work

**Solutions**:
1. Ensure you're in the vault directory when running `claude`
2. Check that `.claude/commands/` folder exists
3. Verify files have `.md` extension
4. Restart Claude Code session

### Permission Denied Errors

**Problem**: Claude can't read/write files

**Solutions**:
1. Add permissions to `~/.claude/settings.json`
2. When prompted, select "Always allow for this directory"
3. Check file/folder permissions in your OS

### CLAUDE.md Not Being Read

**Problem**: Claude doesn't seem to know your vault structure

**Solutions**:
1. Ensure `CLAUDE.md` is in vault ROOT (not in `.claude/`)
2. Check file isn't named `claude.md` (case matters on some systems)
3. Verify file has proper markdown formatting

### Skills Not Working as Expected

**Problem**: Commands run but produce unexpected results

**Solutions**:
1. Check the command file in `.claude/commands/` for errors
2. Ensure your vault structure matches what's defined in `CLAUDE.md`
3. Try running with more explicit instructions

---

## Updating

### Via Git

```bash
cd "path/to/your/vault/.claude"
git pull origin main
```

### Manual Update

1. Download latest release from GitHub
2. Replace files in `.claude/commands/`
3. Check release notes for any `CLAUDE.md` changes

---

## Uninstalling

To remove the vault agent:

```bash
# Remove the .claude folder
rm -rf .claude

# Remove CLAUDE.md from vault root
rm CLAUDE.md
```

Your vault contents are not affected.

---

## Next Steps

After installation:

1. **Run health check**: `/vault-health`
2. **Customize CLAUDE.md** for your vault structure
3. **Try weekly review**: `/weekly-review`
4. **Explore all commands**: `/vault-agent`

---

## Getting Help

- 📖 [Full Documentation](./README.md)
- 🐛 [Report Issues](https://github.com/herms14/obsidian-vault-agent/issues)
- 💬 [Discussions](https://github.com/herms14/obsidian-vault-agent/discussions)
