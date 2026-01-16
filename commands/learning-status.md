# Learning Status

Check study progress and provide learning insights for certifications, courses, or any learning goals.

## Instructions

Generate a comprehensive learning status report by discovering and analyzing learning-related notes in the vault.

### How to Set Up Your Learning Items

This command works best when your learning notes follow a consistent structure. For each certification, course, or learning goal, create notes with these naming conventions:

```
[Topic] Study Dashboard.md    - Main hub with target date, overview
[Topic] Study Schedule.md     - Week-by-week or day-by-day plan
[Topic] Progress Tracker.md   - Hours logged, milestones, scores
[Topic] Notes.md              - Your study notes
```

**Example folder structure:**
```
Learning/
├── AWS Solutions Architect/
│   ├── AWS SA Study Dashboard.md
│   ├── AWS SA Study Schedule.md
│   ├── AWS SA Progress Tracker.md
│   └── Domain Notes/
├── Spanish Language/
│   ├── Spanish Study Dashboard.md
│   └── Spanish Progress.md
└── Piano Practice/
    └── Piano Practice Log.md
```

### Discovery Process

1. **Search for learning notes** using patterns:
   - Files containing "Study Dashboard", "Study Schedule", "Progress Tracker"
   - Files in folders named "Certification", "Learning", "Study", "Course"
   - Notes with tags: `#learning`, `#certification`, `#study`, `#course`
   - Notes with frontmatter: `type: learning` or `status: studying`

2. **Identify active vs planned**:
   - Active: Has recent edits, uncompleted tasks, or `status: active`
   - Planned: Has future start date or `status: planned`
   - Completed: All tasks done or `status: completed`

### Data to Extract

For each learning item found:

1. **From Dashboard/Overview**:
   - Target completion/exam date
   - Current phase or progress percentage
   - Overall status

2. **From Schedule** (if exists):
   - Current week's tasks
   - Completed checkboxes `[x]` vs uncompleted `[ ]`
   - Today's planned activities

3. **From Progress Tracker** (if exists):
   - Hours studied
   - Topic/domain mastery levels
   - Practice scores or milestones

### Output Format

```markdown
# 📚 Learning Status Report

**Date**: [Current Date]
**Active Studies**: [Count]
**Study Streak**: [X] days 🔥

---

## 🔥 Priority Focus: [Most Active Item]

**Goal**: [Certification name / Course completion / Skill level]
**Target Date**: [Date if specified]
**Progress**: [X]% or Week [X] of [Y]

### This Week's Progress
- Tasks: [X]/[Y] completed
- Hours: [X] logged (if tracked)

### Today's Focus
Based on schedule for [Day of Week]:
- [ ] [Task 1]
- [ ] [Task 2]

### Topic/Domain Progress
| Topic | Status | Confidence |
|-------|--------|------------|
| [Topic 1] | ✅ Complete | 🟢 High |
| [Topic 2] | 🔄 In Progress | 🟡 Medium |
| [Topic 3] | ⬜ Not Started | ⚪ N/A |

---

## 📋 Other Learning Items

### [Item 2]
- Status: 🟡 Planned / 🔄 Active / ✅ Complete
- Progress: [Summary]
- Next: [Next action]

### [Item 3]
- Status: ⏸️ Paused
- Note: [Any blockers or dependencies]

---

## 🎯 Recommendations

1. **Today**: [Most urgent task]
2. **This Week**: [Weekly goal]
3. **Habit**: [Consistency tip]

---

💪 Keep going! [Encouraging message based on progress]
```

### Behind Schedule Detection

Flag items as behind if:
- Uncompleted tasks from previous days/weeks
- Target date approaching with low progress
- No activity in past 7+ days on "active" items
- Practice scores below passing threshold

### Recommendations Logic

Based on status, suggest:
- **On Track**: Maintain momentum, preview upcoming topics
- **Slightly Behind**: Focus on high-priority items, catch-up plan
- **Significantly Behind**: Consider adjusting target date, prioritize key areas
- **Ahead**: Deepen knowledge, take practice exams, help others

### No Learning Items Found

If no learning notes are discovered:

```markdown
# 📚 Learning Status

No active learning items found in your vault.

## Get Started

To track your learning with this command:

1. Create a folder for your learning goal (e.g., `Learning/AWS Certification/`)
2. Add a dashboard note with your target date and overview
3. Optionally add a schedule and progress tracker
4. Tag notes with `#learning` or `#certification`

### Quick Templates

Would you like me to create a learning tracker template for:
- [ ] Certification prep
- [ ] Online course
- [ ] Skill development
- [ ] Language learning
```

## Arguments

- `/learning-status` - Full report for all learning items
- `/learning-status [topic]` - Specific topic only (e.g., `/learning-status aws`)
- `/learning-status today` - Just today's tasks across all items
- `/learning-status week` - This week's overview
