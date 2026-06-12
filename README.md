# Context Clean

**Claude Code skill for context pollution cleanup.** Extracts critical information to memory BEFORE compaction, so nothing important gets lost.

## The Problem

Long Claude Code sessions accumulate "context pollution":

- Intermediate file versions from repeated edits
- Debugging dead-ends (5 attempts, only the last one worked)
- Overturned decisions and abandoned approaches
- Stale file snapshots replaced by later edits
- Repeated planning/clarification conversations

When the context window fills up, compaction kicks in. But compaction is lossy — it summarizes the conversation and **may drop important details** like bug root causes, open TODOs, or architectural decisions.

## The Solution

`context-clean` runs a 5-phase pipeline BEFORE compaction:

```
Phase 1: AUDIT     → Assess context pollution level
Phase 2: EXTRACT   → Pull out valuable info into 8 categories
Phase 3: PERSIST   → Write to memory files with cross-links
Phase 4: VERIFY    → Validate consistency (no "false memories")
Phase 5: SUMMARIZE → Output a clean summary + compaction advice
```

After running, critical context lives in persistent memory files. When compaction happens (or a new session starts), the memory system auto-recalls everything you need.

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/YOUR_USERNAME/context-clean.git ~/.claude/skills/context-clean
```

Or symlink if you cloned elsewhere:

```bash
ln -s /path/to/context-clean ~/.claude/skills/context-clean
```

## Usage

```
/context-clean
```

That's it. The skill will:

1. **Audit** your current context — shows pollution level (🟢🟡🔴) and what's cluttering things up
2. **Extract** key info into 8 dimensions: decisions, TODOs, bugs, architecture, files, blockers, state, preferences
3. **Persist** to `~/.claude/projects/<project>/memory/` as structured markdown with `[[cross-links]]`
4. **Verify** consistency — catches contradictions before they become "false memories"
5. **Summarize** — gives you a clean snapshot of where you are and what to do next

### When to run it

| Signal | Action |
|--------|--------|
| Same file edited 3+ times | Run it |
| Spent an hour debugging, only last attempt worked | Run it |
| Just finished a feature, about to start the next | Run it |
| Context feels bloated, progress is slowing | Run it |
| About to end a long session | Run it |

### With other ECC skills

```
Feature completed  → /context-clean (lightweight cleanup)
End of day         → /ecc:checkpoint (full project save)
Major milestone    → /ecc:checkpoint + /context-clean
Session end        → /ecc:save-session (complete archive)
```

## What Gets Extracted

### 8 Extraction Dimensions

| Dimension | What's kept | Memory file |
|-----------|------------|-------------|
| **Decisions** | Tech choices + rationale + rejected alternatives | `session-{date}-decisions.md` |
| **TODOs** | Open work items with priority and blockers | `session-{date}-todos.md` |
| **Bugs** | Known unfixed bugs + root cause + fix direction | `session-{date}-bugs.md` |
| **Architecture** | Layer conventions, state management, data flow | `session-{date}-architecture.md` |
| **Files** | Key files changed + nature of change | `session-{date}-files.md` |
| **Blockers** | What's blocking progress + workarounds | (merged into state) |
| **State** | Project snapshot: branch, phase, tech stack | `session-{date}-state.md` |
| **Preferences** | User preferences expressed in session | (merged into state) |

### Cross-Linking

Memory files link to each other with `[[wiki-links]]`:

```
decisions ──→ files ──→ architecture
    │                        │
    └──→ todos ←── bugs ←────┘
```

When a new session recalls one memory, the cross-links pull in the entire network.

## Incremental Merging

Running `context-clean` multiple times in the same session is safe:

- **Run 1**: Creates new memory files
- **Run N**: Incrementally merges — adds new items, updates changed ones, marks obsolete ones with `~~strikethrough~~`
- **Conflict detection**: If new info contradicts old, both are preserved with `<!-- CONFLICT -->` markers for manual resolution
- **Empty categories**: Skipped (no file churn)

## Verification

Phase 4 runs 5 checks before finalizing:

- Cross-link reachability (no dangling `[[links]]`)
- Internal consistency (frontmatter dates, categories, no empty files)
- Cross-file contradiction detection (same fact described differently in different files)
- MEMORY.md index accuracy
- Outputs a pass/⚠️/fail report

## Token Savings

| Session length | Raw context | Extracted essence | Compression |
|---------------|-------------|-------------------|-------------|
| Short (~10 rounds) | ~3K tokens | ~1.5K tokens | ~50% |
| Medium (~30 rounds) | ~15K tokens | ~3K tokens | ~80% |
| Long (~60 rounds) | ~50K tokens | ~5K tokens | ~90% |
| Very long (100+ rounds) | ~120K tokens | ~8K tokens | ~93% |

The real win isn't just compression — it's **never having to re-explain where you left off**.

## File Structure

```
context-clean/
├── README.md     # You are here
├── SKILL.md      # The skill definition (5-phase pipeline, 543 lines)
└── LICENSE       # MIT
```

## Requirements

- Claude Code (any version with memory and skill support)
- No dependencies, no installation, no configuration

## License

MIT — see [LICENSE](LICENSE) for details.

## Related

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code/overview) — Claude Code's rule and skill system
- [Claude Code Memory](https://docs.anthropic.com/en/docs/claude-code/memory) — How persistent memory works
