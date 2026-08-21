# Dependencies — Setting Up Your System

A complete list of everything needed to run the Supervisor agent workflow. Start with Tier 1 (you can be up and running in 5 minutes) and add tiers as you go.

---

## Tier 1: Essential (3 items)

The bare minimum. Install these and you have a working supervisor.

| What | Why | How |
|------|-----|-----|
| **OpenCode** | The app itself | `npm install -g opencode` |
| **DeepSeek API key** | Powers the supervisor, all 9 junior subagents, and the 9 DeepSeek mules | [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) |
| **Node.js** | Provider packages, MCP servers via npx | `brew install node` |

---

## Tier 2: Plugins (optional, 4 items)

The base config ships with the Observer plugin already configured: `"plugin": ["observer-bridge.js"]`. Copy `plugin/observer-bridge.js` to your config root (already done in the main setup). Additional optional plugins are available:

```json
"plugin": [
  "opencode-wakelock",
  "opencode-pty",
  "opencode-websearch-cited",
  "opencode-notificator"
]
```

| Plugin | What it does |
|--------|-------------|
| `opencode-wakelock` | Keeps screen awake during long agent runs |
| `opencode-pty` | Terminal integration |
| `opencode-websearch-cited` | Web search with source citations |
| `opencode-notificator` | Desktop notifications when tasks complete |

---

## Tier 3: Recommended CLI Tools (4 items)

Not essential, but these make the workflow significantly better. All via Homebrew.

| CLI | Used by | `brew install` |
|-----|---------|----------------|
| `ffmpeg` | Audio conversion for whisper transcription | `brew install ffmpeg` |
| `whisper-cpp` | Fast audio transcription (`whisper-cli`) | `brew install whisper-cpp` |
| `ripgrep` (`rg`) | Fast code search — subagents use it constantly | `brew install ripgrep` |
| `gh` | GitHub CLI — commits, PRs, repo management | `brew install gh` |

---

## Tier 3b: Code Quality & Security CLI Tools (14 items)

These are baked into the subagent instructions (reviewer, debugger, worker). They run automatically when agents detect relevant file changes. All via Homebrew or pip.

| CLI | Used by | Install |
|-----|---------|---------|
| `ruff` | reviewer, debugger, worker | `pip3 install --break-system-packages ruff` |
| `mypy` | reviewer, debugger, worker | `pip3 install --break-system-packages mypy` |
| `shellcheck` | reviewer, debugger, worker | `brew install shellcheck` |
| `trivy` | reviewer, debugger, worker | `brew install trivy` |
| `radon` | reviewer, worker | `pip3 install --break-system-packages radon` |
| `lizard` | reviewer | `pip3 install --break-system-packages lizard` |
| `py-spy` | debugger, worker | `pip3 install --break-system-packages py-spy` |
| `scalene` | debugger, worker | `pip3 install --break-system-packages scalene` |
| `coverage` | reviewer, debugger, worker | `pip3 install --break-system-packages coverage` |
| `hypothesis` | reviewer, debugger, worker | `pip3 install --break-system-packages hypothesis` |
| `cosmic-ray` | reviewer (suggest only) | `pip3 install --break-system-packages cosmic-ray` |
| `pymupdf` | worker | `pip3 install --break-system-packages pymupdf` |
| `python-docx` | worker | `pip3 install --break-system-packages python-docx` |
| `beautifulsoup4` | worker | `pip3 install --break-system-packages beautifulsoup4` |

---

## Tier 4: Python Packages (4 items)

Useful for automation scripts, web scraping, and high-quality transcription.

| Package | Used by | Install |
|---------|---------|---------|
| `requests` | HTTP requests in scripts | `pip3 install requests` |
| `beautifulsoup4` | HTML parsing | `pip3 install beautifulsoup4` |
| `PySocks` | SOCKS proxy support (Tor) | `pip3 install PySocks` |
| `faster-whisper` | High-quality transcription | See setup below |

### faster-whisper setup

For high-quality transcription (better accuracy than `whisper-cpp`), install in a dedicated venv:

```bash
python3 -m venv ~/whisper-env
source ~/whisper-env/bin/activate
pip install faster-whisper
```

The `large-v3` model downloads automatically on first use (~3 GB).

---

## Tier 5: MCP Servers

The config ships with **one browser/automation MCP server enabled by default** — no keys needed, OpenCode runs it via `npx` on first use:

| MCP | What it adds |
|-----|--------------|
| `playwright` | Drive a real browser — clicks, forms, login flows |

It also includes **twelve optional MCP servers, disabled by default.** Each needs a key or an extra install, so you opt in only when you want it. To turn one on: set its `"enabled": true` in the `"mcp"` block **and** change its line in the `"permission"` block from `"deny"` to `"allow"`.

| MCP | What it adds | Setup |
|-----|--------------|-------|
| `chrome-devtools` | Inspect pages, console, network, performance traces | Just flip `"enabled": true` — already pre-allowed in the permission block |
| `elevenlabs` | Text-to-speech / voice generation | Key from [elevenlabs.io](https://elevenlabs.io) → `YOUR_ELEVENLABS_KEY`; needs [`uv`](https://docs.astral.sh/uv/) installed |
| `railway` | Deploy & manage apps on Railway | Install the [Railway CLI](https://docs.railway.com/guides/cli), then `railway login` |
| `screenpipe` | Search 24/7 screen + audio history | Install & run the [screenpipe](https://screenpi.pe) app (records locally). Cross-platform. |
| `macos-automator` | Control native **macOS** apps via AppleScript/JXA | macOS only. Node 24+, plus Automation + Accessibility permission. |
| `yt-dlp` | Download audio/video for transcription/analysis | `brew install yt-dlp` or `pip install yt-dlp` |
| `vercel` | Deploy & manage apps on Vercel | Vercel token → `YOUR_VERCEL_TOKEN`. Already pre-allowed in the permission block. |
| `context7` | Live, version-accurate library/API docs | Works keyless; optional free key from [context7.com](https://context7.com) for higher limits. |
| `github` | Manage GitHub issues, PRs, repos | [Docker](https://www.docker.com) + a [GitHub token](https://github.com/settings/tokens) → `YOUR_GITHUB_TOKEN`. |
| `macos-use` | Native macOS GUI control | macOS only; binary at `/usr/local/bin` — already pre-allowed in the permission block |
| `twenty-first` | 21st.dev component search/retrieval for UI work | Flip `"enabled": true` and change `twenty-first_*` from `"deny"` to `"allow"` — then it's usable by the primary agent |
| `a11y-color-contrast` | WCAG color-contrast checks | Flip `"enabled": true` — already pre-allowed in the permission block |

> The template also reserves `open-design_*` permission keys (denied by default, allowed on the supervisor when flipped to `"allow"`) but ships no `open-design` MCP server definition — add your own server entry if you use open-design.

**Windows desktop control:** `macos-automator` is macOS-only. On Windows, use [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) (follow its repo setup) and add it to `"mcp"` the same opt-in way. `screenpipe` runs on Windows already.

Example — enabling Railway:

```json
"mcp": {
  "railway": {
    "type": "local",
    "command": ["railway", "mcp"],
    "enabled": true
  }
},
"permission": {
  "railway_*": "allow"
}
```

---

## What's Not Listed Here

- **Anthropic API key** — documented in `opencode.json.md` (providers) and `tier-system-reference.md` (3-tier configuration).
- **Model files** (whisper models) — auto-downloaded on first use.
