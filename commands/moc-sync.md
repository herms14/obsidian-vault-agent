# MOC Sync

Synchronize Maps of Content (MOCs) with their related notes.

## Instructions

Ensure MOCs are up-to-date with all notes that should be linked from them.

### Vault MOC Structure

| MOC | Location | Covers |
|-----|----------|--------|
| Hermes Life OS | `00 Landing Zone/` | Main dashboard, links to all MOCs |
| MOC - Career Development | `00 Landing Zone/` | Certifications, skills, work |
| MOC - Learning Tracker | `00 Landing Zone/` | TODO, TOLEARN items |
| MOC - Homelab | `00 Landing Zone/` | Infrastructure, services |
| MOC - Personal Wellbeing | `00 Landing Zone/` | Health, relationships |
| MOC - Active Projects | `00 Landing Zone/` | Current initiatives |

### MOC-to-Folder Mapping

| MOC | Source Folders | Tag Patterns |
|-----|----------------|--------------|
| Career Development | `03 Growth Mindset/`, `02 Customers/` | `#domain/work`, `#type/certification` |
| Learning Tracker | `03 Growth Mindset/`, `06 My Readings/` | `#tolearn`, `#status/todo` |
| Homelab | `07 HomeLab Things/` | `#domain/homelab` |
| Personal Wellbeing | `01 Life/` | `#domain/personal` |
| Active Projects | All folders | `#type/project`, `status: active` |

### Sync Process

1. **Select MOC**: User specifies which MOC to sync, or "all"

2. **Scan Source Folders**: Find all notes that SHOULD be in the MOC based on:
   - Folder location
   - Tag patterns
   - Frontmatter `type` field

3. **Check Current Links**: Read MOC and extract all existing `[[links]]`

4. **Compare**: Identify:
   - ✅ Already linked (correct)
   - ➕ Missing links (should add)
   - ❓ Broken links (target doesn't exist)
   - ⚠️ Possibly outdated (file moved/renamed)

5. **Report & Fix**: Show findings and offer to update

### Output Format

```markdown
# 🗺️ MOC Sync Report: [MOC Name]

**Last Synced**: [Date]
**Notes in Scope**: [X]
**Currently Linked**: [Y]
**Coverage**: [Z]%

## Status

### ✅ Correctly Linked ([X])
All good - these notes are properly linked.

### ➕ Missing Links ([Y])
These notes should be added to the MOC:

| Note | Folder | Why Include |
|------|--------|-------------|
| [[New Note]] | `03 Growth Mindset/` | Has #domain/learning tag |
| [[Another Note]] | `03 Growth Mindset/Certifications/` | In certifications folder |

### ❓ Broken Links ([Z])
These links point to non-existent notes:

| Link | Suggestion |
|------|------------|
| `[[Old Note]]` | Remove or create note |

### ⚠️ Review Needed
These might need manual review:

| Note | Issue |
|------|-------|
| [[Maybe Note]] | Tagged but in wrong folder |
```

### Auto-Update Process

When user approves:

1. **Add Missing Links**:
   - Find appropriate section in MOC
   - Add links in consistent format
   - Maintain alphabetical or logical order

2. **Remove Broken Links**:
   - Comment out or remove dead links
   - Note removal in changelog

3. **Update MOC Metadata**:
   - Set `updated` date to today

4. **Generate Changelog Entry**:
   - Document what was added/removed

### Section Detection

When adding links to MOC, detect the right section:
- Look for headers matching note type/domain
- If no matching section, add to "Other" or "Unsorted"
- Offer to create new section if many related notes

### Follow-up

After sync, offer:
1. "View the updated MOC?"
2. "Sync another MOC?"
3. "Update changelog with these changes?"

## Arguments

The skill accepts an optional argument:
- `/moc-sync` - Interactive, asks which MOC
- `/moc-sync career` - Sync MOC - Career Development
- `/moc-sync learning` - Sync MOC - Learning Tracker
- `/moc-sync homelab` - Sync MOC - Homelab
- `/moc-sync all` - Sync all MOCs
