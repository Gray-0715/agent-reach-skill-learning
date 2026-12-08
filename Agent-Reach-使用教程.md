# Agent Reach — How To Use It

Installed: **agent-reach 1.6.1** · binary at `%USERPROFILE%\.local\bin\agent-reach.exe`
(that folder is now on your user PATH — a **new** terminal window will find `agent-reach`;
older windows need `$env:Path = "$env:USERPROFILE\.local\bin;$env:Path"` once).

---

## 0. The two ways to use it

**A. Talk to me (recommended).** You say what you want in plain language; I pick the channel,
run the command, and hand you the content. You never type a flag.

| You say | I do |
|---|---|
| "搜一下 B 站上大模型相关的视频" | `agent-reach bilibili search "大模型"` |
| "读一下这个链接 https://www.v2ex.com/t/123" | `agent-reach read <url>` |
| "这个 YouTube 视频讲了啥？" | `agent-reach youtube read <url>` (+ `subtitle` if you want the transcript) |
| "GitHub 上找个 CLI agent 项目" | `agent-reach github search "cli agent"` |
| "看看 V2EX 今天热帖" | `agent-reach v2ex hot` |
| "帮我加上小红书" | `agent-reach add xiaohongshu` |

**B. Run it yourself** in PowerShell — same commands, JSON out.

---

## 1. The whole grammar (3 commands)

```powershell
agent-reach channels                  # discover: every channel, action, parameter
agent-reach <channel> <action> [args] # do one thing
agent-reach read <url>                # let it pick the channel from the link
```

Examples of the grammar, in the order you will actually need them:

```powershell
agent-reach bilibili search "大模型" --limit 3     # channel + action + query + limit
agent-reach youtube read https://youtu.be/XXXX     # a URL works as the target
agent-reach v2ex hot --limit 10                    # action with no target, only a flag
agent-reach read https://www.v2ex.com/t/1258966    # auto-routed read
```

Every command supports `--timeout SECONDS` and prints **one line of JSON**.

---

## 2. Reading the output

```json
{"ok": true, "channel": "v2ex", "action": "read", "backend": "v2ex-api",
 "items": [{"title": "...", "url": "...", "author": "...",
            "published_at": "...", "text": "..."}]}
```

- `ok: true` → content is in `items[]`; each item has `title / url / author / published_at / text`.
- `backend` tells you which path answered (`v2ex-api`, `github-api`, `jina`, `exa`, `yt-dlp`, `bili-cli`, `opencli`, `public-web`…).
- `ok: false` → `error.code` + `error.message` + `error.hint`. Read the hint; it is the instruction.
- Some actions return **titles and links only** (e.g. `bilibili search`); `text` is empty there by design.
  Use `read` on the URL to get the body.

Pretty-print it yourself when you want to eyeball it:

```powershell
agent-reach v2ex hot --limit 3 | ConvertFrom-Json | Select-Object -ExpandProperty items |
  Format-Table title, url -AutoSize
```

---

## 3. Real recipes (these outputs are from this machine, 2026-11-23)

### Search a platform
```powershell
agent-reach bilibili search "大模型" --limit 3
```
→ 3 videos: `【文明与地图】12个大模型在文明中轮回…` · `11.22直播回放:登顶设计榜的神秘大模型…` · `从 LLM 到 Agent Skill…`

### Read a video's description
```powershell
agent-reach bilibili read BV1E7wtzaEdq
```
→ title + uploader + description text. (Works without login.)

### Read a forum thread with its replies
```powershell
agent-reach read https://www.v2ex.com/t/1258966
```
→ full topic text + replies, auto-routed to the `v2ex` channel.

### Search GitHub
```powershell
agent-reach github search "cli agent" --limit 2
```
→ `googleworkspace/cli`, `larksuite/cli` with descriptions.

### Read any web page as clean text (fallback when my own reader fails)
```powershell
agent-reach web read https://news.ycombinator.com
```
→ 16,473 characters of article text via Jina Reader; falls back to Exa automatically.

### Web search
```powershell
agent-reach web search "Agent Reach Panniantong" --limit 2
```
→ Exa results with titles and URLs.

