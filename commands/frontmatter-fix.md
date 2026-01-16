# Frontmatter Fix

Validate and fix frontmatter issues across the vault.

## Instructions

Scan notes for frontmatter issues and offer to fix them automatically.

### Required Frontmatter Fields

Every note should have:
```yaml
---
tags: [tag1, tag2]      # Array format
created: YYYY-MM-DD     # Creation date
updated: YYYY-MM-DD     # Last modification date
---
```

### Optional but Recommended Fields

```yaml
---
type: note | project | moc | documentation | meeting | person
status: seedling | growing | evergreen
parent: "[[Parent Note]]"   # For hierarchical organization
---
```

### Validation Rules

| Field | Rule | Auto-Fix |
|-------|------|----------|
| `created` | Must exist, valid date | Use file creation date |
| `updated` | Should exist, valid date | Use file modification date |
| `tags` | Should be array `[]` format | Convert from string |
| Date format | Must be `YYYY-MM-DD` | Parse and reformat |

### Scan Process

1. **Scope Selection**: Ask user for scope:
   - Entire vault
   - Specific folder (e.g., `03 Growth Mindset/`)
   - Single file

2. **Analysis**: For each file, check:
   - Has frontmatter (starts with `---`)
   - Has valid YAML syntax
   - Has required fields
   - Fields have correct format

3. **Report Issues**: Categorize by severity:
   - 🔴 **Critical**: No frontmatter, invalid YAML
   - 🟡 **Warning**: Missing required fields
   - 🟢 **Info**: Missing optional fields, format suggestions

### Output Format

```markdown
# 📋 Frontmatter Validation Report

**Scope**: [Folder or "Entire Vault"]
**Files Scanned**: [X]
**Issues Found**: [Y]

## Summary

| Issue Type | Count | Auto-Fixable |
|------------|-------|--------------|
| No frontmatter | X | ✅ |
| Missing `created` | X | ✅ |
| Missing `updated` | X | ✅ |
| Invalid date format | X | ✅ |
| Tags not array | X | ✅ |
| Invalid YAML | X | ⚠️ Manual |

## Issues by File

### 🔴 Critical
| File | Issue |
|------|-------|
| `path/file.md` | No frontmatter |

### 🟡 Warnings
| File | Missing Fields |
|------|----------------|
| `path/file.md` | created, updated |

### 🟢 Suggestions
| File | Suggestion |
|------|------------|
| `path/file.md` | Add `type` field |
```

### Auto-Fix Process

When user approves fixes:

1. **Add Missing Frontmatter**:
```yaml
---
tags: []
created: [file creation date]
updated: [file modification date]
---
```

2. **Add Missing Fields**: Insert with sensible defaults

3. **Fix Date Formats**: Parse and reformat to `YYYY-MM-DD`

4. **Convert Tags**:
   - From: `tags: tag1, tag2`
   - To: `tags: [tag1, tag2]`

5. **Update `updated` Field**: Set to today's date when fixing

### Confirmation

Before making changes:
1. Show preview of changes for each file
2. Ask for confirmation: "Fix all X issues?" or "Review one by one?"
3. After fixing, show summary of changes made
4. Offer to update changelog with fixes

## Safety

- Always create content preview before editing
- Never delete existing frontmatter content
- Preserve custom fields not in the standard template
- Report but don't auto-fix invalid YAML (requires manual review)
