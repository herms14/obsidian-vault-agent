# Learning Status

Check certification study progress and provide learning insights.

## Instructions

Generate a comprehensive learning status report covering all active certifications and study progress.

### Active Certifications

| Certification | Dashboard | Schedule | Progress |
|---------------|-----------|----------|----------|
| CCSP | `03 Growth Mindset/Technical/Security Topics/Certifications/CCSP Certification/00 - CCSP Study Dashboard.md` | `02 - CCSP Study Schedule.md` | `03 - CCSP Progress Tracker.md` |
| TOGAF | `TOGAF Certification/00 - TOGAF Study Dashboard.md` | `02 - TOGAF Study Schedule.md` | `03 - TOGAF Progress Tracker.md` |
| DP-203 | `Azure Data Engineer Certification/00 - DP-203 Study Dashboard.md` | `02 - DP-203 Study Schedule.md` | `03 - DP-203 Progress Tracker.md` |
| CKA | `CKA Certification/00 - CKA Study Dashboard.md` | `02 - CKA Study Schedule.md` | `03 - CKA Progress Tracker.md` |
| CKS | `CKS Certification/00 - CKS Study Dashboard.md` | `02 - CKS Study Schedule.md` | `03 - CKS Progress Tracker.md` |

### Data to Extract

For each active certification:

1. **From Dashboard**:
   - Target exam date
   - Current phase/week
   - Quick stats

2. **From Schedule**:
   - Current week's tasks
   - Completed checkboxes `[x]` vs uncompleted `[ ]`
   - Today's planned activities

3. **From Progress Tracker**:
   - Hours studied this week
   - Domain/topic mastery levels
   - Practice exam scores
   - Behind schedule indicators

### Output Format

```markdown
# 📚 Learning Status Report

**Date**: [Current Date]
**Active Studies**: [Count]

---

## 🔥 Priority Focus: CCSP

**Target Date**: April 2026
**Current Phase**: [Phase X] - [Phase Name]
**Current Week**: Week [X] of 12

### This Week's Progress
- Planned Hours: 12 | Completed: [X] | Remaining: [Y]
- Tasks: [X]/[Y] completed

### Today's Focus
Based on schedule for [Day of Week]:
- [ ] [Task 1 from schedule]
- [ ] [Task 2 from schedule]

### Domain Mastery
| Domain | Status | Confidence |
|--------|--------|------------|
| Domain 1 | ✅ Complete | 🟢 High |
| Domain 2 | 🔄 In Progress | 🟡 Medium |
| Domain 3 | ⬜ Not Started | ⚪ N/A |

### Alerts
- ⚠️ [X] tasks behind schedule
- 💡 Review flashcards due today

---

## 📋 Other Certifications

### TOGAF
- Status: 🟡 Planned
- Progress: Not started
- Prerequisite: None

### CKA
- Status: 🟡 Planned
- Progress: Not started
- Note: Complete before CKS

### CKS
- Status: ⏸️ Blocked
- Prerequisite: Requires active CKA

---

## 📊 Weekly Summary

| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| Study Hours | X | Y | ↑/↓ |
| Tasks Completed | X | Y | ↑/↓ |
| Practice Questions | X | Y | ↑/↓ |

## 🎯 Recommendations

1. **Immediate**: [Most urgent action]
2. **This Week**: [Week goal]
3. **Habit**: [Consistency suggestion]

---

## 💪 Motivation

> [Relevant quote or encouragement based on progress]

Study streak: [X] days 🔥
```

### Behind Schedule Detection

Check for:
- Uncompleted tasks from previous days/weeks
- Study hours below target
- Domains with no progress past due date
- Practice exam scores below threshold

### Recommendations Logic

Based on status, suggest:
- **On Track**: Keep momentum, preview next week
- **Slightly Behind**: Catch-up strategies, prioritize key topics
- **Significantly Behind**: Reschedule plan, focus on high-weight domains
- **Ahead**: Deepen knowledge, extra practice exams

### Follow-up Options

After report, offer:
1. "Mark today's tasks as complete?"
2. "Update progress tracker with study hours?"
3. "Show detailed schedule for this week?"
4. "Open flashcards for [domain]?"

## Arguments

- `/learning-status` - Full report for all certifications
- `/learning-status ccsp` - CCSP only
- `/learning-status today` - Just today's tasks
- `/learning-status week` - This week's overview
