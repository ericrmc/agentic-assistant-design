# Personal Assistant System — Detailed Design

This document is a complete architectural specification for building a personal assistant system using Obsidian, Claude Code, and a Python daemon. It is written to be handed to a coding agent as a build specification.

Everything described here has been built and tested. Adapt the vault structure, task prompts, and schedules to your own life.

---

## System Overview

```
You (journal, inbox, Telegram)
    │
    ▼
Obsidian vault (markdown + YAML frontmatter, synced via iCloud)
    │
    ├── Python daemon (background, runs on schedule)
    │     ├── Invokes Claude Code (`claude --print`) for each task
    │     ├── Builds context from vault index + semantic search
    │     └── Tasks are YAML files: schedule, prompt, allowed tools
    │
    ├── MemPalace (semantic search layer)
    │     ├── ChromaDB embeddings for retrieval
    │     ├── SQLite knowledge graph for relationships
    │     └── MCP server for Claude Code sessions
    │
    ├── Telegram bot (mobile capture + queries)
    │
    └── Git (vault version control, pre-task snapshots)
```

**Key insight:** Claude Code can read and write files on disk. An Obsidian vault is just files on disk. The daemon is just a scheduler that invokes Claude with a prompt and points it at the vault. No API integration needed — Claude Code handles everything through file operations.

---

## Layer 1: The Vault

### Structure

Organise by life domain, not by type. Every note gets YAML frontmatter. The folder names here use numbered prefixes for sort order in Obsidian's file explorer — optional but helpful.

```
vault/
├── 00-inbox/              # Drop zone. Dump anything here.
│                          # Daemon triages: classifies, tags, files,
│                          # splits multi-topic notes automatically.
├── 01-daily/              # Daily briefings + freeform journal entries.
│                          # One file per day: YYYY-MM-DD.md
├── 02-work/
│   ├── {employer}/        # Current employer
│   │   ├── meetings/      # Meeting notes: context, decisions, actions
│   │   └── projects/      # Active work projects
│   ├── _archive/          # Past employers (move folder here on job change)
│   └── technologies/      # Cross-cutting tech topics
├── 03-knowledge/
│   ├── articles/          # Saved articles with summaries
│   ├── books/             # One note per book (status: reading/read/want-to-read)
│   ├── media/             # Films, TV, games (one note per item)
│   ├── topics/            # Topic pages that aggregate backlinks
│   └── ideas/             # Discrete ideas, app concepts, insights
├── 04-personal/
│   ├── family/            # Shared family notes
│   ├── finance/           # Insurance, renewals, deadlines
│   ├── health/            # health-log.md — auto-populated from journal
│   └── hobbies/           # Your interests (one file per hobby)
├── 05-side-projects/      # One page per project: strategy, progress log
├── 06-career/
│   ├── jobs/              # One note per employer: milestones, accolades
│   ├── master-cv.md       # Canonical resume in markdown
│   └── applications/      # Per-job tailored outputs
├── 07-feeds/              # Curated news items (one file per article)
├── 08-stories/            # Creative writing, reference material
├── 09-people/             # ALL people regardless of relationship type
├── _templates/            # Note templates
└── _system/               # Daemon logs, vault index, state files
```

### Frontmatter conventions

Every note has YAML frontmatter:

```yaml
---
type: meeting | article | idea | project | person | technology | journal | feed
tags: [ai, cloud, family, ...]
created: YYYY-MM-DD
related: ["[[note-filename|Display Name]]"]
status: active | archived | actionable
---
```

**Person notes** get expanded frontmatter:
```yaml
relationship: family | friend | colleague | parent-network | acquaintance
birthday: YYYY-MM-DD
contact_frequency: weekly | monthly | quarterly  # optional
```

**Feed notes** use a boolean `read` field:
```yaml
read: false
source: news | horizons
```

### Wikilink format

All filenames are lowercase-hyphenated: `russell-lee.md`, `last-one-laughing-uk.md`.

Links MUST use pipe syntax: `[[jane-smith|Jane Smith]]`, never `[[Jane Smith]]`.

This is critical. Obsidian resolves wikilinks by filename. If your files are `jane-smith.md` but your links say `[[Jane Smith]]`, they resolve to nothing. Every task prompt must include this convention.

### Vault index

The daemon rebuilds a vault index before tasks that need it. The index is a markdown/JSON file listing all notes, their frontmatter, tags, and open action items. This gets injected into task prompts as `${VAULT_CONTEXT}` so Claude knows what exists without reading every file.

Build the index by globbing `*.md` files, parsing YAML frontmatter, extracting `- [ ]` action items, and collecting tag frequencies. Store at `_system/vault-index.json`.

