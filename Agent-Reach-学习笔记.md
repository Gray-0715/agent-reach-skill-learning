# Agent Reach — Learning Notes

Source: <https://github.com/Panniantong/Agent-Reach> · installed version **1.6.1** · MIT

## What it is

A read-only CLI (`agent-reach`) that gives an AI agent access to platforms its built-in
web search/read cannot reach: Xiaohongshu, Bilibili, X/Twitter, Reddit, YouTube (subtitles /
speech-to-text), GitHub, V2EX, Xueqiu quotes, LinkedIn / BOSS jobs, Instagram, Facebook,
Xiaoyuzhou podcasts.

- **One command per platform action**, JSON output (`ok`, `items`, `error.code`, `error.hint`).
- **Read-only by design**: no posting, commenting, liking, DMing.
- **Never logs in for you**, never asks for a password, never prints cookies.
- **Public-first**: try your own search/read first; call Reach only for the gap.
- Each platform action has an ordered list of backends (primary, then fallback),
  e.g. `github read` → `gh` CLI, else GitHub API; `web read` → Jina Reader, else Exa.

## Install state on this machine (2026-11-23)

| Piece | Location / value |
|---|---|
| CLI | `%USERPROFILE%\.local\bin\agent-reach.exe` (uv tool, venv under `~/.local/share/uv/tools`) |
| App data | `%USERPROFILE%\.agent-reach\` (config, channel tools, logins, installation report) |
| Skill | `%USERPROFILE%\.agents\skills\agent-reach\SKILL.md` + `references/` — auto-discovered by DSH |
| Installed for | uv 0.13.9 · Python 3.12 · private tools: `bili-cli 0.6.2`, `ffmpeg 0.8.1`, `yt-dlp` |

Default channels on: **github, youtube, bilibili, v2ex, web**. Everything else is `not_added`
until asked for (`agent-reach add <channel>`).

## Verified live on this machine

| Channel | Action | Backend | Result |
|---|---|---|---|
| github | search / read | `github-api` | PASS (the `gh` CLI is absent; the API fallback carries it) |
| v2ex | hot / node / read / user | `v2ex-api` | 4/4 PASS |
| web | search / read | `exa`, `jina` | PASS |
| youtube | read / search / subtitle | `yt-dlp` | 3/3 PASS |

## Command patterns

```bash
agent-reach channels                        # every channel, action, param, backend
agent-reach read <url>                      # pick the channel from the URL
agent-reach <channel> <action> [args]       # e.g. agent-reach bilibili search "大模型" --limit 5
agent-reach <channel> <action> ... --backend public-web   # public pages only, no browser
```

Result shape: `ok:true` → `items[]` with `title / url / author / published_at / text`, raw data
in `raw`. `ok:false` → obey `error.hint`.

## Error codes and what to do

| Code | Action |
|---|---|
| `NEED_SETUP` | missing dependency or key → `agent-reach add <channel>`; keys are typed by the user via `agent-reach configure <key>` |
| `NEED_LOGIN` | keep partial results, tell the user, `agent-reach login <channel>` opens a window the user drives |
| `UPSTREAM_BROKEN` | name the platform, not the tool; offer `agent-reach update` once, never loop |
| `TIMEOUT` | check `agent-reach doctor --text`; don't retry in a loop or reopen windows |
| `RATE_LIMITED` | wait `retry_after_seconds`; do not switch backend |
| `PLATFORM_BLOCKED` | stop; the user must clear the captcha/risk check on the official site |
| `BUSY` | browser queue full or a login window is open; wait |
| `NOT_FOUND` / `BAD_INPUT` | check the link/ID, or `agent-reach channels` for the usage |

## Login and the private browser

One shared private browser for all browser channels (CloakBrowser preferred, local Chrome as
fallback), headless by default, idle-closes after 10 min, reopens on demand. On first use of a
site it copies that site's login once from the user's Chrome *if* the OpenCLI extension is
connected — the user's own browser is untouched and the password store is never read. Parallel
use: ≤2 per platform, ≤4 total, ≥10 s between searches on the same platform.

## Management commands

| Intent | Command |
|---|---|
| add / remove a platform | `agent-reach add <ch>` / `agent-reach remove <ch>` |
| login / logout | `agent-reach login <ch>` (user does it) / `agent-reach logout <ch>` |
| status | `agent-reach doctor --text`; live test `agent-reach check <ch> --text` |
| update | `agent-reach update` |
| keys / proxy / port | `agent-reach configure groq-key \| openai-key \| proxy \| github-token \| browser-port` |
| share with another AI | `agent-reach skill link <that AI's skills dir>` |
| uninstall | `agent-reach uninstall --dry-run` → `agent-reach uninstall` |

## How the agent should route work (the skill's own rule)

1. If an `agent-reach` MCP server is mounted and covers the platform, use the MCP tools directly.
2. Otherwise use the local skill: say "using agent-reach skill (X channel)", try built-in
   search/read first (optionally `site:`), and only reach for Reach when the built-in path fails
   or the user needs an in-site action (Xiaohongshu notes, Bilibili subtitles, Xueqiu quotes…).
3. A platform name or a link alone never triggers an install or a login.

## Red lines

Read-only. No posting, commenting, liking, DMs. No logging in on the user's behalf, no passwords
or cookies requested, echoed, or stored. Normal queries must not modify dependencies or self-update.
