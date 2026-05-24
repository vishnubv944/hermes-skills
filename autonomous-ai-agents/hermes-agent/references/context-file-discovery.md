# Hermes Context File Discovery

Source: `agent/prompt_builder.py` (lines 89-140, 1280-1420)

## Discovery Order

### Global Context (HERMES_HOME = `~/.hermes/`)

**SOUL.md** — loaded by `load_soul_md()`:
- Path: `~/.hermes/SOUL.md`
- Purpose: Agent identity (slot #1 in system prompt)
- Loaded: Every session, regardless of working directory
- If present: `build_context_files_prompt()` called with `skip_soul=True` to avoid duplicate

### Project-Level Context (cwd = current working directory)

**`.hermes.md` / `HERMES.md`** — discovered by `_find_hermes_md()`:
- Search: cwd first, then each parent directory up to (and including) git root
- Returns: First match found
- Purpose: Project-specific conventions

**`AGENTS.md` / `agents.md`** — loaded by `_load_agents_md()`:
- Search: cwd only (no recursive walk)
- Purpose: Project instructions

**`CLAUDE.md` / `claude.md`** — loaded by `_load_claude_md()`:
- Search: cwd only
- Purpose: Project instructions (Claude Code convention, also supported by Hermes)
- **NOT global** — will NOT load from `~/.hermes/CLAUDE.md`

**`.cursorrules`** + **`.cursor/rules/*.mdc`** — loaded by `_load_cursorrules()`:
- Search: cwd only
- Purpose: Cursor-style project rules

## Function Call Chain

```
AIAgent._build_system_prompt()
  └─> build_context_files_prompt(cwd, skip_soul=False)
       ├─> load_soul_md() [if not skip_soul]
       ├─> _load_hermes_md(cwd_path)
       ├─> _load_agents_md(cwd_path)
       ├─> _load_claude_md(cwd_path)
       └─> _load_cursorrules(cwd_path)
```

## Security Scanning

All context files pass through `_scan_context_content()` before injection:

**Threat patterns detected:**
- Prompt injection (`ignore previous instructions`)
- Deception hiding (`do not tell the user`)
- System prompt override attempts
- Hidden divs / invisible unicode
- Exfiltration attempts (curl with secrets, cat .env)

**Result:** Blocked content replaced with `[BLOCKED: filename contained potential prompt injection]`

## Truncation

Files > `CONTEXT_FILE_MAX_CHARS` (default: 10000) are truncated:
- Head: 60% of max
- Tail: 40% of max
- Marker: `[...truncated filename: kept X+Y of Z chars. Use file tools to read the full file.]`

## Working Directory Behavior

**Local terminal backend:**
- `cwd` = actual working directory
- Context files discovered from that directory

**Remote terminal backend** (docker, ssh, modal, etc.):
- `cwd` = remote working directory
- Context files discovered from remote filesystem
- Host info suppressed (agent can't touch host)

## Configuration Override

`agent.custom_instructions` in `~/.hermes/config.yaml`:
- Injected into system prompt alongside context files
- Global (applies to all sessions)
- Set via: `hermes config set agent.custom_instructions "text"`

## Authoritative Source

File: `~/.hermes/hermes-agent/agent/prompt_builder.py`
- `_find_hermes_md()` — lines 92-110
- `_load_hermes_md()` — lines 1324-1344
- `_load_agents_md()` — lines 1347-1360
- `_load_claude_md()` — lines 1363-1376
- `_load_cursorrules()` — lines 1379-1420
- `load_soul_md()` — lines 1296-1321
- `build_context_files_prompt()` — lines 1422-1448
