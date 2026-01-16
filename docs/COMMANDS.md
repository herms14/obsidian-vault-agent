# Command Reference

> Complete reference for all Obsidian Vault Agent commands

---

## Overview

All commands can be invoked in two ways:

1. **Slash command**: `/command-name`
2. **Natural language**: "Run a health check on my vault"

---

## `/vault-agent`

**The main menu and orchestrator**

### Usage
```
/vault-agent
```

### What It Does
- Displays all available commands
- Shows quick status of your vault
- Provides contextual suggestions
- Routes to other commands based on input

### Output Example
```markdown
🤖 Vault Agent - Your Knowledge Base

## Quick Actions
| Command | Description |
|---------|-------------|
| /vault-health | Run health check |
| /learning-status | Check study progress |
...

## Alerts
- 📥 5 items in inbox need processing
- 📚 2 study tasks behind schedule
```

---

## `/vault-health`

**Comprehensive vault health analysis**

### Usage
```
/vault-health
```

### What It Checks
| Check | Description |
|-------|-------------|
| Orphan Notes | Notes with no incoming links |
| Broken Links | Links to non-existent notes |
| Frontmatter | Missing or invalid metadata |
| Empty Notes | Notes with no content |
| Large Files | Files > 100KB |
| Stale Notes | Not updated in 90+ days |
| Tag Consistency | Non-standard tag usage |

### Output Example
```markdown
# 🏥 Vault Health Report

**Health Score**: 87/100

## Summary
| Category | Status | Count |
|----------|--------|-------|
| Orphan Notes | 🟡 | 12 |
| Broken Links | 🟢 | 0 |

## Recommendations
1. Link orphan notes to relevant MOCs
2. Fix frontmatter in 3 files
```

### Arguments
- `/vault-health` - Full scan
- `/vault-health quick` - Quick scan (orphans + broken links only)
- `/vault-health folder/path` - Scan specific folder

---

## `/update-changelog`

**Document vault changes**

### Usage
```
/update-changelog
```

### What It Does
1. Asks what changes were made (or detects from session)
2. Categorizes changes (Added/Changed/Fixed/etc.)
3. Formats entries following Keep a Changelog
4. Updates the changelog file

### Categories
| Category | Use When |
|----------|----------|
| Added | New files, features, content |
| Changed | Modifications to existing content |
| Improved | Enhancements |
| Fixed | Bug fixes, corrections |
| Removed | Deleted content |
| Deprecated | Will be removed later |

### Output Example
```markdown
## [2026-01-16] - Daily Updates

### Added
- New project note for Q1 planning
- Meeting notes from team sync

### Fixed
- Broken link in project MOC
```

---

## `/orphan-check`

**Find unlinked notes**

### Usage
```
/orphan-check
```

### What It Does
1. Scans all `.md` files
2. Builds link graph
3. Identifies notes with no incoming links
4. Suggests actions for each orphan

### Exclusions (Not Flagged)
- MOC files
- Dashboard files
- Index files
- Template files

### Output Example
```markdown
# 🔍 Orphan Notes Report

**Orphan Count**: 15 (3.2%)

## High Priority
| Note | Folder | Suggested Action |
|------|--------|------------------|
| [[Project X]] | projects/ | Link from Projects MOC |

## Low Priority
| Note | Suggestion |
|------|------------|
| [[Quick Note]] | Process or delete |
```

---

## `/frontmatter-fix`

**Validate and fix metadata**

### Usage
```
/frontmatter-fix
/frontmatter-fix folder/path
```

### Required Fields
```yaml
---
tags: []           # Array format
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

### What It Fixes
| Issue | Auto-Fix |
|-------|----------|
| No frontmatter | ✅ Adds template |
| Missing `created` | ✅ Uses file date |
| Missing `updated` | ✅ Uses file date |
| Wrong date format | ✅ Reformats |
| Tags as string | ✅ Converts to array |
| Invalid YAML | ⚠️ Reports only |

### Output Example
```markdown
# 📋 Frontmatter Report

**Scanned**: 450 files
**Issues**: 12

## Auto-Fixable (10)
- `notes/idea.md` - Missing created date
- `projects/x.md` - Tags not array

