# Quick Capture

Quickly create a new note with proper structure and placement.

## Instructions

Help the user quickly capture a new note with appropriate template, frontmatter, and location.

### Initial Questions

Ask the user:
1. **What's the note about?** (title/topic)
2. **What type?** (if not obvious)
   - Note (general)
   - Learning/Study
   - Project
   - Meeting
   - Person
   - Idea/Thought

### Template Selection

Based on type, use appropriate template:

| Type | Template | Default Location |
|------|----------|------------------|
| General Note | Basic frontmatter | `11 Inbox/` |
| Learning | Study note template | `03 Growth Mindset/` |
| Project | Project template | `04 Work Notes/` or appropriate |
| Meeting | Meeting template | `04 Work Notes/` |
| Person | Person template | `02 Customers/` or `01 Life/` |
| Idea | Quick note template | `11 Inbox/` |

### Smart Location Detection

Suggest folder based on content/keywords:

| Keywords | Suggested Folder |
|----------|------------------|
| kubernetes, docker, homelab | `07 HomeLab Things/` |
| ccsp, certification, study | `03 Growth Mindset/Technical/` |
| customer, blackrock, deped | `02 Customers/` |
| personal, life, sophia | `01 Life/` |
| book, reading | `06 My Readings/` |

### Note Templates

#### Basic Note
```markdown
---
tags: []
created: [TODAY]
updated: [TODAY]
---

# [Title]

[Content goes here]

---

## Related
-
```

#### Learning Note
```markdown
---
tags: [learning, tolearn]
created: [TODAY]
updated: [TODAY]
type: note
status: seedling
---

# [Title]

## Overview
[What is this about?]

## Key Concepts
-

## Notes
[Main content]

## Questions
- [ ]

## Resources
-

---

## Related
- [[MOC - Learning Tracker]]
```

#### Project Note
```markdown
---
tags: [type/project]
created: [TODAY]
updated: [TODAY]
type: project
status: active
---

# [Project Title]

## Overview
**Goal**:
**Timeline**:
**Status**: 🟢 Active

## Tasks
- [ ]

## Notes


## Related
- [[MOC - Active Projects]]
```

#### Meeting Note
```markdown
---
tags: [type/meeting]
created: [TODAY]
updated: [TODAY]
type: meeting
attendees: []
---

# Meeting: [Title] - [DATE]

## Attendees
-

## Agenda
1.

## Notes


## Action Items
- [ ]

## Follow-up

```

### Workflow

1. **Gather Info**
   ```
   What would you like to capture?
   > [User provides topic/content]

   What type of note is this?
   > [Note / Learning / Project / Meeting / Idea]
   ```

2. **Suggest Location**
   ```
   Based on "[topic]", I suggest:
   📁 `03 Growth Mindset/Technical/`

   Is this correct? Or specify a different location.
   ```

3. **Create Note**
   - Generate appropriate frontmatter
   - Use matching template
   - Set today's date
   - Add initial content from user

4. **Post-Creation**
   ```
   ✅ Created: [[Note Title]]
   📁 Location: `path/to/note.md`

   Would you like to:
   1. Add this to a MOC?
   2. Create related notes?
   3. Open for editing?
   ```

### Auto-Tagging

Suggest tags based on:
- Folder location → domain tags
- Keywords → topic tags
- Type → type tags

Example:
```
Detected keywords: kubernetes, security
Suggested tags: [kubernetes, security, domain/homelab, tolearn]
```

### Linking Suggestions

After creation, suggest:
- MOCs that should link to this note
- Related existing notes
- Potential parent notes

### Batch Capture

If user has multiple items:
```
I have several things to capture...
```

Enable rapid capture mode:
1. Create all notes in `11 Inbox/`
2. Use minimal template
3. Process/sort later with `/orphan-check`

## Arguments

- `/quick-capture` - Interactive mode
- `/quick-capture "Title"` - Create with specified title
- `/quick-capture learning "Topic"` - Create learning note
- `/quick-capture inbox` - Quick dump to inbox