---

## Layer 2: The Daemon

### Python package

```
assistant/
├── __main__.py            # Entry point: --loop, --task, --dry-run
├── core/
│   ├── config.py          # Path resolution from env vars
│   ├── tasks.py           # YAML task loading, schedule checking
│   ├── conditions.py      # Runtime conditions (inbox_has_items, etc.)
│   ├── runstate.py        # Run history: last_run, result, duration
│   └── logging_setup.py   # Stdout + rotating file handler
├── agent/
│   └── runner.py          # build_context(), run_claude(), run_task()
└── integrations/
    ├── obsidian.py        # Vault index rebuild, MemPalace search, theme extraction
    └── telegram.py        # Bot polling, commands, Claude Q&A
```

### Execution model

```bash
# Primary: daemon loop (Telegram every 60s, tasks every N minutes)
python -m assistant --loop [MINUTES]

# Single task
python -m assistant --task inbox

# Auto-select eligible tasks and run once
python -m assistant

# Preview rendered prompts
python -m assistant --task briefing --dry-run
```

The main loop:

1. Load all task YAML files from `tasks/`
2. Evaluate which are eligible (schedule rules + run frequency + conditions)
3. For each eligible task:
   a. Take a vault git snapshot
   b. Rebuild vault index (if task requires it)
   c. Query semantic search for relevant context
   d. Render the task prompt with context variables
   e. Invoke `claude --print --model sonnet --allowedTools "..." -p "..."`
   f. Record result (success/failed, duration) in state file
4. Sleep, repeat

**Important details:**
- Lockfile prevents concurrent daemon instances
- `caffeinate -s` keeps Mac awake in loop mode
- Telegram polling runs on a separate daemon thread
- Tasks are loaded fresh each cycle — edit YAML, no restart needed
- The agent process runs with restricted tools: `--allowedTools "Read Edit Write Glob Grep"` and `--add-dir` for both the vault and assistant directories. No shell access, no git, no network — file operations scoped to those paths only.

### Task YAML format

```yaml
name: journal-enrich
description: Extract people, health, milestones from journal entries
enabled: true
run_frequency: unlimited | daily | hourly   # how often the task may run

schedule:
  rules:
    - hours: "22-23"              # 24h ranges
    - hours: "6-9"                # multiple windows = fallbacks
    - weekdays: "1-5"            # 1=Mon, 7=Sun
    - monthdays: "1"             # 1st of month
  priority: 15                    # lower = higher priority

requires:
  online: false                   # network check
  index: true                     # rebuild vault index first
  conditions: [inbox_has_items]   # runtime conditions

timeout: 420                      # seconds before killing Claude
allowed_tools: "Read Edit Write Glob Grep"

prompt: |
  You are the assistant daemon. Act autonomously...
  
  CURRENT VAULT INDEX:
  ${VAULT_CONTEXT}
  
  MEMPALACE SEMANTIC SEARCH RESULTS:
  ${MEMPALACE_CONTEXT}
  
  {task-specific instructions}
  
  Vault root: ${VAULT_DIR}
```

### Context variables

The runner builds a variable dict and substitutes `${VAR}` in the prompt:

| Variable | Source |
|----------|--------|
| `TODAY` | `date.today().isoformat()` |
| `TARGET_DATE` | Today, or tomorrow if after 8pm (for briefings) |
| `VAULT_DIR` | Vault root path |
| `VAULT_CONTEXT` | Rendered vault index |
| `MEMPALACE_CONTEXT` | Semantic search results (pre-matched to task content) |
| `INBOX_DIR`, `INBOX_FILES`, `INBOX_COUNT` | Inbox state |
| `BRIEFING_FILE` | Path for today's daily note |
| `ASSISTANT_DIR` | Project root |

### Semantic context

Before each task, the daemon queries MemPalace for relevant vault notes. The approach differs by task:

**Journal enrichment:**
1. Read last 3 daily notes
2. Trim to just Yesterday + Journal sections (drop system-generated briefing content)
3. Send trimmed text to Claude Haiku for theme extraction (5-8 short phrases)
4. Search MemPalace for each phrase
5. Concatenate results as `MEMPALACE_CONTEXT`

**Inbox triage:**
1. Read each inbox file
2. Search MemPalace for each file's content
3. Concatenate results

If Haiku times out, fall back to raw text chunking. If individual MemPalace searches fail, log errors loudly but continue with partial results.

---

## Layer 3: Task Catalogue

### Inbox triage

**Schedule:** Every cycle, gated on `inbox_has_items` condition.

