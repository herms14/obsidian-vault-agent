# Vault Agent Skills

> Claude Code skills for managing the Hermes Life Knowledge Base

## Available Skills

| Skill | Command | Description |
|-------|---------|-------------|
| Vault Agent | `/vault-agent` | Main menu and orchestrator |
| Health Check | `/vault-health` | Comprehensive vault analysis |
| Changelog | `/update-changelog` | Document vault changes |
| Orphan Check | `/orphan-check` | Find unlinked notes |
| Frontmatter Fix | `/frontmatter-fix` | Validate/fix metadata |
| MOC Sync | `/moc-sync` | Update Maps of Content |
| Learning Status | `/learning-status` | Study progress report |
| Weekly Review | `/weekly-review` | Weekly activity summary |
| Suggest Links | `/suggest-links` | Find connection opportunities |
| Quick Capture | `/quick-capture` | Create new notes quickly |

## Usage

In Claude Code, simply type the command:
```
/vault-health
```

Or invoke naturally:
```
"Run a health check on my vault"
"What's my learning status?"
"Help me capture a new note"
```

## Configuration

### Reducing Permission Prompts

To allow Claude to run vault operations without constant approval:

#### Option 1: Allowlist Commands (Recommended)

Add to `~/.claude/settings.json`:
```json
{
  "permissions": {
    "allow": [
      "Read(**)",
      "Glob(**)",
      "Grep(**)",
      "Write(C:/Users/herms/OneDrive/Obsidian Vault/**)",
      "Edit(C:/Users/herms/OneDrive/Obsidian Vault/**)"
    ]
  }
}
```

#### Option 2: Trust This Directory

When Claude asks for permission, select "Always allow for this directory" to add it to the trusted list.

#### Option 3: Session-Based Allow

Use `/allowed-tools` to see current permissions and grant during session.

### Recommended Setup

For vault operations, allow these tools for the vault path:
- `Read` - Read any file in vault
- `Write` - Create new files
- `Edit` - Modify existing files
- `Glob` - Search for files
- `Grep` - Search content

## Skill Files

Each `.md` file in this folder defines a skill:

```
.claude/commands/
├── README.md              # This documentation
├── vault-agent.md         # Main orchestrator
├── vault-health.md        # Health check
├── update-changelog.md    # Changelog management
├── orphan-check.md        # Find orphan notes
├── frontmatter-fix.md     # Fix frontmatter
├── moc-sync.md            # Sync MOCs
├── learning-status.md     # Learning tracker
├── weekly-review.md       # Weekly review
├── suggest-links.md       # Link suggestions
└── quick-capture.md       # Quick note capture
```

## Workflows

### Daily Workflow
```
/learning-status today
```
Check what to study today.

### After Making Changes
```
/update-changelog
```
Document your changes.

### Weekly Maintenance
```
/weekly-review
```
Get weekly summary and process inbox.

### Monthly Deep Clean
```
/vault-health
/frontmatter-fix
/moc-sync all
/orphan-check
```

## Customization

### Adding New Skills

Create a new `.md` file in this folder:

```markdown
# Skill Name

Brief description.

## Instructions

Detailed instructions for Claude to follow...

## Arguments

- `/skill-name` - Default behavior
- `/skill-name arg` - With argument
```

### Modifying Existing Skills

Edit the corresponding `.md` file. Changes take effect immediately.

## Troubleshooting

### Skills Not Appearing

1. Ensure files are in `.claude/commands/`
2. Files must have `.md` extension
3. Restart Claude Code session

### Permission Issues

If constantly prompted for permissions:
1. Check `~/.claude/settings.json`
2. Use "Always allow" when prompted
3. Ensure vault path is correct

### Skill Not Working as Expected

1. Check skill file for syntax errors
2. Ensure instructions are clear
3. Test with explicit commands first

## Related

- [[CLAUDE.md]] - Global vault instructions
- [[Obsidian Agent Plan]] - Implementation roadmap
- [[Vault Changelog]] - Change history
