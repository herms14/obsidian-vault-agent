# Sample Command Outputs

> Copy these for documentation or use as reference for screenshots

---

## /vault-agent Output

```
╭──────────────────────────────────────────────────────────────────╮
│  🤖 Vault Agent - Hermes Life Knowledge Base                     │
╰──────────────────────────────────────────────────────────────────╯

Welcome! I'm your AI vault maintenance assistant.

┌─────────────────────────────────────────────────────────────────┐
│  📋 Quick Actions                                               │
├──────────────────┬──────────────────────────────────────────────┤
│  /vault-health   │  🏥 Run comprehensive health check           │
│  /update-changelog│ 📋 Document recent changes                  │
│  /orphan-check   │  🔍 Find unlinked notes                      │
│  /frontmatter-fix│  📝 Validate and fix metadata                │
│  /moc-sync       │  🗺️  Update Maps of Content                  │
│  /learning-status│  📚 Check study progress                     │
│  /weekly-review  │  📅 Generate weekly summary                  │
│  /suggest-links  │  🔗 Find connection opportunities            │
│  /quick-capture  │  ⚡ Create new notes quickly                 │
└──────────────────┴──────────────────────────────────────────────┘

⚠️  Alerts:
  • 📥 5 items in inbox need processing
  • 📚 CCSP: 2 tasks behind schedule
  • 🔍 3 new orphan notes detected

What would you like to do?
```

---

## /vault-health Output

```
╭──────────────────────────────────────────────────────────────────╮
│  🏥 Vault Health Report                                          │
╰──────────────────────────────────────────────────────────────────╯

📅 Date: 2026-01-16
📁 Total Notes: 487
🎯 Health Score: 87/100

┌─────────────────────────────────────────────────────────────────┐
│  Summary                                                        │
├──────────────────┬──────────┬───────────────────────────────────┤
│  Category        │  Status  │  Count                            │
├──────────────────┼──────────┼───────────────────────────────────┤
│  Orphan Notes    │    🟡    │  12                               │
│  Broken Links    │    🟢    │  0                                │
│  Frontmatter     │    🟡    │  8 issues                         │
│  Empty Notes     │    🟢    │  2                                │
│  Large Files     │    🟢    │  1 (>100KB)                       │
│  Stale Notes     │    🟡    │  5 (>90 days)                     │
└──────────────────┴──────────┴───────────────────────────────────┘

🔴 Critical Issues (1)
  • Missing frontmatter: inbox/quick-idea.md

🟡 Warnings (3)
  • 12 orphan notes - consider linking to MOCs
  • 5 stale notes with status: active
  • 8 notes with invalid date format

🟢 Suggestions (2)
  • Consider linking [[Kubernetes Security]] → [[CKS Notes]]
  • Archive completed project notes

📋 Recommended Actions:
  1. Run /frontmatter-fix to repair metadata
  2. Run /orphan-check to review unlinked notes
  3. Update stale project notes or archive them
```

---

## /learning-status Output

```
╭──────────────────────────────────────────────────────────────────╮
│  📚 Learning Status Report                                       │
╰──────────────────────────────────────────────────────────────────╯

📅 Date: 2026-01-16
🔥 Study Streak: 7 days

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🎯 CCSP Certification (Active)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📆 Target: April 2026
📍 Current: Week 6 of 12 (Phase 2: Deep Dive)
📊 Progress: ████████░░░░░░░░ 50%

This Week:
  • Hours: 10/12 (83%) ✅
  • Tasks: 8/10 completed
  • Status: 🟢 On Track

Today's Focus (Thursday):
  ☐ Domain 3: Cloud Platform Security - Chapter 7
  ☐ Practice questions: 25 items
  ☐ Review flashcards (15 min)

Domain Mastery:
  ┌────────────────┬────────────┬────────────┐
  │ Domain         │ Progress   │ Confidence │
  ├────────────────┼────────────┼────────────┤
  │ Domain 1       │ ██████████ │ 🟢 High    │
  │ Domain 2       │ ████████░░ │ 🟢 High    │
  │ Domain 3       │ ██████░░░░ │ 🟡 Medium  │
  │ Domain 4       │ ░░░░░░░░░░ │ ⚪ N/A     │
  │ Domain 5       │ ░░░░░░░░░░ │ ⚪ N/A     │
  │ Domain 6       │ ░░░░░░░░░░ │ ⚪ N/A     │
  └────────────────┴────────────┴────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Other Certifications
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  • TOGAF      🟡 Planned    Start after CCSP
  • CKA        🟡 Planned    Kubernetes Admin
  • CKS        ⏸️  Blocked    Requires CKA first

💪 Keep going! You're making great progress!
```