Reads `00-inbox/`, classifies each note, adds frontmatter, files to the correct folder. Splits multi-topic notes. Creates person stubs for anyone mentioned. The prompt includes the full filing taxonomy so Claude knows where everything goes.

The daemon pre-filters inbox files younger than 120 seconds (files still being written) before passing them to the agent. Only aged files appear in the task's `${INBOX_FILES}` variable.

### Daily briefing

**Schedule:** Daily, morning hours.

Generates `01-daily/YYYY-MM-DD.md` with sections: Yesterday (recap of prior journal), Work (open actions), Personal (actions), Upcoming (deadlines within 14 days), News (top 3 unread feeds), Projects (side project status), Reconnect (overdue contact cadence).

Critical rule: if the file already exists with a `## Journal` section, preserve that content. Only update above it.

### Journal enrichment

**Schedule:** Evening + morning windows. `run_frequency: unlimited` so both windows fire.

Reads last 7 daily notes. For each journal entry, extracts:
- **People** — creates/updates person notes with dated interactions
- **Health** — appends to health log (narrative, not scores)
- **Child observations** — scrapbook-style entries
- **Technologies** — creates/updates tech notes
- **Books/media** — creates notes, updates watchlist
- **Cross-references** — adds backlinks between related notes
- **Patterns** — themes mentioned 3+ times get topic pages

Multiple passes are intentional. LLM extraction is non-deterministic — a second pass catches things the first missed. Prompts include "don't duplicate" checks for idempotency.

### News curation

**Schedule:** Midday + evening.

Reads an RSS feed URL list. Fetches, filters by relevance to configured interests, creates one vault note per item in `07-feeds/` with summary and relevance note. Marks as `read: false`.

### Horizons (broad interest)

**Schedule:** Weekends.

Like news but for non-professional content: books, philosophy, science, geopolitics, culture. Separate task so the tone and sources differ.

### Pulse (side project check)

**Schedule:** Sundays.

For each project in `05-side-projects/`: reads the vault note, checks git log for recent commits, scans daily notes for mentions. Updates progress log. Nudges gently if idle >14 days, notes dormancy at >60 days. Never guilt-inducing.

### Links (vault maintenance)

**Schedule:** Sundays + 1st of month.

Scans the vault index for: orphan notes (no backlinks), implicit references (title mentions without wikilinks), popular tags without topic pages. Adds links conservatively, logs uncertain suggestions to `_system/link-suggestions.md`.

### Doc-drift (documentation maintenance)

**Schedule:** Sundays + 1st of month.

Compares design docs against the actual codebase and vault structure. Checks for folder mismatches, missing tasks in the catalogue, stale architecture claims, and divergence between internal and distribution docs. Writes findings to a drift report file — does not modify any docs itself.

---

## Layer 4: Semantic Search (MemPalace)

MemPalace provides semantic retrieval on top of the vault. Without it, the daemon can only find notes by exact keyword match or folder location. With it, a journal entry about "feeling overwhelmed by the house renovation" can surface a note from three months ago about "stress management approaches" even though they share no words.

### Setup

```bash
pip install mempalace
mempalace init
mempalace mine ~/path/to/vault --wing my-vault
```

### MCP integration

Register as a Claude Code MCP server so it's available in all sessions:

```bash
claude mcp add mempalace -- python -m mempalace.mcp_server
```

### Rooms

MemPalace organises notes into "rooms" defined in `mempalace.yaml` at the vault root:

```yaml
wing: my_vault
rooms:
- name: meetings
  folders: [02-work/employer/meetings]
  keywords: [meeting, call, discussed]
- name: people
  folders: [09-people]
  keywords: [person, contact, friend, family]
- name: daily
  folders: [01-daily]
  keywords: [journal, briefing, daily]
# ... etc
```

### Daemon integration

The daemon calls `mempalace search` as a subprocess for context retrieval, and `mempalace mine` for incremental re-indexing after vault changes. Both are gated with timeouts and error handling.

---

## Layer 5: Telegram

A Telegram bot provides mobile access. Polling runs on a daemon thread every 60 seconds.

### Commands

| Command | Action |
|---------|--------|
| `/status` | Show last run times and results from state file |
| `/actions` | List open `- [ ]` items from vault index |
| `/briefing` | Send today's briefing content |
| `/news` | List recent unread feed items |
| `/people` | Show people with upcoming birthdays or overdue contact cadence |
| `/health` | Show recent health log entries |
| `/help` | Show available commands |

### Note capture

Any non-command message is saved to `00-inbox/` as a markdown file with `source: telegram` in frontmatter. URLs are fetched and summarised. The inbox task picks them up on the next cycle.

### Questions

