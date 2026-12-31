# Wiki Change Log

**Purpose**: Chronological record of all wiki ingests, updates, and maintenance
**Format**: Newest entries at the top

---

## 2026-12-31 - Finished knowledge now saves straight to main

**Type**: Maintenance
**Operator**: Human (via Claude Code)

**Actions:**
- Added section 3.4, Saving to GitHub, to the Constitution
- Added a save step to the Librarian's ingest

**Pages Created:**
- decision_log/saving-to-main.md: Records the decision

**Pages Updated:**
- index.md: Listed the new page

---

## 2026-12-23 - Constitution renamed to CLAUDE.md; template cleanup

**Type**: Maintenance
**Operator**: Human (via Claude Code)

**Actions:**
- Renamed the Constitution from `.claude.md` to `CLAUDE.md` so Claude Code loads it in every session
- Removed the personal settings file from the repository and added a `.gitignore`
- Added `.gitkeep` files so the reserved directories, `outputs/` and `wiki/content/` exist in a fresh copy
- Replaced machine-specific paths in the manager skills with repo-relative ones

**Pages Created:**
- decision_log/constitution-filename.md: Records the rename and the template cleanup

**Pages Updated:**
- index.md: Listed all decision log pages and corrected the page count
- decision_log/reserved-directories.md: Noted the `.gitkeep` files and removed an outdated remark about the README
- decision_log/initial-system-design.md: Constitution filename

**Notes:**
- Older entries below still refer to `.claude.md`; they are left as written

---

## 2026-12-23 - Renamed context/ to content/

**Type**: Maintenance
**Operator**: Human (via Claude Code)

**Actions:**
- Renamed the general knowledge category and its planned folder from `context/` to `content/`
- Updated references in the constitution, the librarian and oracle skills, the index, and the initial system design decision page

**Notes:**
- The folder had not been created yet, so no pages moved
- Older entries below still refer to `context/`; they are left as written

---

## 2026-07-03 - Wiki Initialization

**Type**: System Setup
**Operator**: Constitution Builder

**Actions:**
- Created wiki foundational structure
- Established index.md and log.md
- Set up category organization (context/, decision_log/)
- Created initial decision log entry for system design

**Pages Created:**
- index.md (this catalog)
- log.md (this log)
- decision_log/initial-system-design.md

**Notes:**
- Wiki follows Karpathy LLM Wiki pattern
- Constitution established in .claude.md
- Ready for first real ingest operation

---

## Log Entry Template

For future entries, use this format:

```markdown
## YYYY-MM-DD - [Brief Description]

**Type**: [Ingest/Update/Lint/Maintenance]
**Operator**: [Skill name or Human]
**Source**: [Source file name if applicable]

**Actions:**
- What was done
- Key operations performed

**Pages Created:**
- page-name.md: Brief description

**Pages Updated:**
- page-name.md: What changed

**Contradictions Found:**
- Description of any conflicts with existing knowledge

**Notes:**
- Additional context or observations
- Patterns noticed
- Issues to address
```

---

## Guidelines for Log Entries

**When to Log:**
- Every ingest operation (new source processed)
- Major updates to existing pages
- Lint operations and their findings
- Structural changes to wiki organization

**What to Include:**
- Clear description of changes
- Which pages affected
- Any contradictions or issues found
- Patterns or insights discovered

**What NOT to Include:**
- Minor typo fixes
- Small formatting changes
- Routine cross-reference additions

**Purpose:**
This log enables:
- Tracking knowledge evolution over time
- Understanding how information compounds
- Finding when specific knowledge was added
- Debugging issues with wiki content
- Learning patterns in knowledge ingestion
