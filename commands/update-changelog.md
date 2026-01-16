# Update Changelog

Update the vault changelog with recent changes.

## Instructions

Update the changelog file at `00 Landing Zone/Vault Changelog.md` with new entries.

### Step 1: Gather Change Information

If the user provides specific changes, use those. Otherwise, ask:
- What changes were made?
- What files were created, modified, or deleted?
- Was anything fixed or improved?

### Step 2: Categorize Changes

Use the Keep a Changelog categories:

| Category | Use When |
|----------|----------|
| **Added** | New files, features, sections, or content |
| **Changed** | Modifications to existing content or behavior |
| **Improved** | Enhancements that make something better |
| **Fixed** | Bug fixes, corrections, error resolutions |
| **Removed** | Deleted files, features, or content |
| **Deprecated** | Features that will be removed in future |

### Step 3: Format Entries

Follow this format for entries:

```markdown
### Added
- Brief description of what was added
  - Sub-detail if needed
  - File path: `folder/filename.md`
```

For fixes, include:
```markdown
### Fixed
- **Issue**: Description of the problem
- **Cause**: What caused it (if known)
- **Fix**: How it was resolved
- **File**: `path/to/file.md`
```

### Step 4: Update the Changelog

1. Read the current changelog file
2. Find or create the section for today's date `## [YYYY-MM-DD]`
3. If today's date section exists, add to the appropriate category
4. If today's date section doesn't exist, create it after the `---` following "How to Use This Changelog"
5. Write the updated changelog

### Step 5: Confirm Changes

Show the user what was added to the changelog and confirm the update was successful.

## Entry Guidelines

- Be specific about file paths
- Use active voice ("Added feature" not "Feature was added")
- Group related changes together
- Include enough detail to understand the change months later
- Don't over-document trivial changes

## Example Entries

```markdown
## [2026-01-16] - Learning System Updates

### Added
- New certification study system for AWS Solutions Architect
  - `00 - AWS SA Study Dashboard.md` - Main hub
  - `01 - AWS SA Study Plan.md` - 12-week plan
  - `02 - AWS SA Study Schedule.md` - Daily breakdown

### Changed
- Updated MOC - Career Development with new certification links
- Reorganized certification folder structure

### Fixed
- **Issue**: Dataview query not showing recent notes
- **Cause**: Date comparison using wrong format
- **Fix**: Changed `date(today)` to `dv.date('today')`
- **File**: `00 Landing Zone/Hermes Life OS.md`

### Improved
- Enhanced frontmatter template with additional metadata fields
- Added quick navigation links to all certification dashboards
```

## Automatic Detection (Optional)

If running after making changes in the same session, Claude can:
1. Review the conversation history for file operations
2. Identify files created, modified, or deleted
3. Suggest changelog entries based on those operations
4. Ask user to confirm before updating

## Important

- Always preserve existing changelog content
- Never overwrite previous entries
- Maintain consistent formatting with existing entries
- Update the "Last Updated" date at the bottom of the file