---

## /suggest-links Output

```
╭──────────────────────────────────────────────────────────────────╮
│  🔗 Link Suggestions for [[Kubernetes Security]]                 │
╰──────────────────────────────────────────────────────────────────╯

📄 Analyzing: 03 Growth Mindset/Technical/Kubernetes Security.md
🏷️  Tags: #kubernetes, #security, #containers

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Current Connections
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Links TO (outgoing): 3
  → [[CKS Certification]]
  → [[Container Best Practices]]
  → [[Pod Security Standards]]

Links FROM (incoming): 2
  ← [[MOC - Technical Skills]]
  ← [[Homelab Security]]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🎯 Strong Matches (Score 8+)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

┌─────────────────────────────────────────────────────────────────┐
│  [[Network Policies Deep Dive]]                                 │
│  Score: 9 │ Location: 07 HomeLab Things/                        │
│                                                                 │
│  Why: Shares #kubernetes, #security tags                        │
│       Both discuss pod-level security                           │
│                                                                 │
│  💡 Add in: "Related Security Topics" section                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  [[Falco Runtime Security]]                                     │
│  Score: 8 │ Location: 03 Growth Mindset/                        │
│                                                                 │
│  Why: Keyword match "runtime security"                          │
│       Related CKS exam topic                                    │
│                                                                 │
│  💡 Add in: "Tools" section                                     │
└─────────────────────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 Good Matches (Score 5-7)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  • [[AppArmor Profiles]]      Score: 7  │ Linux security
  • [[Seccomp Configuration]]  Score: 6  │ Syscall filtering
  • [[RBAC Best Practices]]    Score: 5  │ Access control

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Would you like me to add the strong matches to your note?
```

---

## /weekly-review Output

```
╭──────────────────────────────────────────────────────────────────╮
│  📅 Weekly Review: January 10-16, 2026                           │
╰──────────────────────────────────────────────────────────────────╯

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 Week at a Glance
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌────────────────────┬────────────┐
  │ Metric             │ Value      │
  ├────────────────────┼────────────┤
  │ Notes Created      │ 12         │
  │ Notes Modified     │ 34         │
  │ Tasks Completed    │ 18         │
  │ Tasks Remaining    │ 7          │
  │ Study Hours        │ 10.5       │
  │ Study Streak       │ 7 days 🔥  │
  └────────────────────┴────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📝 Notes Activity
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Created This Week:
  ✨ [[CCSP Domain 3 Notes]]           03 Growth Mindset/
  ✨ [[Meeting - Q1 Planning]]         04 Work Notes/
  ✨ [[Kubernetes Network Policies]]   07 HomeLab Things/
  ... and 9 more

Most Active Folders:
  1. 03 Growth Mindset/    │ 15 changes
  2. 07 HomeLab Things/    │ 8 changes
  3. 04 Work Notes/        │ 6 changes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📥 Inbox Status
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Items waiting: 5
  Oldest item: 4 days

  Needs processing:
    • quick-idea-kubernetes.md  → 07 HomeLab Things/?
    • meeting-notes-jan12.md    → 04 Work Notes/
    • book-recommendation.md    → 06 My Readings/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Completed Tasks
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✓ Complete CCSP Domain 2 review
  ✓ Update homelab documentation
  ✓ Process inbox items (partial)
  ✓ Weekly flashcard review
  ... and 14 more

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🎯 Next Week Focus
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Priority:
    1. CCSP Domain 3 completion
    2. Process remaining inbox items
    3. Update project MOC

  Scheduled:
    Mon: Domain 3 study (2 hrs)
    Tue: Practice questions
    Sat: Deep dive session (4 hrs)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💭 Reflection Prompts
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  • What went well this week?
  • What could be improved?
  • What's the ONE thing to focus on?

Great week! Keep the momentum going! 💪
```

---

## Terminal Screenshot Tips

For the best screenshots:

1. **Use a dark terminal theme** (matches Obsidian aesthetic)
2. **Increase font size** slightly for readability
3. **Clear terminal** before running command
4. **Use a clean prompt** like `> ` or `$ `
5. **Capture full output** including the command typed

### Windows Terminal Settings

For consistent look:
```json
{
    "profiles": {
        "defaults": {
            "colorScheme": "One Half Dark",
            "fontSize": 14,
            "fontFace": "Cascadia Code"
        }
    }
}
```
