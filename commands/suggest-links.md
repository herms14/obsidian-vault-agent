# Suggest Links

Analyze a note and suggest connections to other notes in the vault.

## Instructions

Analyze the content of a specified note and find potential connections to other notes based on content similarity, shared topics, and tag relationships.

### Input

User provides:
- A specific note path, OR
- "recent" to analyze recently created notes, OR
- No argument to interactively select

### Analysis Methods

#### 1. Tag-Based Matching
Find notes with similar or related tags:
- Exact tag matches
- Parent/child tag relationships (e.g., `#domain/work` → `#domain/work/projects`)
- Commonly co-occurring tags

#### 2. Keyword Extraction
Extract key terms from the note:
- Technical terms (Kubernetes, Azure, Security, etc.)
- Project names
- Person names
- Concepts and methodologies

Search for these terms in other notes.

#### 3. Folder Proximity
Notes in the same or related folders often connect:
- Same folder = high relevance
- Parent/sibling folder = medium relevance
- Related domain folder = consider

#### 4. Title Similarity
Compare note titles for:
- Shared words
- Similar topics
- Part of a series

#### 5. Explicit References
Find notes that:
- Mention similar topics in content
- Reference the same external resources
- Are part of the same project/initiative

### Scoring System

| Factor | Points |
|--------|--------|
| Exact tag match | +3 |
| Related tag | +1 |
| Keyword match in title | +4 |
| Keyword match in content | +2 |
| Same folder | +3 |
| Related folder | +1 |
| Already linked (existing connection) | -10 |

**Threshold**: Suggest notes with score ≥ 5

### Output Format

```markdown
# 🔗 Link Suggestions for [[Note Name]]

**Analyzed**: [Current Date]
**Note Location**: `path/to/note.md`

---

## Current Connections

This note already links to:
- [[Existing Link 1]]
- [[Existing Link 2]]

This note is linked FROM:
- [[Incoming Link 1]]

---

## 🎯 Strong Matches (Score 8+)

These notes are highly relevant and should probably be linked:

### [[Suggested Note 1]]
**Score**: 9 | **Location**: `folder/`
**Why**: Shares tags `#kubernetes`, `#security`; mentions "container orchestration"
**Suggested Context**: Add in the "Related Topics" section

### [[Suggested Note 2]]
**Score**: 8 | **Location**: `folder/`
**Why**: Same project, related certification domain
**Suggested Context**: Reference in prerequisites section

---

## 🔍 Good Matches (Score 5-7)

Worth considering:

| Note | Score | Reason |
|------|-------|--------|
| [[Note A]] | 7 | Shared tag: `#domain/learning` |
| [[Note B]] | 6 | Keyword: "API security" |
| [[Note C]] | 5 | Same folder |

---

## 💡 Indirect Connections

These don't match directly but might be interesting:

- [[Note X]] - Through [[Intermediate Note]]
- [[Note Y]] - Both relate to [common topic]

---

## 📝 Suggested Additions

To add these links to your note:

```markdown
## Related Notes
- [[Suggested Note 1]] - Container security patterns
- [[Suggested Note 2]] - Prerequisite reading
```

---

## Actions

Would you like me to:
1. Add the strong matches to the note?
2. Analyze another note?
3. Find notes that should link TO this note?
```

### Bidirectional Analysis

Also identify:
- Notes that SHOULD link to this note but don't
- Notes that would benefit from being linked FROM this note
- Potential hub notes that could connect multiple related notes

### Context-Aware Suggestions

When suggesting where to add links:
- "Related Notes" / "See Also" sections
- Within relevant paragraphs
- In frontmatter as `related: [[Note]]`
- As MOC entries

### Batch Mode

If analyzing multiple notes:
```markdown
# 🔗 Batch Link Analysis

## Summary
| Note | Suggestions | Strong Matches |
|------|-------------|----------------|
| [[Note 1]] | 5 | 2 |
| [[Note 2]] | 3 | 1 |

## Quick Wins
These links would add the most value:
1. [[Note A]] ↔ [[Note B]] (score: 12)
2. [[Note C]] ↔ [[Note D]] (score: 10)
```

## Arguments

- `/suggest-links` - Interactive selection
- `/suggest-links path/to/note.md` - Specific note
- `/suggest-links recent` - Analyze notes created in last 7 days
- `/suggest-links orphans` - Find links for orphan notes
