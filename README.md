# Skill Learning — Agent Reach Workspace

A hands-on learning repository and local workspace for **Agent Reach**, a read-only multi-platform CLI that gives AI agents structured JSON access to web pages, YouTube transcripts, GitHub, Bilibili, V2EX, and social/content channels.

## Key Features

- **Unified Read-Only CLI**: Single grammar (`agent-reach <channel> <action> [args]` and `agent-reach read <url>`) returning consistent one-line JSON responses.
- **Resilient Backend Fallbacks**: Automatically routes requests across primary and fallback backends (e.g., `github-api`, `yt-dlp`, `v2ex-api`, Jina Reader, Exa).
- **Privacy & Safety by Design**: Strictly read-only (no posting, commenting, liking, or DMs); credentials and session cookies stay local via `.env` and are excluded from version control.
- **Study & Reference Guides**: Includes practical usage recipes ([`Agent-Reach-使用教程.md`](./Agent-Reach-使用教程.md)) and architecture/error-handling notes ([`Agent-Reach-学习笔记.md`](./Agent-Reach-学习笔记.md)).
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