## Manual Review (2)
- `inbox/broken.md` - Invalid YAML syntax
```

---

## `/moc-sync`

**Synchronize Maps of Content**

### Usage
```
/moc-sync
/moc-sync career
/moc-sync all
```

### What It Does
1. Identifies notes that should be in MOC
2. Compares with current MOC links
3. Reports missing and broken links
4. Offers to update MOC

### Arguments
| Argument | Effect |
|----------|--------|
| (none) | Interactive - asks which MOC |
| `career` | Sync career/work MOC |
| `learning` | Sync learning MOC |
| `projects` | Sync projects MOC |
| `all` | Sync all MOCs |

### Output Example
```markdown
# 🗺️ MOC Sync: Career Development

**Coverage**: 85%

## Missing Links (5)
- [[New Certification]] - Has #career tag
- [[Project Notes]] - In projects/ folder

## Broken Links (1)
- [[Old Project]] - File deleted
```

---

## `/learning-status`

**Track study progress**

### Usage
```
/learning-status
/learning-status today
/learning-status ccsp
```

### What It Tracks
- Certification progress
- Study hours vs targets
- Completed vs pending tasks
- Study streaks
- Behind-schedule alerts

### Arguments
| Argument | Effect |
|----------|--------|
| (none) | Full status report |
| `today` | Just today's tasks |
| `week` | This week overview |
| `[cert]` | Specific certification |

### Output Example
```markdown
# 📚 Learning Status

## CCSP (Active)
**Progress**: Week 6 of 12
**This Week**: 8/12 hours (67%)
**Status**: 🟡 Slightly behind

### Today's Focus
- [ ] Domain 3: Chapter 5
- [ ] 20 practice questions
- [ ] Review flashcards

## Study Streak: 5 days 🔥
```

---

## `/weekly-review`

**Generate weekly summary**

### Usage
```
/weekly-review
```

### What It Includes
- Notes created/modified this week
- Inbox items needing processing
- Learning progress summary
- Pending tasks across vault
- Maintenance recommendations

### Output Example
```markdown
# 📅 Weekly Review: Jan 10-16

## Activity
- Notes Created: 8
- Notes Modified: 23
- Tasks Completed: 15

## Inbox Status
📥 3 items waiting (oldest: 5 days)

## Learning
- CCSP: 10/12 hours ✅
- Streak: 7 days 🔥

## Action Items
1. Process inbox
2. Review orphan notes
3. Update project status
```

---

## `/suggest-links`

**AI-powered link recommendations**

### Usage
```
/suggest-links
/suggest-links path/to/note.md
/suggest-links recent
```

### How It Works
1. Analyzes note content
2. Extracts keywords and topics
3. Searches vault for related notes
4. Scores potential connections
5. Suggests where to add links

### Scoring Factors
| Factor | Points |
|--------|--------|
| Same tags | +3 |
| Keyword in title | +4 |
| Keyword in content | +2 |
| Same folder | +3 |
| Already linked | -10 |

### Output Example
```markdown
# 🔗 Suggestions for [[Kubernetes Security]]

## Strong Matches
### [[Container Best Practices]]
**Score**: 9
**Why**: Shares #kubernetes, #security tags
**Add in**: Related Topics section
```

---

## `/quick-capture`

**Rapidly create new notes**

### Usage
```
/quick-capture
/quick-capture "Note Title"
/quick-capture learning "Topic"
```

### Templates
| Type | Template Used |
|------|---------------|
| note | Basic frontmatter |
| learning | Study note with sections |
| project | Project template |
| meeting | Meeting notes |

### Smart Features
- Auto-suggests folder based on content
- Adds appropriate tags
- Links to relevant MOCs
- Sets proper frontmatter

### Arguments
| Argument | Effect |
|----------|--------|
| (none) | Interactive mode |
| `"Title"` | Create with title |
| `learning "X"` | Learning note |
| `inbox` | Quick dump to inbox |

---

## Tips & Tricks

### Chaining Commands
```
"Run health check, then fix any frontmatter issues"
```

### Batch Operations
```
"Check all orphans and suggest links for each"
```

### Scheduled Workflows
- **Daily**: `/learning-status today`
- **Weekly**: `/weekly-review`
- **Monthly**: `/vault-health` + `/moc-sync all`

---

## See Also

- [Installation Guide](./INSTALLATION.md)
- [Customization Guide](./CUSTOMIZATION.md)
- [Main README](../README.md)
