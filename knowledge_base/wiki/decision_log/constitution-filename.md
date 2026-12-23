# Constitution Filename and Template Readiness

**Type**: Architecture Decision
**Date**: 2026-12-23
**Status**: Implemented
**Sources**: [[raw/_initialprompt]]

---

## Decision

Name the Constitution `CLAUDE.md` (previously `.claude.md`), and make the repository
work as a template that behaves the same in every copy.

---

## Context

Claude Code loads a file named `CLAUDE.md` at the start of every session. Under the
name `.claude.md` the Constitution was read only when a manager skill was told to
read it, so any other skill or a plain conversation ran without the rules. The
design source ([[raw/_initialprompt]]) also places the Constitution in `CLAUDE.md`.

The repository is meant to be copied. Three things made a copy differ from the
original:

- A personal settings file (`.claude/settings.local.json`) was committed.
- The Constitution described directories that did not exist in a copy, because git
  does not track empty directories.
- The index did not list every page in the wiki.

---

## Options Considered

### Option 1: Keep `.claude.md` and rely on each skill to read it
**Pros:**
- No references to update

**Cons:**
- Every new skill must remember to read the Constitution
- Rules are absent from sessions where no skill is invoked

### Option 2: Rename to `CLAUDE.md` (CHOSEN)
**Pros:**
- The Constitution is in effect in every session without extra steps
- Matches the design source

**Cons:**
- One-time update of every reference to the old name

---

## Decision Rationale

A template should work without the person copying it having to know which files to
load. Automatic loading removes that dependency and keeps the rules in force for
skills that are added later.

---

## Implementation Details

- Renamed `.claude.md` to `CLAUDE.md` and updated references in the skills, the
  wiki and the README.
- Removed `.claude/settings.local.json` from the repository and added a
  `.gitignore` entry so personal settings stay local.
- Added a `.gitkeep` file to `agents/`, `assets/`, `reports/`, `.claude/tasks/`,
  `knowledge_base/outputs/` and `knowledge_base/wiki/content/` so each directory
  exists in a fresh copy.
- Brought `index.md` up to date with all decision log pages.

---

## Consequences

**Positive:**
- The Constitution applies in every session
- The directory structure in a copy matches the Constitution

**Negative:**
- The full Constitution is loaded into every session, including ones that do not
  need it

---

## Related Decisions

- [[decision_log/initial-system-design]]: Established the Constitution as the
  system's rulebook; this decision changes only where it lives.
- [[decision_log/reserved-directories]]: Defined the reserved directories that now
  hold `.gitkeep` files.

---

## Cross-References

- [[log]]: Records when this change was made
- [[index]]: See current system state
