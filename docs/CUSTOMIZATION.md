# Customization Guide

> How to adapt Obsidian Vault Agent for your specific vault

---

## Overview

The vault agent is highly customizable. You can:
- Modify existing commands
- Add new commands
- Configure for your folder structure
- Adjust frontmatter requirements
- Customize health check rules

---

## Customizing CLAUDE.md

The `CLAUDE.md` file in your vault root teaches Claude about your specific setup.

### Folder Structure

Update to match your vault:

```markdown
## Folder Structure

| Folder | Purpose |
|--------|---------|
| `daily/` | Daily notes |
| `projects/` | Active projects |
| `archive/` | Completed items |
| `resources/` | Reference material |
| `templates/` | Note templates |
```

### Tag Hierarchy

Define your tagging system:

```markdown
## Tag Hierarchy

#type/         → note, project, meeting, person
#area/         → work, personal, learning
#status/       → active, completed, archived
#priority/     → high, medium, low
```

### Frontmatter Requirements

Customize what metadata you need:

```markdown
## Frontmatter Requirements

Required:
- created: YYYY-MM-DD
- tags: []

Optional:
- status: active | completed | archived
- project: [[Project Name]]
- due: YYYY-MM-DD
```

### MOC Mapping

Define your Maps of Content:

```markdown
## MOC Structure

| MOC | Covers | Source Folders |
|-----|--------|----------------|
| Projects MOC | Active work | `projects/` |
| Learning MOC | Study notes | `learning/` |
| Resources MOC | References | `resources/` |
```

---

## Creating Custom Commands

### Basic Structure

Create a new `.md` file in `.claude/commands/`:

```markdown
# Command Name

Brief description of what this command does.

## Instructions

Detailed step-by-step instructions for Claude to follow.

1. First, do this...
2. Then, check for...
3. Finally, output...

## Output Format

```markdown
# Expected Output Title

Content structure...
```

## Arguments

- `/command` - Default behavior
- `/command arg` - With argument
```

### Example: Daily Dashboard

Create `.claude/commands/daily-dashboard.md`:

```markdown
# Daily Dashboard

Generate a personalized daily dashboard.

## Instructions

Create a daily overview including:

1. **Today's Date & Motivation**
   - Current date
   - Random motivational quote from vault (if exists)

2. **Priority Tasks**
   - Find tasks due today
   - Find high-priority incomplete tasks
   - Limit to top 5

3. **Scheduled Events**
   - Check for meetings/events today
   - Include times if available

4. **Quick Links**
   - Link to current projects
   - Link to inbox

## Output Format

```markdown
# 📅 Daily Dashboard - [Date]

> [Motivational quote]

## 🎯 Priority Tasks
- [ ] Task 1
- [ ] Task 2

## 📆 Today's Schedule
- 10:00 - Meeting X
- 14:00 - Review Y

## 🔗 Quick Links
- [[Current Project]]
- [[Inbox]]
```

## Arguments

- `/daily-dashboard` - Full dashboard
- `/daily-dashboard tasks` - Just tasks
```

### Example: Archive Old Notes

Create `.claude/commands/archive-old.md`:

```markdown
# Archive Old Notes

Move stale notes to archive folder.

## Instructions

1. Find notes not modified in X days (default: 90)
2. Exclude:
   - MOCs and dashboards
   - Templates
   - Notes with `status: evergreen`
3. List candidates for archiving
4. With user approval, move to `archive/` folder
5. Update any links pointing to moved files

## Arguments

- `/archive-old` - Find notes older than 90 days
- `/archive-old 30` - Find notes older than 30 days
- `/archive-old --dry-run` - List only, don't move
```

---

## Modifying Existing Commands

### Adding Custom Checks to Health

Edit `.claude/commands/vault-health.md`:

```markdown
### 9. Custom Check: Project Status
Find projects without recent updates:
- Projects not modified in 14+ days
- Projects without next action defined
- Report as "Stale Projects"
```

### Customizing Weekly Review

Edit `.claude/commands/weekly-review.md`:

```markdown
### Custom Sections

Add to the weekly review:

#### Gratitude Log
- Find notes tagged #gratitude from this week
- List entries

#### Wins
- Find completed tasks tagged #win
- Celebrate accomplishments
```

---

## Adjusting Health Check Rules

### Modify Orphan Detection

In `vault-health.md`, adjust exclusions:

```markdown
### What to Exclude (Entry Points)

- Files with "MOC" in the name
- Files with "Dashboard" in the name
- Files with "Index" in the name
- Files in `templates/` folder
- Files in `daily/` folder        # Add your exclusions
- Files tagged `#standalone`      # Tag-based exclusion
```

### Change Stale Threshold

```markdown
### 6. Stale Notes
Find notes not modified in the last [30] days  # Change from 90
that have `status: active`                      # Customize status
```

### Adjust Health Scoring

```markdown
## Scoring

Calculate score by:
- Start at 100
- -3 per orphan note (max -15)     # Less penalty
- -5 per broken link (max -20)     # Adjusted
- -2 per frontmatter issue (max -10)
```

---

## Adding Integrations

### Daily Notes Integration

If you use daily notes, add to `CLAUDE.md`:

```markdown
## Daily Notes

Location: `daily/YYYY-MM-DD.md`
Template: `templates/daily.md`

When creating daily references:
- Link to today's daily note
- Check daily note for tasks
```

### Project Management Integration

```markdown
## Projects

Location: `projects/`
Status tracking: `status` frontmatter field
Values: planning | active | review | completed | archived

When referencing projects:
- Check project status
- Link to project MOC
- Include in relevant reports
```

### Reading List Integration

```markdown
## Reading

Location: `reading/`
Status: `reading-status` field
Values: to-read | reading | completed | abandoned

Track:
- Books in progress
- Reading goals
- Completed this month
```

---

## Environment-Specific Settings

### Work vs Personal Vault

Create separate `CLAUDE.md` files or sections:

```markdown
## Context: Work Vault

When in work context:
- Focus on projects and meetings
- Use professional tone
- Link to work MOCs

## Context: Personal Vault

When in personal context:
- Include gratitude and reflection
- Casual tone acceptable
- Link to personal MOCs
```

### Multi-Vault Setup

For users with multiple vaults:

```markdown
## Vault Identification

This is the [WORK/PERSONAL/LEARNING] vault.

Cross-references:
- Work vault: C:/Users/X/Work
- Personal vault: C:/Users/X/Personal

Do not mix content between vaults.
```

---

## Tips for Customization

### Start Small
Begin with one custom command, test it, then expand.

### Document Changes
Keep notes on what you've customized for future reference.

### Version Control
If using Git, commit your customizations separately.

### Test Thoroughly
After changes, run `/vault-health` to ensure nothing broke.

### Share Improvements
Consider contributing useful customizations back to the project!

---

## See Also

- [Command Reference](./COMMANDS.md)
- [Installation Guide](./INSTALLATION.md)
- [Main README](../README.md)
