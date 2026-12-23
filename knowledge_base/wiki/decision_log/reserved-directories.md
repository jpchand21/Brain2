# Reserved Placeholder Directories

**Type**: Architecture Decision
**Date**: 2026-07-05
**Status**: Implemented
**Sources**: [[raw/_initialprompt]]

---

## Decision

Keep the four empty top-level/nested directories that had drifted into the
filesystem (`agents/`, `assets/`, `reports/`, `.claude/tasks/`) and formally
document them in the Constitution (§2) as **reserved placeholders** for planned
capabilities, rather than deleting them as stale.

---

## Context

A structure audit found four directories present on disk but absent from the
Constitution's directory structure (§2):

- `agents/` — empty
- `assets/` — empty
- `reports/` — empty
- `.claude/tasks/` — empty

`agents/` in particular looked like a leftover from the earlier "agents → skills"
migration (commit `bbb777a`). The drift left the Constitution and filesystem out
of sync, violating the rule that structure must match the Constitution.

---

## Options Considered

### Option 1: Delete the empty directories
**Pros:**
- Removes apparent dead weight
- Filesystem matches a minimal Constitution

**Cons:**
- Discards intentional forward-planning scaffolding
- Purpose/boundaries would have to be re-litigated later

### Option 2: Keep and document as reserved placeholders (CHOSEN)
**Pros:**
- Establishes purpose and boundaries *before* the directories are populated
- Preserves the user's intended roadmap in a durable, governed location
- Resolves the Constitution/filesystem drift

**Cons:**
- Empty directories remain in the tree until activated

---

## Decision Rationale

The directories represent deliberate roadmap markers, not accidental cruft. Naming
their purpose now keeps future work aligned with the constitutional model and
prevents scope confusion (e.g. `assets/` vs `raw/`, `reports/` vs `outputs/`).

---

## Implementation Details

Documented each directory in Constitution §2 under "Reserved Placeholder
Directories" with its intended purpose and boundary contrasts:

- **`agents/`** — future autonomous agents (automated loops, scheduled jobs,
  multi-step pipelines) that run without direct user invocation, as distinct from
  the user-invoked manager skills in `.claude/skills/`.
- **`.claude/tasks/`** — future task state and queueing (work items, handoffs,
  in-progress tracking) supporting those autonomous agents.
- **`assets/`** — task-assisting resources that are *not* project knowledge
  (presentation/document formats, templates, output styling). Contrast with `raw/`
  and `wiki/`.
- **`reports/`** — Second Brain performance analysis (system health, wiki quality
  trends, ingest coverage). Contrast with `outputs/`, which is produced *for the
  user* rather than *about the system*.

Each directory holds a `.gitkeep` file so that it exists in a fresh copy of the
repository (git does not track empty directories).

Until activated, these hold only the default READ permission; the Architect defines
concrete permissions when each is brought into use.

---

## Consequences

**Positive:**
- Constitution and filesystem are back in sync
- Future capabilities have a pre-defined home and clear boundaries

**Negative:**
- Empty directories persist until their features are built

---

## Related Decisions

- [[decision_log/initial-system-design]]: Deferred autonomous agents, task handoff,
  and output/analysis capabilities — this decision reserves their filesystem homes.
- [[decision_log/constitution-filename]]: Added the `.gitkeep` files that keep these
  directories present in a copy.

---

## Cross-References

- [[log]]: Track when each reserved directory is activated
- [[index]]: See current system state
