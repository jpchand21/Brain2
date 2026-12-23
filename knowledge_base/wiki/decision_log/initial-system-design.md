# Initial System Design

**Type**: Architecture Decision
**Date**: 2026-07-03
**Status**: Implemented
**Sources**: [[raw/_initialprompt]]

---

## Decision

Build "Second Brain" as a multi-skill system around a self-maintaining wiki knowledge base following Karpathy's LLM Wiki pattern.

---

## Context

Need a system that:
- Maintains persistent knowledge across sessions
- Enables specialized agents to produce outputs using rich context
- Compounds knowledge over time rather than retrieving raw documents repeatedly
- Keeps things simple initially while allowing future expansion

---

## Options Considered

### Option 1: Traditional RAG System
**Pros:**
- Well-established pattern
- Simple to implement
- Many examples available

**Cons:**
- No knowledge compounding
- Repeated retrieval of same information
- No synthesis or connection building
- Context doesn't improve over time

### Option 2: Agent Files + Activator Skills
**Pros:**
- More modular
- Could reuse agent definitions across contexts
- Flexible for complex composition

**Cons:**
- Added complexity layer
- Unnecessary for current use case
- Harder to maintain

### Option 3: Skills-Based with Wiki (CHOSEN)
**Pros:**
- Simple and direct
- Knowledge compounds incrementally
- Skills are just prompts (no extra layer)
- Follows proven Karpathy pattern
- Easy to use via CLI

**Cons:**
- Less flexibility for complex pipelines (for now)
- Manual invocation required initially

---

## Decision Rationale

Chose **Option 3** because:

1. **Simplicity**: Skills map directly to manager roles, no intermediary layers
2. **Knowledge Compounding**: Wiki enables persistent, evolving context
3. **Proven Pattern**: Karpathy's approach has demonstrated success
4. **Appropriate Complexity**: Not over-engineering for current needs
5. **Easy Extension**: Can add pipelines/automation later without major refactor

---

## Implementation Details

**Core Components:**
- Constitution in .claude.md (rules, permissions, workflows)
- Self-maintaining wiki (index, log, cross-referenced pages)
- Manager skills: Architect, Librarian, Oracle

**Deferred for Later:**
- Automated task handoff between skills
- Agent state/memory beyond wiki
- Output generation skills
- Pipeline automation

---

## Consequences

**Positive:**
- Clear separation of concerns
- Constitutional governance prevents chaos
- Knowledge quality improves over time
- Simple mental model for users

**Negative:**
- Manual invocation required (mitigated: can automate later)
- Honor system for permissions (acceptable: LLMs follow clear rules well)
- No agent memory beyond wiki (acceptable: wiki is sufficient for now)

**Neutral:**
- Need to develop patterns for skill usage
- Will learn what works through usage

---

## Related Decisions

- Skills vs Agent Files: Choose skills for simplicity
- Task Handoff: Deferred for future implementation
- Wiki Structure: Follow Karpathy pattern with content/, decision_log/

---

## Review & Evolution

**Next Review**: After first real usage and ingest operations
**Success Criteria**:
- Can successfully ingest sources into wiki
- Skills operate within their boundaries
- Knowledge is discoverable and useful
- System feels natural to use

**Potential Changes**:
- Add output generation skills when needed
- Implement pipelines if patterns emerge
- Adjust permissions if conflicts arise
- Expand wiki organization as categories emerge

---

## Cross-References

- [[log]]: Track implementation timeline
- [[index]]: See current system state