Messages that look like questions (start with interrogative words, end with `?`) are routed to Claude for a vault-aware answer, with the response sent back via Telegram.

---

## Vault Backup

The vault lives in iCloud, which has opaque and unreliable versioning. Since the daemon makes unsupervised edits, independent version control is essential.

### Git with separate git-dir

```bash
git init --separate-git-dir ~/.vault-git ~/path/to/vault
```

This puts the git database outside iCloud (no sync conflicts) while the vault stays in iCloud as normal. Only a tiny `.git` pointer file lands in the vault directory.

### Pre-task snapshots

The daemon auto-commits all vault changes before each task:

```python
def vault_snapshot(label: str):
    env = {"GIT_DIR": str(VAULT_GIT_DIR), "GIT_WORK_TREE": str(VAULT_DIR)}
    subprocess.run(["git", "add", "-A"], env=env)
    result = subprocess.run(["git", "diff", "--cached", "--quiet"], env=env)
    if result.returncode != 0:
        subprocess.run(["git", "commit", "-m", f"auto: pre-{label}"], env=env)
```

This runs in the Python daemon process, not in the Claude agent. The agent has no git access — only file read/write tools.

### Recovery

```bash
alias vgit='GIT_DIR=~/.vault-git GIT_WORK_TREE=~/path/to/vault git'
vgit log --oneline              # see history
vgit diff HEAD~1                # see last task's changes
vgit checkout HEAD~1 -- file    # recover a specific file
```

### Offsite backup

Sync the git database to S3 (not GitHub — the vault contains sensitive personal information):

```bash
aws s3 sync ~/.vault-git s3://your-bucket/vault-git/ --sse
```

---

## Lessons Learned

**Things that worked immediately:**
- Journal enrichment. Writing freely and having structure emerge is the core value proposition.
- Person notes compounding over time. After a few weeks, gift ideas, conversation topics, and reconnection prompts appear automatically.
- Telegram as inbox. Dumping thoughts from your phone into the triage system has near-zero friction.

**Things that needed iteration:**
- Wikilink format. LLMs default to `[[Display Name]]` when files are `display-name.md`. Every task prompt needs explicit instructions to use `[[filename|Display Name]]` pipe syntax.
- Theme extraction for semantic search. Sending the full daily note (including system-generated briefing) to Haiku produced diluted themes. Trimming to just the journal and yesterday sections was a significant improvement.
- Subprocess timeouts. Claude CLI cold-starts can be slow. 30 seconds is too tight; 60 seconds is safe.
- Idempotency. The daemon runs tasks multiple times. Every task prompt needs "check before creating" and "don't duplicate" instructions. This is a feature (multiple passes catch different things) but the prompts must be designed for it.

**Architecture decisions worth noting:**
- YAML task files, not code. Anyone can read, copy, and modify a task. The barrier to adding a new capability is writing a prompt, not writing Python.
- Restricted tool access. Agent tasks get `Read Edit Write Glob Grep` only. No shell, no git, no network. The blast radius of a bad task is limited to file edits, which are version-controlled.
- Separate git-dir for iCloud vaults. Avoids the well-known `.git` + cloud sync corruption issue.
- Non-deterministic enrichment. Multiple passes with different LLM temperatures/contexts catch different connections. Design for this rather than fighting it.

---

## Bootstrap Guide

Step-by-step setup for building your own instance of this system.

### 1. Install Obsidian

