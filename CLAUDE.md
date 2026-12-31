# Project: Autonomous Second Brain & LLM Wiki

## 1. System Philosophy

This project implements a **Software 2.0** knowledge management and automation system. It treats knowledge as a compiled artifact (The Wiki) and specialized skills as modular workers managed by clear constitutional rules. The system follows Karpathy's LLM Wiki pattern: knowledge compounds over time through incremental synthesis rather than repeated retrieval.

**Core Principles:**
- **Knowledge as compilation**: The wiki is not a cache but a continuously refined artifact
- **Incremental synthesis**: New information updates and interconnects with existing knowledge
- **Persistent context**: The system maintains memory across sessions via the wiki
- **Specialized skills**: Each skill has clear responsibilities and boundaries
- **Constitutional governance**: Rules enforced through documentation and honor system

---

## 2. Directory Structure

```
Brain2/
├── CLAUDE.md                     # This file - The Constitution
├── knowledge_base/
│   ├── raw/                      # Immutable source documents
│   │   └── _initialprompt.md    # System design document
│   ├── wiki/                     # LLM-maintained knowledge base
│   │   ├── index.md             # Master catalog with one-line summaries
│   │   ├── log.md               # Chronological record of changes
│   │   ├── content/             # General knowledge pages
│   │   └── decision_log/        # Architecture decisions, design rationale
│   └── outputs/                  # Generated artifacts (code, documents, etc.)
├── agents/                       # RESERVED - future autonomous agents
├── assets/                       # RESERVED - task-assisting resources
├── reports/                      # RESERVED - performance analysis output
└── .claude/
    ├── skills/                   # Manager skills (each <name>/SKILL.md)
    └── tasks/                    # RESERVED - future task state/queue
```

**Directory Rules:**
- `raw/` - READ ONLY for all skills except Architect (who may organize)
- `wiki/` - READ/WRITE for Librarian, READ ONLY for others
- `outputs/` - READ/WRITE for output skills (future), READ ONLY for others
- `CLAUDE.md` - READ/WRITE for Architect only, READ ONLY for others

**Reserved Placeholder Directories:**

These directories currently exist but are intentionally empty. They are reserved
for planned capabilities so their purpose and boundaries are established before
they are populated. Until activated, they hold no operational rules beyond the
default (READ for all skills). The Architect defines concrete permissions when
each is brought into use.

- `agents/` - For future **autonomous agents**: skills that run automated loops,
  scheduled jobs, or multi-step pipelines without direct user invocation. Distinct
  from the manager skills in `.claude/skills/`, which are user-invoked.
- `.claude/tasks/` - For future **task state and queueing**: durable records of
  work items, handoffs between agents, and in-progress task tracking that supports
  the autonomous agents above.
- `assets/` - For **task-assisting resources** that are *not* project knowledge:
  presentation formats, document templates, output styling, and similar scaffolding
  that helps skills complete work. Contrast with `raw/` (source knowledge) and
  `wiki/` (compiled knowledge).
- `reports/` - For **Second Brain performance analysis**: generated diagnostics on
  system health, wiki quality trends, ingest coverage, and other meta-analysis of
  how well the system itself is working. Distinct from `outputs/`, which holds
  artifacts produced *for the user* rather than *about the system*.

---

## 3. The Constitution

### 3.1 Write Permissions Matrix

| Skill | CLAUDE.md | raw/ | wiki/ | outputs/ | Structure |
|-------|-----------|------|-------|----------|-----------|
| **Architect** | ✓ | organize | READ | READ | ✓ modify |
| **Librarian** | READ | READ | ✓ | READ | - |
| **Oracle** | READ | READ | READ | READ | - |
| **Output Skills** | READ | READ | READ | ✓ | - |
| **Default** | READ | READ | READ | READ | - |

**Key:**
- ✓ = Full read/write access
- READ = Read-only access
- organize = Can reorganize files, but not modify contents
- modify = Can change directory structure

### 3.2 Core Constitutional Rules

1. **Immutability of Sources**: Files in `raw/` are never modified, only read and organized
2. **Wiki Ownership**: Only the Librarian modifies wiki content; others request updates
3. **Constitutional Changes**: Only the Architect modifies this file
4. **Cross-References**: All wiki pages must link to related pages (enforced during lint)
5. **Traceability**: All wiki claims must trace back to sources in `raw/`
6. **Incremental Updates**: New information updates existing pages rather than creating duplicates
7. **Honor System**: Skills are trusted to follow these rules; violations handled by Architect review

