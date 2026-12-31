# Brain2

A template for a self-maintaining knowledge base that drives work with rich, connected context. Copy it and build your own second brain on top.

![The Second Brain in the centre, with branches to the Constitution, the Knowledge Base, the Manager Skills and the Output Skills and Agents](.github/second-brain.svg)

## What this is

Brain2 is a template for a "second brain" that runs in [Claude Code](https://claude.com/claude-code). You feed it source material, and it compiles that material into a wiki of linked pages that it keeps current itself. Skills and agents then read the wiki before they act, so their work starts from everything the system already knows instead of from a blank prompt. Because the pages are linked to each other, that context is connected as well as rich: an output can draw on how the things you know relate, not only on the facts themselves.

It has four parts:

- **Constitution** ([`CLAUDE.md`](CLAUDE.md)): the rules the system operates by. It sets the directory layout, who may read and write what, and the conventions every wiki page follows, which is how the system keeps its operating principles intact as it grows.
- **Knowledge base** ([`knowledge_base/`](knowledge_base)): built on [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). `raw/` holds your source documents and is never edited. `wiki/` holds the pages the LLM writes from them, with an index and a change log. Each new source updates and cross-links existing pages, so knowledge compounds over time.
- **Manager skills** ([`.claude/skills/`](.claude/skills)): three skills that run the system.
  - `/architect` owns the structure and the Constitution.
  - `/librarian` ingests sources and maintains the wiki.
  - `/oracle` answers questions from the wiki and never modifies it.
- **Output skills and agents**: workers that turn wiki knowledge into finished work, such as document writers and CRM updaters. These are yours to build. What they do depends on your work, so the template leaves them to you.

## Getting started

This runs on [Claude Code](https://claude.com/claude-code), which isn't included in the free Claude plan. There are two ways to pay for it:

- **Pay as you go**: a good way to try this out if you don't have Claude Code yet. Sign in with a [Claude Console](https://platform.claude.com) account and pay only for what you use. This works on your own computer, in the desktop app or the command line, but not in cloud sessions.
- **Subscription**: a Claude plan that includes Claude Code (Pro or higher). This works both on your computer and in the cloud.

Then choose where your second brain will live:

| | [On your computer](#option-a-on-your-computer) | [GitHub and the cloud](#option-b-github-and-cloud-sessions) |
|---|---|---|
| **Best for** | Personal or private material | A team working on one second brain |
| **Your files are kept** | Only on your computer, unless you back them up elsewhere | In a private GitHub repository |
| **Claude works** | On your computer | In a cloud session, on a copy of the repository |
| **Version history** | Only if you set it up, for example [with GitHub](#optional-keep-version-history-on-github) | Yes, every change is recorded and can be undone |
| **You need** | The Claude desktop app or the command line | A GitHub account, a Claude subscription, and a browser, the Claude desktop app or the command line |

> [!NOTE]
> Working on your computer keeps your files off GitHub and off cloud machines, but Claude still has to read a file to work with it, and what it reads is sent to Anthropic. Check the privacy settings on your Claude account, and leave out anything you wouldn't want to send. For company material, use your company's Claude plan.

### Option A: On your computer

1. **Download a copy.** On [this repo's page](https://github.com/jpchand21/Brain2), click **Code**, then **Download ZIP**, and unzip it somewhere you'll find it again.
2. **Open it in Claude Code**, in one of two ways:

   - **Claude desktop app** (easier): open the Code tab, choose to work locally instead of in the cloud, and select the folder. To pay as you go, choose the Claude API account option on the app's sign-in screen, then **Sign in with Claude Console**.
   - **Command line**: go to the folder and start Claude Code.

     ```bash
     cd path/to/your-folder
     ```

     ```bash
     claude
     ```

3. **Back it up.** This folder is the only copy of your second brain, so include it in your normal backups.

You're set up. Skip ahead to [Using your second brain](#using-your-second-brain).

#### Optional: keep version history on GitHub

You can work on your computer and still save every change to a private GitHub repository. That gives you version history and a backup, and it works with either way of paying. The trade-off is that your files are then stored on GitHub too.

Do this instead of downloading the ZIP in step 1:

1. **Create a private repository** from this template, as in [step 1 of Option B](#option-b-github-and-cloud-sessions). You don't need the other Option B steps.
2. **Clone it to your computer.** [GitHub Desktop](https://desktop.github.com) is the easiest way, and it signs you in to GitHub too.
3. **Open the cloned folder in Claude Code**, as in step 2 above. When Claude finishes adding knowledge, it saves the changes to `main` on GitHub.

### Option B: GitHub and cloud sessions

> [!WARNING]
> **Don't use GitHub's Fork button for this.** A fork of a public repository is always public, so anyone could read the notes you add. Step 1 gives you a private copy instead.

If you're setting this up for a team, one person does steps 1 and 2, and then everyone does steps 3 and 4 with their own Claude and GitHub accounts. If you're working alone, skip step 2.

1. **Create a private repository.** On [this repo's page](https://github.com/jpchand21/Brain2), click **Use this template**, then **Create a new repository**, and choose **Private**.
2. **Invite your team.** In the new repository on GitHub, open **Settings**, then **Collaborators**, and add each person.
3. **Connect Claude to GitHub.** Go to [claude.ai/code](https://claude.ai/code), sign in, and follow the prompts to sign in to GitHub and install the Claude GitHub App. Claude needs the app to open a private repository. When GitHub asks which repositories it can use, you can pick just this one.

   On a Claude Team or Enterprise plan, an owner may first have to turn on the GitHub connector under **Organization settings > Connectors**. If the repository belongs to a GitHub organization, one of its owners may have to approve the app.

4. **Check that it works.** Start a cloud session in any of these ways:

   - **Browser** (nothing to install): at [claude.ai/code](https://claude.ai/code), choose your repository in the selector by the message box.
   - **Claude desktop app**: open the Code tab, choose to work in the cloud instead of locally, and select your repository.
   - **Command line**: from a clone of your repository, run `claude --cloud "your message"`.

   Then send this message:

   ```
   /oracle what is in this wiki?
   ```

   It should tell you that the wiki only has pages about the system itself so far.

## Using your second brain

These steps work the same way in both options, except where noted. The three manager skills load automatically from `.claude/skills/`.

1. **Add a source.** Put an article, a set of notes or any other document in `knowledge_base/raw/`.

   - **On your computer**: copy the file into the folder.
   - **In the cloud**: open that folder in your repository on GitHub, click **Add file**, then **Upload files**, and commit to `main`. Then start a new cloud session, so that Claude sees the file.

2. **Ingest it.** Ask the Librarian to process the file:

   ```
   /librarian ingest knowledge_base/raw/my-notes.md
   ```

   It writes or updates pages under `knowledge_base/wiki/content/`, links them to related pages, and records the change in `index.md` and `log.md`. To check that it worked, open `knowledge_base/wiki/index.md`: your new pages should be listed there.

3. **Save the changes.**

   - **On your computer**: there's nothing to do. The files in your folder are already updated. If you [keep version history on GitHub](#optional-keep-version-history-on-github), Claude also saves them to `main` there, as in the cloud.
   - **In the cloud**: Claude saves finished knowledge straight to `main`, the shared version that every new session starts from. There's no pull request to open. It should tell you when it's done. If it says the changes are on another branch, reply "push this to main".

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

Once you're comfortable adding files by hand, you can automate it. Material from somewhere like Google Drive can be delivered to `raw/` through an MCP connector or another automated method, which then triggers the Librarian.

### Working as a team

- **`main` is the single source of truth.** Everyone's sessions start from it and save back to it, and GitHub keeps the full history. To undo something, ask Claude to revert it.
- **Rule changes get a second look.** Changes to the Constitution or the skills affect everyone, so Claude puts those on a branch for a pull request instead. If you'd rather review everything, or nothing, ask the Architect to change the rule.
- **Try not to ingest at the same moment.** Every ingest updates `index.md` and `log.md`. If two people overlap, Claude combines both sets of changes, but taking turns is safer.
- **Choose one person to look after the wiki**, who runs a lint now and then and settles any contradictions it finds.
- **Assume everyone sees everything.** Anyone with access to the repository can read all of it, so leave out anything that only some of the team should see.
- **Mix local and cloud if you like.** Someone who prefers their own computer can clone the repository and work there. The same rule applies: Claude gets the latest version first, and saves back to `main`.

## How the knowledge base works

The knowledge base has three layers, following [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):

1. **Sources** (`knowledge_base/raw/`): the original documents you provide. They are never edited, so every claim in the wiki can be traced back to one of them.
2. **The wiki** (`knowledge_base/wiki/`): markdown pages the Librarian writes from those sources. This is the compiled knowledge that skills and agents read.
3. **The schema** (`CLAUDE.md`): the Constitution, which tells every skill how the wiki is laid out and what the conventions are.

The key idea is that knowledge is compiled once and then kept up to date, not looked up from the sources each time. A new source doesn't get its own isolated summary. It updates the pages that already exist on its topics, adds pages for topics that are new, and is linked into everything related. One source typically touches 10 to 15 pages.

### Pages

Knowledge pages live in `wiki/content/`, one page per topic. A page is one of three types:

- **Entity**: a specific thing, such as a person, project, tool or client.
- **Concept**: an idea, pattern or method.
- **Summary**: a digest of a longer source.

File names are lowercase with hyphens and as specific as possible, for example `react-hooks.md`, not `hooks.md`. Every page follows the same template:

```markdown
# Page Title

**Type**: Entity / Concept / Summary
**Sources**: [[source-file-1]], [[source-file-2]]
**Related**: [[related-page-1]], [[related-page-2]]
**Last Updated**: YYYY-MM-DD

## Overview
A two or three sentence summary.

## Content sections
The detail, organized logically.

## Cross-References
- [[related-page]]: why it's related
```

### Links

Pages point to each other with `[[page-name]]` links. Each page must link to at least two others and be reachable from at least two others or from the index, and each link says why the pages are related. These links are how a skill moves from one topic to the next, so they matter more than where a file sits.

The links are also what make the wiki more than a pile of notes. A skill that starts on one page can follow them to the people, projects and ideas around it, and to the reason each one is connected. So what comes out of the brain is rich in connected context: a document or an update that reflects how a client, a past decision and a current project bear on each other, which no single source says on its own.

### The index

`wiki/index.md` is the catalog of every page, grouped by category with a one-line summary each. It is the entry point for every skill: the Librarian checks it before creating a page so it doesn't write a duplicate, and the Oracle starts every search there.

The index is also what organizes the wiki. `content/` is a flat folder, and the grouping happens in the index's categories, which the Librarian adds as they emerge from what you ingest. Regrouping the index never moves a file, so links don't break as the wiki grows. Subfolders are optional; they mainly help if you browse the files yourself or want to limit a skill to one part of the wiki.

### The log and the decision log

`wiki/log.md` is a dated record, newest first, of every ingest, major update and lint: what was done, which pages were created or changed, and any contradictions found. It shows how the knowledge got to its current state.

`wiki/decision_log/` holds pages about the system itself: why a rule or part of the structure is the way it is. The Architect adds one whenever it makes a significant change.

## How the manager skills work

Three skills run the system. Each has one job and a fixed set of things it may change:

| Skill | Constitution | `raw/` | `wiki/` | Structure |
|-------|--------------|--------|---------|-----------|
| **Architect** | Read and write | Organize only | Read | Changes it |
| **Librarian** | Read | Read | Read and write | No |
| **Oracle** | Read | Read | Read | No |

These boundaries are an honor system. They are written into the Constitution and each skill's instructions. Claude Code loads the Constitution at the start of every session, and each skill is also told to read it before acting. Nothing technically blocks a skill from stepping outside them.

### Architect (`/architect`)

The Architect manages the system itself. It is the only skill that edits the Constitution or changes the directory structure, and it never writes knowledge pages.

- **Updates the Constitution** when a rule needs adding, changing or clarifying.
- **Restructures directories**, then updates the Constitution to match. In `raw/` it may move files around but never change their contents.
- **Adds and retires skills.** A new skill is created in `.claude/skills/` and given its permissions in the Constitution. A retired one is moved to `.claude/skills/archive/` so its history is kept.
- **Settles overlaps** when two skills' responsibilities collide, and writes the ruling into the Constitution.

Every significant decision is recorded in `wiki/decision_log/` with the context, the options considered and the reasoning. The Architect stops and checks with you first when a change would affect several skills, break an existing workflow or risk losing information.

### Librarian (`/librarian`)

The Librarian owns the wiki. It is the only skill that creates, edits or removes knowledge pages, and it has three operations.

**Ingest** turns a source into wiki knowledge:

1. Reads the source in `raw/` and picks out its key topics.
2. Checks the index to see which topics already have pages.
3. Updates existing pages with the new information and creates pages for new topics.
4. Flags anything that contradicts what the wiki already says.
5. Adds links between the pages it touched and related ones.
6. Updates `index.md` and adds an entry to `log.md`.

**Query** answers a question from the wiki, citing the pages it used. If answering produces a useful synthesis that isn't written down anywhere, the Librarian can save it as a new page.

**Lint** is a health check. It looks for:

- pages missing required fields or sources
- broken links and orphan pages
- pages with too few links in or out
- duplicate pages that should be merged
- unresolved contradictions
- an index or log that no longer matches the pages

It reports what it finds and asks whether to fix the issues or let you review them first.

The Librarian works only from your sources and never brings in outside information. It stops and asks you when a source contradicts major existing knowledge, when it would have to delete significant content, or when it isn't sure how to categorize something.

### Oracle (`/oracle`)

The Oracle is the researcher. It is strictly read-only: it answers from what the wiki contains and changes nothing.

1. Starts at the index to find relevant pages.
2. Searches the wiki for keywords and follows links from page to page.
3. Goes back to the original source in `raw/` when it needs more detail.
4. Writes an answer that combines what it found and cites each page.
5. Says plainly what the wiki doesn't cover and suggests sources you could add.

It uses only what is in the knowledge base, never outside facts, so its answers show what your second brain actually knows. It can also use the log to tell you when something was learned and how it has changed.

Both the Oracle and the Librarian can answer questions. Use the Oracle when you only want an answer, and the Librarian when the answer should be able to change the wiki.

### How they fit together

You add a source and the Librarian compiles it into the wiki. The Oracle, and any output skills you build, read the wiki to answer questions and do work. When the Oracle finds a gap, you add a source and the Librarian fills it. When the system itself needs to change, the Architect changes the rules and the structure, and the other skills follow the updated Constitution.

## Repository layout

```
Brain2/
├── CLAUDE.md                # The Constitution
├── .claude/skills/          # Manager skills (architect, librarian, oracle); your output skills go here too
└── knowledge_base/
    ├── raw/                 # Your source documents (never edited)
    └── wiki/
        ├── index.md         # Catalog of every page
        ├── log.md           # Chronological record of changes
        ├── content/         # Knowledge pages (empty until your first ingest)
        └── decision_log/    # Why the system is built the way it is
```

The Constitution also sets aside `knowledge_base/outputs/`, `agents/`, `assets/`, `reports/` and `.claude/tasks/` for the output skills and agents you add. They start out empty.

## About this template

This repo is a starting point, not a product. It gives you the structure, the rules and the three manager skills, with a wiki that holds only pages about the system itself. Everything after that is your own: the sources you ingest, the knowledge that builds up, and the output skills and agents you write for your work. Once you copy it, your version and this one go their separate ways.

> [!TIP]
> **The best way to make this your own is to have Claude do it with you.** Open a conversation with `/architect`, describe what you want your second brain to do, and go back and forth until you have a plan you both agree on before anything is changed. Let the Architect draft that plan for you, then have it carry the plan out.

## License

The template is available under the [MIT License](LICENSE): you can use, change and share it, including for commercial work, as long as you keep the license notice. It covers the template only. The sources, wiki pages and skills you add to your own copy are yours.
