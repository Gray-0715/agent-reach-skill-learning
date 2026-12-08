# Skill Learning — Agent Reach Workspace

> **In simple words:** Normally, an AI agent can't open or read many websites on its own—like YouTube transcripts, Bilibili videos, Instagram/social posts, Reddit threads, or certain web pages. **This repo teaches your AI agent how to read them for you**, just by talking to it in plain text.

---

## What It Does (Plain & Simple)

- **Talk to your AI in plain language**: Instead of copying and pasting links or transcripts yourself, you can just ask your AI agent things like *"Summarize this YouTube video"* or *"Search Bilibili for LLM tutorials"* and it fetches the content for you.
- **Read-only & safe**: It only **reads** public info or content you ask for—it never posts, comments, likes, or sends messages on your behalf.
- **Includes step-by-step notes**: Comes with personal learning notes ([`Agent-Reach-学习笔记.md`](./Agent-Reach-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md)) and a practical usage guide ([`Agent-Reach-使用教程.md`](./Agent-Reach-%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B.md)), alongside the [`Agent-Reach-main/`](./Agent-Reach-main/) source code.
- **What it's NOT for**: It's a **web & content reader** for AI agents (text, links, subtitles, search)—not a file converter or 3D/CAD/STL tool.

---

## Key Features

- **Unified Read-Only CLI**: Single grammar (`agent-reach <channel> <action> [args]` and `agent-reach read <url>`) returning consistent one-line JSON responses.
- **Resilient Backend Fallbacks**: Automatically routes requests across primary and fallback backends (e.g., `github-api`, `yt-dlp`, `v2ex-api`, Jina Reader, Exa).
- **Privacy & Safety by Design**: Credentials and session cookies stay local via `.env` and are excluded from version control.
- **Full Source & Test Suite**: Contains [`Agent-Reach-main/`](./Agent-Reach-main/) with channel implementations, runtime helpers, and `pytest` coverage.

## Tech Stack

- **Language**: Python 3.10+
- **Core Dependencies**: `requests`, `loguru`, `pyyaml`, `yt-dlp`
- **Package & Dev Tooling**: `uv` / `hatchling`, `pytest`, `ruff`, `mypy`
- **Optional Integrations**: GitHub (`GITHUB_TOKEN` / `GH_TOKEN`), Groq (`GROQ_API_KEY` for podcast transcription), proxy/browser configuration

## Setup & Run Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Gray-0715/agent-reach-skill-learning.git
   cd agent-reach-skill-learning
   ```

2. **Configure environment variables (optional)**
   ```bash
   cp .env.example .env
   # Edit .env with any optional tokens or local session values
   ```

3. **Install Agent Reach locally**
   ```bash
   cd Agent-Reach-main
   uv tool install -e .
   # Or with pip in a virtual environment:
   # python -m venv .venv && .venv\Scripts\activate
   # pip install -e ".[dev]"
   ```

4. **Verify installation & run commands**
   ```bash
   agent-reach doctor --text
   agent-reach channels
   agent-reach v2ex hot --limit 3
   agent-reach web read https://news.ycombinator.com
   ```

5. **Run the test suite**
   ```bash
   cd Agent-Reach-main
   pytest
   ```

## Screenshots

> *Screenshots coming soon.*

- `![CLI Channels Overview](docs/screenshots/channels-overview.png)` *(placeholder)*
- `![Agent Reach Doctor Output](docs/screenshots/doctor-status.png)` *(placeholder)*
