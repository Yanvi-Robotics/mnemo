# mnemo

**Search your AI coding conversations from the terminal, even if you forget which tool you used.**

Why did we switch to cursor pagination? The code shows how it works. The conversation where you weighed the alternatives might be in Claude Code, Codex, Cursor or another tool.

mnemo builds a local SQLite search index from the conversation history of [supported tools](#supported-tools). Results are grouped by session, so you can find the discussion behind a decision.

[Install](#install) · [Quick start](#quick-start) · [Search](#search) · [How it works](#how-it-works)

## Install

```bash
# macOS / Linux
brew install Yanvi-Robotics/tap/mnemo

# From source using the original Go module path
go install github.com/Pilan-AI/mnemo@latest
```

> The repository moved from `Pilan-AI` to `Yanvi-Robotics`. The Go module still uses `github.com/Pilan-AI/mnemo`. Existing installations and data in `~/.mnemo` are unaffected.

## Quick start

During setup, mnemo indexes recent sessions first and processes older history in the background. In non-interactive environments, first-run setup also tries to [install integrations](#plugins) and schedule periodic indexing.

```bash
# Index conversations from detected tools
mnemo index

# Find a decision by topic
mnemo search "cursor pagination"
```

Replace `cursor pagination` with a phrase from your own history. If two messages in the same session match, you’ll see one result with a match count and a snippet. Use `mnemo status` to check progress. Run `mnemo index` again to pick up new conversations.

### Pick up where you left off

```bash
# See what you've been working on
mnemo recent --days=7

# Print a summary to use in a new session
mnemo context my-project
```

Replace `my-project` with a project name from `mnemo recent`, or run `mnemo context` without a filter to summarize recent sessions across projects.

## Supported tools

mnemo reads the native storage format of each tool directly. No exports, no copy-paste, no API keys.

| Tool | Format | What it reads |
|------|--------|---------------|
| Claude Code | JSONL | `~/.claude/projects/`, transcripts, XDG paths |
| OpenCode | JSON | `~/.local/share/opencode/` message + session dirs |
| Gemini CLI | JSON | `~/.gemini/sessions/` + new tmp/chats format |
| Cursor | SQLite | globalStorage `state.vscdb` composer data |
| Crush | SQLite | `~/.crush/crush.db` + per-project databases |
| Codex | JSONL | `~/.codex/sessions/` + archived sessions |
| Amp | JSON | `~/.local/share/amp/threads/` with usage ledger |
| Kiro | JSON | globalStorage workspace-sessions |
| Antigravity | JSONL | `~/.gemini/antigravity/code_tracker/` |
| Kilo Code | JSON | VS Code extension `tasks/ui_messages.json` |
| Cline | JSON | VS Code extension `tasks/ui_messages.json` |
| Roo Code | JSON | VS Code extension `tasks/ui_messages.json` |

## Search

`mnemo search` shows up to five matching sessions by default. Add `--limit 10` to see more sessions or `--raw` to see individual messages.

```bash
# Session-grouped results with highlighted snippets
mnemo search "liquid design"

# Token-efficient format for AI context injection
mnemo search "auth flow" --context

# Full JSON for programmatic use
mnemo search "auth flow" --json
```

Results are ranked using a composite score that combines full-text relevance (BM25) with temporal decay — recent sessions naturally surface above older ones. Sessions with more matching messages score higher, and your own messages are weighted above assistant responses, since what you asked reveals more about intent than what the AI answered.

Use `--context` for a short summary you can paste into a coding session, or `--json` to process the results in a script.

## Plugins

To set up integrations after the first run, use the following command.

```bash
mnemo install
```

The installer attempts all of these changes in one run.

- Writes a Claude Code skill to `~/.claude/skills/mnemo/`.
- Configures the MCP server in Claude Desktop and OpenCode, and adds an OpenCode plugin.
- Schedules indexing every 30 minutes with launchd on macOS or a systemd user timer on Linux.

Restart the affected clients to load their updated configuration. The search index is local. If you connect a coding assistant, retrieved snippets can become part of the context that client sends to its model.

## MCP server

For other MCP clients that support stdio, set the command to the path of the `mnemo` executable and the argument to `serve`. The four available tools are `mnemo_search`, `mnemo_context`, `mnemo_recent` and `mnemo_tools`.

## Commands

| Command | What it does |
|---------|-------------|
| `mnemo index` | Index all detected AI tool sessions |
| `mnemo search <query>` | Session-grouped search with intelligent ranking |
| `mnemo recent` | Show recent sessions (default: 7 days) |
| `mnemo context <project>` | Generate project context summary |
| `mnemo status` | Show database stats and background index status |
| `mnemo tools` | List detected AI tools and session counts |
| `mnemo blocks` | Show 5-hour usage blocks with token burn rates |
| `mnemo projects` | Manage tracked project directories |
| `mnemo install` | Install plugins and MCP config |
| `mnemo add <path>` | Index a custom path |
| `mnemo version` | Print version and build info |

## How it works

```mermaid
flowchart TD
    jsonl["JSONL"] --> index
    json["JSON"] --> index
    sqlite["SQLite"] --> index
    index["mnemo index<br/>Parse and group sessions"] --> db[("Local database<br/>SQLite + FTS5")]
    db --> rank["Search and rank sessions<br/>BM25, recency and match bonuses"]
    rank --> cli["Terminal<br/>Snippets, context or JSON"]
    rank --> mcp["MCP server<br/>Connected coding tools"]
    rank --> hook["Prompt hook<br/>Relevant snippets"]

    classDef source fill:#24272d,color:#faf9f6,stroke:#777d86
    classDef stage fill:#121417,color:#faf9f6,stroke:#ff812f,stroke-width:1.5px
    classDef storage fill:#ff812f,color:#101214,stroke:#c6580b
    class jsonl,json,sqlite,cli,mcp,hook source
    class index,rank stage
    class db storage
```

1. `mnemo index` scans each tool's native storage (JSONL, SQLite, JSON)
2. Messages are normalized into `~/.mnemo/mnemo.db` — a single SQLite file with FTS5 full-text search
3. `mnemo search` groups results by session and ranks them using BM25 relevance, recency weighting, match density, and role preference
4. Results adapt to the consumer — compact cards for humans, token-efficient summaries for AI context, full JSON for programmatic access

The database is a single file. Back it up, move it between machines, query it with any SQLite client.

## Technical details

### Search ranking

mnemo doesn't just match keywords — it ranks results using a composite scoring algorithm:

```
FinalScore = (BM25 - densityBonus - userBonus) * temporalDecay
```

| Factor | How it works |
|--------|-------------|
| **BM25** | SQLite FTS5's built-in relevance ranking. Handles term frequency, document length normalization, and inverse document frequency automatically. |
| **Temporal decay** | `e^(-0.03 * daysOld)` — exponential decay so last week's sessions score ~80%, a 30-day-old session ~41%, a 90-day-old session ~7%. Recent decisions surface first. |
| **Match density** | Sessions with multiple matching messages get a bonus (capped at 20 matches to prevent runaway scores from mega-sessions). |
| **User-message preference** | Each matching user message adds a bonus of 0.1, up to 1.0 per session. |

Results are grouped by session, not by message. When you search for "auth flow," you get the 5 most relevant sessions — not 50 scattered messages from the same conversation.

### Context injection

When a prompt hook invokes `mnemo inject`, it reads the prompt from standard input, selects up to five keywords and searches the local index. It returns snippets from up to three matching sessions for the client to use. Choose a mode with `mnemo configure`.

| Command | What the hook returns |
|---------|-----------------------|
| `mnemo configure off` | No automatic context |
| `mnemo configure helper` | Matches for code and debugging prompts |
| `mnemo configure assistant` | Matches for any prompt |

### Database design

Everything lives in a single SQLite file (`~/.mnemo/mnemo.db`) using WAL mode for concurrent reads:

- **FTS5 virtual table** with BM25 ranking — no external search engine needed
- **WAL mode** — multiple readers (MCP servers, CLI) never block each other
- **Read-only mode for hooks** — inject opens the DB without write locks, so it can't be blocked by background indexing
- **Single-writer constraint** (`MaxOpenConns=1`) — prevents "database is locked" errors during indexing
- **Atomic transactions** — each tool's sessions index fully or roll back. No partial writes on interruption.

The database is portable. Copy `~/.mnemo/mnemo.db` to another machine, and all your indexed sessions come with it. Query it with any SQLite client (`sqlite3`, DB Browser, Datasette).

### Zero dependencies at runtime

mnemo is a single static binary. No CGO, no system SQLite, no runtime dependencies.

| Decision | Why |
|----------|-----|
| **Pure-Go SQLite** ([modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite)) | Cross-compiles to every platform without C toolchain. Same SQLite behavior everywhere. |
| **No config files required** | Auto-detects tools by scanning known paths. Works on first run with `mnemo index`. |
| **Local search** | Indexing and terminal search work without an account. Connected clients control how they handle retrieved text. |
| **Scheduled indexing** | Each indexing run exits when complete. Optional scheduling uses launchd or a systemd user timer. |

### Indexer architecture

Each AI tool stores conversations differently. mnemo has 12 dedicated indexers that parse native formats:

```
JSONL parsers   → Claude Code, Codex, Antigravity
JSON parsers    → OpenCode, Gemini CLI, Amp, Kiro, Cline, Roo Code, Kilo Code
SQLite readers  → Cursor, Crush
```

Every indexer:
- Auto-detects the tool's data directory across macOS, Linux, and Windows
- Handles format variations (OpenCode changed their schema twice, Gemini CLI has 3 different path layouts)
- Deduplicates messages by content hash to prevent double-counting
- Normalizes timestamps to UTC
- Runs inside a transaction — either the full session indexes or nothing does

## Platform support

- **macOS** (Apple Silicon + Intel)
- **Linux** (arm64 + amd64)
- **Windows** (amd64)

Built with pure-Go SQLite ([modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite)) — no CGO, no system dependencies. Single binary, runs anywhere.

## Why I built mnemo

I had 89,037 messages scattered across 12 AI coding tools. I could remember debating an architecture choice, but I rarely remembered which tool I’d used that day.

When I knew the file and the exact phrase, `grep` worked well. The harder part was looking across JSONL files, JSON exports and SQLite databases, then piecing the matching messages back together. That’s why I built mnemo around sessions.

— [Raghu Thiyagharajan](https://github.com/0xRaghu)

## Uninstall

If you enabled integrations, disable the scheduled indexer and remove the mnemo entries from your clients first. The commands below only remove the binary and, optionally, the local index and configuration.

```bash
brew uninstall mnemo
# or: rm $(which mnemo)

# Remove indexed data (optional)
rm -rf ~/.mnemo
```

## License

MIT. See [LICENSE](./LICENSE).

---

[Repository](https://github.com/Yanvi-Robotics/mnemo) · [Yanvi Robotics](https://github.com/Yanvi-Robotics) · [Raghu on LinkedIn](https://www.linkedin.com/in/0xraghu/)

---

<div align="center">

*எண்ணென்ப ஏனை எழுத்தென்ப இவ்விரண்டும்*
*- கண்ணென்ப வாழும் உயிர்க்கு.*

Numbers and letters — these two
are the eyes of all who live.

— Thiruvalluvar, Tirukkural 392

</div>
