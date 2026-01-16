# Vault Health Check

Perform a comprehensive health analysis of the Obsidian vault.

## Instructions

Run a complete health check on the Hermes Life Knowledge Base vault. Analyze the following areas and provide a detailed report:

### 1. Orphan Notes Detection
Scan all `.md` files and find notes with NO incoming links (no other note links to them).
- Exclude files containing "MOC", "Dashboard", "Index", or "Template" in their names (these are entry points)
- Exclude files in `08 Templates/` folder
- Report count and list top 10 orphans

### 2. Broken Links Detection
Find all `[[wikilinks]]` that point to non-existent files.
- Report the source file and the broken link target
- Suggest whether to create the missing file or remove the link

### 3. Frontmatter Validation
Check all notes for required frontmatter fields:
- `created`: Must be present and valid YYYY-MM-DD format
- `updated`: Should be present
- `tags`: Should be array format `[tag1, tag2]`

Report files with:
- Missing frontmatter entirely
- Missing required fields
- Invalid date formats

### 4. Empty Notes
Find notes that are empty or contain only frontmatter with no content.

### 5. Large Files
Find files larger than 100KB that might need splitting.

### 6. Stale Notes
Find notes not modified in the last 90 days that have `status: seedling` or `status: growing` (they may be abandoned).

### 7. Tag Consistency
Check for:
- Tags not following the hierarchy (`#type/`, `#domain/`, `#status/`)
- Potential typos in tags (similar but not identical tags)

### 8. MOC Coverage
Check if notes in key folders are linked from their respective MOCs:
- `03 Growth Mindset/` → Should be in Learning/Career MOCs
- `07 HomeLab Things/` → Should be in Homelab MOC

## Output Format

Generate a health report in this format:

```markdown
# 🏥 Vault Health Report

**Date**: [Current Date]
**Total Notes**: [Count]
**Health Score**: [X/100]

## Summary

| Category | Status | Count |
|----------|--------|-------|
| Orphan Notes | 🔴/🟡/🟢 | X |
| Broken Links | 🔴/🟡/🟢 | X |
| Frontmatter Issues | 🔴/🟡/🟢 | X |
| Empty Notes | 🔴/🟡/🟢 | X |

## 🔴 Critical Issues
[List critical items that need immediate attention]

## 🟡 Warnings
[List warnings that should be addressed]

## 🟢 Suggestions
[List optional improvements]

## Recommended Actions
1. [First priority action]
2. [Second priority action]
...
```

## Scoring

- **90-100**: Excellent health, minor suggestions only
- **70-89**: Good health, some warnings to address
- **50-69**: Fair health, several issues need attention
- **Below 50**: Poor health, critical issues present

Calculate score by:
- Start at 100
- -5 per orphan note (max -20)
- -10 per broken link (max -30)
- -3 per frontmatter issue (max -20)
- -5 per empty note (max -15)
- -2 per stale note (max -10)
