# Brain2

A template for a self-maintaining knowledge base that drives work with rich context. Copy it and build your own second brain on top.

![The Second Brain in the centre, with branches to the Constitution, the Knowledge Base, the Manager Skills and the Output Skills and Agents](.github/second-brain.svg)

## What this is

Brain2 is a template for a "second brain" that runs in [Claude Code](https://claude.com/claude-code). You feed it source material, and it compiles that material into a wiki of linked pages that it keeps current itself. Skills and agents then read the wiki before they act, so their work starts from everything the system already knows instead of from a blank prompt.

It has four parts:

- **Constitution** ([`.claude.md`](.claude.md)): the rules the system operates by. It sets the directory layout, who may read and write what, and the conventions every wiki page follows, which is how the system keeps its operating principles intact as it grows.
- **Knowledge base** ([`knowledge_base/`](knowledge_base)): built on [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). `raw/` holds your source documents and is never edited. `wiki/` holds the pages the LLM writes from them, with an index and a change log. Each new source updates and cross-links existing pages, so knowledge compounds over time.
- **Manager skills** ([`.claude/skills/`](.claude/skills)): three skills that run the system.
  - `/architect` owns the structure and the Constitution.
  - `/librarian` ingests sources and maintains the wiki.
  - `/oracle` answers questions from the wiki and never modifies it.
- **Output skills and agents**: workers that turn wiki knowledge into finished work, such as document writers and CRM updaters. These are yours to build. What they do depends on your work, so the template leaves them to you.

## Getting started

You need [Claude Code](https://claude.com/claude-code), either in the Claude desktop app or as the command-line tool.

1. **Make your own copy and open it in Claude Code.** Fork this repo, or clone it and push it to a repository of your own:

   ```bash
   git clone https://github.com/jpchand21/Brain2.git
   ```

   Then open the folder in one of two ways:

   - **Claude desktop app** (easier): open the Code tab and choose the `Brain2` folder.
   - **Command line**: start Claude Code from inside the folder.

     ```bash
     cd Brain2
     ```

     ```bash
     claude
     ```

   Either way, the three manager skills load automatically from `.claude/skills/`.

2. **Add a source.** Put an article, a set of notes or any other document in `knowledge_base/raw/`.

   Adding files by hand is the simplest way to start. You can also build automatic ingestion from wherever your material lives, such as Google Drive, using an MCP connector or another automated method that delivers new documents to `raw/` and triggers the Librarian.

3. **Ingest it.** Ask the Librarian to process the file:

   ```
   /librarian ingest knowledge_base/raw/my-notes.md
   ```

   It writes or updates pages under `knowledge_base/wiki/content/`, links them to related pages, and records the change in `index.md` and `log.md`.

4. **Ask questions.** The Oracle answers from the wiki and cites the pages it used:

   ```
   /oracle what do we know about <topic>?
   ```

5. **Keep it healthy.** Every so often, run a lint to find contradictions, stale claims, orphan pages and missing links:

   ```
   /librarian lint
   ```

6. **Make it yours.** For a new folder, a rule change or your own output skills and agents, go through the Architect so the Constitution stays accurate:

   ```
   /architect
   ```

## Repository layout

```
Brain2/
├── .claude.md               # The Constitution
├── .claude/skills/          # Manager skills (architect, librarian, oracle); your output skills go here too
└── knowledge_base/
    ├── raw/                 # Your source documents (never edited)
    └── wiki/
        ├── index.md         # Catalog of every page
        ├── log.md           # Chronological record of changes
        ├── content/         # Knowledge pages (created on first ingest)
        └── decision_log/    # Why the system is built the way it is
```

The Constitution also sets aside `knowledge_base/outputs/`, `agents/`, `assets/`, `reports/` and `.claude/tasks/` for the output skills and agents you add. They are created when first needed.

## Using this template

This repo is a starting point, not a product. It gives you the structure, the rules and the three manager skills, with a wiki that holds only pages about the system itself. Everything after that is your own: the sources you ingest, the knowledge that builds up, and the output skills and agents you write for your work. Once you copy it, your version and this one go their separate ways.

> [!TIP]
> **The best way to make this your own is to have Claude do it with you.** Open a conversation with `/architect`, describe what you want your second brain to do, and go back and forth until you have a plan you both agree on before anything is changed. Let the Architect draft that plan for you, then have it carry the plan out.