### YouTube (read = metadata, subtitle = transcript)
```powershell
agent-reach youtube read https://www.youtube.com/watch?v=Qb9s3UiMSTA
agent-reach youtube subtitle <same url>
agent-reach youtube search "python asyncio tutorial" --limit 5
```

---

## 4. When it pushes back (real errors I hit while teaching this)

**Bilibili subtitles need a login** — this is normal, not a bug:

```json
{"ok": false, "channel": "bilibili", "action": "subtitle",
 "error": {"code": "NEED_LOGIN", "message": "Bilibili is not logged in",
           "hint": "Bilibili subtitles need a login. Ask the user to run `agent-reach login bilibili`
                    and scan the QR code themselves; never log in on their behalf."}}
```

You run `agent-reach login bilibili`, scan with your phone in the window that opens, then repeat
the original command. I never log in for you and never ask for your password.

**YouTube rate limits** — `"code": "RATE_LIMITED"`: wait for `retry_after_seconds`, then retry.
Do not hammer it and do not switch backends to sneak around it.

| code | meaning | what to do |
|---|---|---|
| `NEED_LOGIN` | platform wants a session for this action | user runs `agent-reach login <ch>` |
| `NEED_SETUP` | missing dependency or key | `agent-reach add <ch>`; keys via `agent-reach configure <key>` |
| `RATE_LIMITED` | platform says slow down | wait `retry_after_seconds` |
| `PLATFORM_BLOCKED` | captcha / risk check | user clears it on the official site |
| `NEED_SETUP` / `TIMEOUT` / `BUSY` | dep missing / slow / browser queue full | see hint; don't loop |
| `UPSTREAM_BROKEN` | the platform changed | name the platform; `agent-reach update` once, with consent |
| `NOT_FOUND` / `BAD_INPUT` | wrong id or wrong flags | check link, or `agent-reach channels` |

---

## 5. Turning platforms on

Only these five are on now: **github, youtube, bilibili, v2ex, web**.

```powershell
agent-reach add xiaohongshu     # 小红书: search / read / comments
agent-reach add reddit          # search / read / subreddit
agent-reach add twitter         # experimental: search / profile / tweets / thread
agent-reach add xueqiu          # 雪球 quotes (works without login), hot posts (needs login)
agent-reach add linkedin        # jobs / read
agent-reach add boss            # 直聘 jobs / read
agent-reach add instagram
agent-reach add facebook
agent-reach add xiaoyuzhou      # podcast → text, needs a Groq key
agent-reach remove <channel>    # turn one off and clean its login
```

`add` installs whatever that platform needs (Node, OpenCLI, browser kernel). If it ends with
`NEED_LOGIN`, you log in once; if it needs a key, you type it into `agent-reach configure groq-key`
in your own terminal — never paste it into chat.

---

## 6. Housekeeping

```powershell
agent-reach doctor --text          # local status of every channel, no network
agent-reach check github --text    # one live test of a channel
agent-reach update --check         # is there a newer version?
agent-reach update                 # upgrade program + channel tools + skill
agent-reach browser status         # private browser state
agent-reach uninstall --dry-run    # what would be deleted
```

---

## 7. Habits that make it work well

1. **Public first.** My own search/read usually answers; Reach is for the gap (in-site content,
   subtitles, quotes, comments).
2. **One search per platform at a time.** Browser channels allow ≤2 parallel per platform, ≤4 total,
   and ≥10 s between two searches on the same platform. Batch your questions instead of spamming.
3. **Give it a link when you have one.** `agent-reach read <url>` is the shortest path — it picks
   the channel itself.
4. **Ask for the body separately.** `search` gives titles/links; `read` gives text; `subtitle` gives
   transcripts. They are different calls and different guarantees.
5. **Never trust a summary as the body.** If the answer matters, ask for the full read.
6. **The private browser is disposable.** Headless, closes after 10 idle minutes, reopens itself.
   It is separate from your Chrome; your daily browser and passwords are untouched.

## 8. What it will not do

Read-only: no posting, commenting, liking, or DMs. No logging in on your behalf. No passwords or
cookies requested, echoed, or stored. Normal queries never change dependencies or self-update.