Download from [obsidian.md](https://obsidian.md). Create a new vault (or point to an existing one). If you want mobile access, place the vault inside iCloud Drive:

```
~/Library/Mobile Documents/iCloud~md~obsidian/Documents/my-vault/
```

Symlink for convenience: `ln -s ~/Library/Mobile\ Documents/iCloud~md~obsidian/Documents/my-vault ~/Documents/my-vault`

### 2. Create vault folder structure

```bash
cd ~/Documents/my-vault
mkdir -p 00-inbox 01-daily 02-work/{employer}/meetings 02-work/{employer}/projects 02-work/_archive 02-work/technologies
mkdir -p 03-knowledge/{articles,books,media,topics,ideas} 04-personal/{family,finance,health,hobbies}
mkdir -p 05-side-projects 06-career/{jobs,applications} 07-feeds 08-stories 09-people
mkdir -p _templates _system
```

Replace `{employer}` with your current employer's folder name (lowercase-hyphenated).

### 3. Set up Python environment

```bash
cd ~/Development/assistant   # or wherever you clone/create the project
uv venv
source .venv/bin/activate
uv pip install pyyaml python-telegram-bot
```

### 4. Install MemPalace

```bash
uv tool install mempalace
mempalace init
mempalace mine ~/Documents/my-vault --wing my-vault
```

Register as a Claude Code MCP server:

```bash
claude mcp add mempalace -- python -m mempalace.mcp_server
```

Configure rooms in `mempalace.yaml` at your vault root (see the MemPalace section above for the format).

### 5. Set up vault git backup

```bash
git init --separate-git-dir ~/.vault-git ~/Documents/my-vault
echo ".git" >> ~/Documents/my-vault/.gitignore
cd ~/Documents/my-vault && GIT_DIR=~/.vault-git GIT_WORK_TREE=. git add -A && GIT_DIR=~/.vault-git GIT_WORK_TREE=. git commit -m "initial vault"
```

Add an alias for convenience:

```bash
echo "alias vgit='GIT_DIR=~/.vault-git GIT_WORK_TREE=~/Documents/my-vault git'" >> ~/.zshrc
```

### 6. Environment variables

Set these in your shell profile or a `.env` file loaded by the daemon:

| Variable | Purpose |
|----------|---------|
| `VAULT_DIR` | Absolute path to your vault |
| `ASSISTANT_DIR` | Absolute path to the assistant project |
| `VAULT_GIT_DIR` | Path to the separate git-dir (e.g. `~/.vault-git`) |
| `MEMPALACE_BIN` | Path to the `mempalace` binary (or leave unset if on `$PATH`) |
| `TELEGRAM_BOT_TOKEN` | Bot API token (optional — see step 7) |
| `TELEGRAM_CHAT_ID` | Your authorised chat ID (optional — see step 7) |

### 7. Telegram bot (optional)

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. `/newbot` — follow the prompts, save the token
3. Message your new bot, then use the Telegram API to find your chat ID: `curl https://api.telegram.org/bot<TOKEN>/getUpdates`
4. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in your environment

### 8. Create seed files

- **`_system/feeds.txt`** — one RSS/Atom URL per line. These are read by the news task.
- **`_system/assistant-profile.md`** — the horizons task reads this to learn your interests over time. Start with a few bullet points under `## Recurring Interests` and `## Feed Engagement`. The system updates this dynamically based on what you read and engage with.

### 9. Customise task YAML files

Copy the task YAML files and edit the prompts to match your life. See the Personalisation section below for what to change.

### 10. Run the daemon

```bash
.venv/bin/python -m assistant --loop 60    # Telegram every 60s, tasks every 60 minutes
.venv/bin/python -m assistant --task inbox  # test a single task
.venv/bin/python -m assistant --dry-run     # preview prompts without calling Claude
```

---

## Personalisation

The task YAML prompts contain personal details that make the system useful. When adapting this for yourself, the receiving agent should ask the user these questions before customising the tasks:

### Questions to ask

1. **Identity:** What's your name? Where do you live?
2. **Family:** Who are your family members? (Names, relationships — e.g. partner, children, parents.) These get referenced in journal enrichment, briefings, and inbox triage.
3. **Work:** What do you do? Employer name? What should the work folder be called? (e.g. `02-work/acme/`)
4. **Hobbies:** What are your hobbies and interests? (These determine filing rules in inbox triage and enrichment targets in journal-enrich.)
5. **Side projects:** Do you have side projects? Names and git repo paths? (Used by the pulse task.)
6. **News interests:** What professional topics should the news task track? (e.g. AI, geospatial, cloud, specific frameworks.)
7. **Horizons interests:** What broader interests should seed the horizons task? (e.g. philosophy, stoicism, geopolitics, books, architecture.) These are a starting point — the system adjusts dynamically via `_system/assistant-profile.md` based on engagement.
8. **Telegram:** Do you want Telegram integration? (If yes, guide through BotFather setup above.)

### What to change in each task

| Task | What's personalised |
|------|-------------------|
| **inbox** | Filing paths (employer folder), family member names in enrichment rules, hobby list for routing |
| **briefing** | Family member filenames for daily context, activity examples |
| **journal-enrich** | Family member names for extraction, employer/project folder paths, hobby categories |
| **news** | Interest filters (topics, technologies, frameworks) |
| **horizons** | All interest categories and seed topics, location for cultural events, family member names for activity suggestions |
| **pulse** | Side project names and repo paths |
| **links** | Generally generic — no personalisation needed |
| **doc-drift** | Generally generic — no personalisation needed |

### The assistant-profile feedback loop

The horizons task reads `_system/assistant-profile.md` before each run. It checks which feed items you've marked as read and adjusts its selections accordingly. Over time, the system learns your preferences without you configuring anything — you just read what interests you and ignore what doesn't. Seed it with initial interests, then let it evolve.