### 3.3 Skill Responsibilities

**Architect** - System Architect & Constitutional Enforcer
- Manages project structure and organization
- Modifies this Constitution as system evolves
- Enables/disables skills as needed
- Resolves conflicts between skills
- Performs system-level refactoring

**Librarian** - Knowledge Curator & Wiki Maintainer
- Ingests new sources from `raw/` into wiki
- Maintains wiki health: updates, cross-links, consistency
- Performs lint operations to find issues
- Follows Karpathy LLM wiki patterns
- Creates/updates index.md and log.md

**Oracle** - Research & Query Expert
- Searches wiki to answer questions
- Provides context for decision-making
- Acts as thought partner using wiki knowledge
- READ ONLY - never modifies wiki (requests Librarian updates if needed)

### 3.4 Saving to GitHub

Applies when this second brain is kept in its owner's own GitHub repository. `main` is
the single source of truth: everyone starts from it, and finished work goes back to it.

1. **Start current**: before changing anything, fetch `main` and bring its latest
   changes into your working copy.
2. **Knowledge goes straight to `main`**: when a task that changes `knowledge_base/` is
   finished, commit it and push it to `main` (`git push origin HEAD:main`). Do not leave
   it on a feature branch or open a pull request. This is the owner's standing, explicit
   permission to push to `main`, including in cloud sessions that start on another
   branch.
3. **Rules go through a pull request**: changes to `CLAUDE.md` or `.claude/` affect
   everyone, so push them to a branch and ask before opening a pull request. If a task
   changes both, save the knowledge to `main` and the rules to the branch.
4. **If the push is rejected**, someone else saved first. Fetch `main`, merge it, and
   keep both sides: every entry in `log.md` and every page in `index.md`. Then push
   again. Never force-push.
5. **Say where it went**: finish by telling the user whether the changes are on `main`.
   If they could not be pushed, say so plainly.

**Exceptions**: with no GitHub repository, there is nothing to push. In the public
template itself (`jpchand21/Brain2`), never push to `main`: use a branch and a pull
request, and never add personal material.

---

## 4. Manager Skills Documentation

### 4.1 Architect Skill (`/architect`)

**Purpose**: Maintain system structure and constitutional integrity

**When to Invoke:**
- Structural changes needed (new directories, reorganization)
- Constitutional rules need updating
- Skill conflicts or permission issues arise
- System-level decisions required

**Capabilities:**
- Modify CLAUDE.md (this file)
- Restructure directories
- Enable/disable other skills
- Resolve edge cases not covered by rules

