## Concept: "Second Brain" — [Your Project Name]

A multi-agent system built around a self-maintaining, wiki-like knowledge
base (following Karpathy's "LLM Wiki" pattern) that Claude Code agents use
to take context-rich actions. "Second Brain" is the casual/working name for
the project as a whole.

### Core components

#### 1. Constitution (lives in CLAUDE.md)
- Rulebook + core principles governing how the whole system operates
- Defines write permissions: who (which agent) can read/write which parts
  of the system
- Enforced/upheld by the Architect agent

#### 2. Knowledge Base (the wiki)
- Based on Karpathy's "LLM Wiki" concept — see:
  https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Three-layer architecture:
  - **Raw sources**: immutable original documents/data (lives in a `raw/`
    folder) — agents read from this but never modify it
  - **The wiki**: LLM-generated/maintained markdown files — summaries,
    entity pages, concept pages, cross-references. Owned entirely by the
    Librarian.
  - **The schema**: CLAUDE.md tells agents how the wiki is structured,
    conventions, and workflows for ingesting/querying/maintaining it
- Core operations: **Ingest** (process new raw sources into the wiki),
  **Query** (search the wiki and synthesize an answer), **Lint** (health
  check — find contradictions, stale claims, orphan pages, missing
  cross-references)

#### 3. Manager Agents
- **Architect** — the overall project manager. Responsible for:
  - Changing file/folder structure as needed
  - "Hiring" and "firing" agents (firing = moving an agent to an archive
    folder where it's no longer active/invoked)
  - Upholding the Constitution so the system operates as intended
- **Librarian** — manages the knowledge wiki per the Karpathy LLM Wiki
  pattern:
  - Reads raw documents from the `raw/` folder
  - Performs knowledge extraction and initial wiki page creation
  - Handles ongoing wiki maintenance: updating existing entries,
    categorizing new knowledge, keeping cross-references current
- **Oracle** — the research/query expert:
  - Researches the wiki to answer questions or act as a thought partner
  - Completes research tasks handed off from other agents (e.g., an
    agent needs context before completing its own task)
- **Analyzer** — *placeholder, to be defined later*

#### 4. Output Agents
- *Placeholder — to be designed and added later*

### Multi-agent coordination

- **Specialized handoff model**: each agent owns a specific task type;
  agents hand off work to each other rather than one agent doing everything
  (e.g., an Output Agent that needs research support posts a task for the
  Oracle rather than doing the research itself)
- **Shared task board**: a shared mechanism where any agent can post a task
  for another agent to pick up (e.g., Output Agent → posts research task →
  Oracle picks it up, researches the wiki, returns findings)
- **Activator skills**: each agent is invoked deliberately via a dedicated
  skill/slash command (e.g., `/writer` invokes the Writer agent every time)
  rather than being triggered automatically — ensures agents run only when
  intentionally called