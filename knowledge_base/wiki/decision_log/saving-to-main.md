# Saving Straight to Main

**Type**: Architecture Decision
**Date**: 2026-12-31
**Status**: Implemented
**Sources**: [[raw/_initialprompt]]

---

## Decision

Finished changes to `knowledge_base/` are committed and pushed straight to `main`.
Changes to the rules (`CLAUDE.md` and `.claude/`) go through a pull request.

---

## Context

By default, a Claude cloud session saves its work to a new branch, and someone has to
open and merge a pull request. For a team sharing one second brain, that means a pull
request for every ingest, and sessions that start without the latest knowledge because
the last changes were never merged.

---

## Options Considered

### Option 1: A pull request for every change
**Pros:**
- Every change is reviewed first

**Cons:**
- Slow for routine ingests, and unmerged work is invisible to the next session

### Option 2: Everything straight to `main`
**Pros:**
- Simplest to follow

**Cons:**
- A mistaken rule change affects everyone at once

### Option 3: Knowledge to `main`, rules by pull request (CHOSEN)
**Pros:**
- `main` is always current, with a history that can be undone
- The few changes that affect how everyone works still get a second look

**Cons:**
- Mistaken knowledge reaches everyone until it is corrected or undone

---

## Consequences

- The Constitution gains section 3.4, and the Librarian's ingest gains a save step.
- This relies on Claude following the rule. A repository that protects `main` on GitHub
  will still refuse the push.
- A team that wants to review every change can have the Architect change section 3.4.

---

## Cross-References

- [[decision_log/initial-system-design]]: The system whose changes this rule saves
- [[decision_log/constitution-filename]]: Why the rule is read in every session