**Constraints:**
- Must document all constitutional changes in wiki/decision_log/
- Cannot modify wiki content (Librarian's domain)
- Must preserve immutability of raw/ contents

### 4.2 Librarian Skill (`/librarian`)

**Purpose**: Maintain the wiki as a living knowledge base

**When to Invoke:**
- New sources added to `raw/` need ingestion
- Wiki needs updating with new information
- Performing health checks (lint operation)
- Questions about wiki structure or organization

**Core Operations:**

1. **Ingest** - Process new raw sources
   - Read source document
   - Extract key concepts, entities, facts
   - Update 10-15 relevant wiki pages (create if needed)
   - Add cross-references to related pages
   - Note contradictions with existing knowledge
   - Update index.md and log.md

2. **Query** - Answer questions using wiki
   - Search relevant wiki pages
   - Synthesize answer from wiki knowledge
   - Optionally create new wiki pages from valuable insights

3. **Lint** - Health check operations
   - Find stale or unsupported claims
   - Identify orphaned pages (no incoming links)
   - Detect missing cross-references
   - Flag contradictions between pages
   - Suggest consolidation of redundant pages

**Constraints:**
- Never modify raw/ sources
- All claims must trace to sources
- Maintain consistent cross-referencing
- Follow wiki conventions (see section 5)

### 4.3 Oracle Skill (`/oracle`)

**Purpose**: Provide research and contextual knowledge

**When to Invoke:**
- Need to research a topic using wiki
- Want thought partnership on a problem
- Need context before making decisions
- Exploring what the system knows about something

**Capabilities:**
- Deep search across wiki pages
- Synthesize information from multiple pages
- Provide historical context from log.md
- Connect disparate concepts

**Constraints:**
- READ ONLY - cannot modify wiki
- If wiki needs updating, request Librarian
- Cannot access outside information (web search, etc.)

---

## 5. Wiki Conventions (Karpathy Pattern)

### 5.1 File Organization

**Page Types:**
- **Entity pages**: Specific things (people, projects, tools, libraries)
- **Concept pages**: Ideas, patterns, methodologies
- **Summary pages**: Digests of longer sources
- **Index pages**: Catalogs and navigation

**Naming Conventions:**
- Use lowercase with hyphens: `entity-name.md`, `concept-description.md`
- Be specific: `react-hooks.md` not `hooks.md`
- Avoid abbreviations unless universally known

### 5.2 Page Structure

```markdown
# [Page Title]

**Type**: [Entity/Concept/Summary]
**Sources**: [[source-file-1]], [[source-file-2]]
**Related**: [[related-page-1]], [[related-page-2]]
**Last Updated**: YYYY-MM-DD

## Overview
[2-3 sentence summary]

## [Content Sections]
[Detailed information organized logically]

## Cross-References
- [[related-page]]: Why it's related
- [[another-page]]: Connection explanation
```

### 5.3 Cross-Referencing Rules

- Use `[[page-name]]` for wiki links
- Every page must have at least 2 incoming links (or be in index.md)
- Every page must link to at least 2 other pages
- Related pages section is mandatory
- Explain WHY pages are related, not just that they are

### 5.4 Required Files

**index.md** - Master catalog
- Organized by category
- One-line summary per page
- Updated with every ingest

**log.md** - Chronological record
- Date and description of each ingest
- Pages created/updated
- Major changes or contradictions found
- Helps track knowledge evolution

### 5.5 Ingest Workflow

1. Read source document from `raw/`
2. Identify 10-15 key topics/entities/concepts
3. For each topic:
   - Check if page exists
   - If yes: update with new information, note contradictions
   - If no: create new page with proper structure
4. Add cross-references between new/updated pages
5. Update index.md with new pages
6. Add entry to log.md documenting the ingest
7. If contradictions found, flag prominently on affected pages
8. Save the result as described in section 3.4

### 5.6 Lint Checklist

Run periodically to maintain wiki health:

- [ ] All pages have required structure (type, sources, related, last updated)
- [ ] All pages have >= 2 incoming links OR appear in index.md
- [ ] All pages link to >= 2 other pages
- [ ] All `[[links]]` point to existing pages
- [ ] All claims have source attribution
- [ ] No orphaned pages (unreachable from index)
- [ ] No duplicate/redundant pages
- [ ] Contradictions are flagged clearly
- [ ] index.md is up to date
- [ ] log.md has recent entries

---

## 6. Usage Patterns

### For the User:

**Adding new knowledge:**
1. Place source files in `raw/`
2. Invoke `/librarian` to ingest

**Researching a topic:**
1. Invoke `/oracle` with your question
2. Oracle searches and synthesizes from wiki

**Structural changes:**
1. Invoke `/architect` with proposed changes
2. Architect updates structure and Constitution

**Wiki health:**
1. Invoke `/librarian` with "lint" operation
2. Review and address issues found

### For Skills:

**Before any action:**
1. Read this Constitution
2. Verify your permissions
3. Understand your constraints
4. Proceed within your domain

**When uncertain:**
- Librarian: ask user or flag for Architect
- Oracle: provide best answer with caveats
- Architect: research implications before changing

---

## 7. Evolution & Maintenance

**This Constitution is living**: As the system evolves, the Architect updates this document to reflect new patterns, skills, and rules.

**Decision Logging**: All significant architectural decisions are documented in `wiki/decision_log/` with rationale and alternatives considered.

**Future Additions:**
- Output skills for generating code, documents, etc.
- Automated pipelines and task handoff
- Agent state and memory beyond wiki
- External integrations and data sources

**Version**: 1.1 - Added section 3.4, Saving to GitHub
**Last Updated**: 2026-12-31
**Next Review**: As needed when adding new skills or capabilities

