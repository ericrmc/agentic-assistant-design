# Building a Personal Assistant with Claude Code and Obsidian

A personal knowledge system that runs on your laptop. No app to build, no database to manage, no server to maintain. Just an Obsidian vault, a Python daemon, and Claude Code.

## What it does

You write a journal entry. The system reads it and:

- Creates or updates notes for every person you mentioned
- Extracts health observations (sleep, energy, mood) into a running log
- Logs what your kids did, said, or learned
- Links your entry to related notes from weeks ago
- Surfaces a briefing the next morning with your open tasks, deadlines, and news

You dump a meeting note into your inbox via Telegram. The system:

- Classifies it, adds tags and frontmatter
- Files it to the right folder
- Creates person stubs for anyone new
- Links it to existing project and people notes

You don't check in for a week. The system:

- Still runs. Scans news, generates briefings, checks your side projects
- Notices you haven't contacted someone in a while and gently reminds you
- Doesn't nag. Doesn't score you. Just keeps the knowledge base alive

## What it's made of

| Component | Role |
|-----------|------|
| **Obsidian** | The vault. All knowledge lives as markdown files with YAML frontmatter. Synced via iCloud for mobile access. |
| **Claude Code** | The intelligence. A Python daemon invokes Claude to perform background tasks on the vault — triage, enrichment, briefings, news curation. |
| **MemPalace** | Semantic memory. ChromaDB embeddings + a temporal knowledge graph on top of the vault. Lets the daemon find related notes even when they don't share keywords. |
| **Telegram** | The mobile interface. Send notes, ask questions, get briefings — all through a bot. |
| **Git** | Version control for the vault (separate git-dir to avoid iCloud conflicts). The daemon snapshots before every task so you can recover from bad edits. |

## What it costs

Claude Code subscription. That's it. No cloud compute, no API bills, no hosting. Everything runs locally on your Mac. The daemon calls `claude --print` as a subprocess — same billing as using Claude Code interactively.

## Design principles

- **Ambient capture** — Write naturally. The system extracts structure. No forms, no manual tagging, no "fill in these 12 fields."
- **Survives disengagement** — The daemon runs whether you're excited about the system or not. It doesn't need you to show up.
- **Narrative, not metrics** — "Slept badly, up at 3am" not "Sleep quality: 2/10". Especially for family and health.
- **Portable** — Everything is markdown on disk. Grep-able. Git-able. No vendor lock-in beyond Obsidian (which is also just files).
- **Non-deterministic by design** — Multiple enrichment passes catch different themes. The system leans into LLM variability rather than fighting it.

## How to build your own

The companion document **[detailed-design.md](detailed-design.md)** is a complete architectural specification — vault structure, Python package layout, daemon scheduling, task definitions, semantic search integration, and backup strategy.

Hand it to your preferred coding agent (Claude Code, Cursor, Copilot) along with this prompt:

> Build me a personal assistant system based on this design document. Adapt the vault structure, task prompts, and schedules to my life. I'll tell you about my work, family, hobbies, and what I want to track.

The whole system was built in a few sessions. The code is straightforward Python — no frameworks, no dependencies beyond `python-telegram-bot` and `pyyaml`. The real work is in the task prompts, which are just YAML files you can edit without touching code.

## What surprised us

- **Journal enrichment is the killer feature.** Writing freely and having structure emerge is qualitatively different from filling in templates. You write more because there's no friction.
- **People notes compound.** After a few weeks, the system knows your social graph — who you saw, what you talked about, what they like. Gift ideas, conversation starters, and "you haven't caught up with X in a while" just appear.
- **The daemon needs to be idempotent.** It will run the same task twice. Prompts need "don't duplicate" checks. This is a feature — multiple passes catch different things.
- **Wikilinks matter.** The vault is a knowledge graph. Every named entity (person, book, technology, project) should be a node with its own file. Plain text mentions are invisible to the graph.
- **Version control the vault.** The daemon makes unsupervised edits. Without git, a bad enrichment pass can corrupt notes with no recovery path.
