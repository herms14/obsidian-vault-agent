# Orphan Notes Check

Find notes that have no incoming links from other notes.

## Instructions

Scan the vault to find "orphan" notes - files that exist but are not linked to from any other file.

### What Counts as an Orphan

A note is an orphan if:
- No other note contains a `[[link]]` pointing to it
- It's not embedded with `![[embed]]` anywhere

### What to Exclude (Entry Points)

These files are intentionally unlinked - they're entry points:
- Files with "MOC" in the name
- Files with "Dashboard" in the name
- Files with "Index" in the name
- Files with "Template" in the name
- Files in `08 Templates/` folder
- `Hermes Life OS.md` (main dashboard)
- `CLAUDE.md` (agent config)
- Files in `.obsidian/` or `.claude/` folders

### Scan Process

1. Build a list of all `.md` files in the vault
2. For each file, extract all `[[wikilinks]]` and `![[embeds]]`
3. Track which files are linked TO
4. Compare against all files to find unlinked ones
5. Filter out exclusions

### Output Format

```markdown
# 🔍 Orphan Notes Report

**Date**: [Current Date]
**Total Notes**: [X]
**Orphan Count**: [Y] ([Z]%)

## Orphan Notes Found

### High Priority (In Main Folders)
These orphans are in important folders and should probably be linked:

| Note | Folder | Last Modified | Suggested MOC |
|------|--------|---------------|---------------|
| [[Note Name]] | `03 Growth Mindset/` | 2026-01-10 | MOC - Career |
...

### Medium Priority (Inbox/Misc)
These might be unprocessed captures:

| Note | Folder | Created |
|------|--------|---------|
| [[Note]] | `11 Inbox/` | 2026-01-15 |
...

### Low Priority (Possibly Intentional)
These might be standalone reference notes:

...

## Recommendations

1. **Link to MOC**: [List notes that should be added to specific MOCs]
2. **Process Inbox**: [X] notes in inbox need sorting
3. **Consider Deleting**: [Notes that appear abandoned]
4. **Create Parent Note**: [Notes that need a parent/hub]
```

### Suggested Actions

For each orphan, suggest ONE of:
- Link from specific MOC (name the MOC)
- Process and move from inbox
- Create as hub/parent for related notes
- Consider deleting if outdated
- Mark as standalone reference (add tag)

## Follow-up Options

After presenting the report, offer:
1. "Would you like me to add [note] to [MOC]?"
2. "Should I help process the inbox items?"
3. "Want me to create links for the high-priority orphans?"
