<div align="center">

# 🧠 brainpack

### Portable AI memory & agent skills — one vault for Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenCode & Windsurf

**Pack your AI brain once. Unpack it into any model. Switch tools without starting over.**

[![CI](https://github.com/aliabusaleh/BrainPack-portable-ai-memory/actions/workflows/ci.yml/badge.svg)](https://github.com/aliabusaleh/BrainPack-portable-ai-memory/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![MCP](https://img.shields.io/badge/MCP-server%20included-8b5cf6)
![Local-first](https://img.shields.io/badge/local--first-no%20telemetry-success)

<img src="docs/assets/hero.svg" alt="One brainpack vault synced into Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenCode, Windsurf and any MCP client" width="900">

</div>

## Use the same memory on several devices

Run **brainpack setup** on your first computer. Choose a new folder inside your existing private cloud drive or let BrainPack create a private GitHub repository using GitHub CLI. Run **brainpack setup** again on each new computer with the same storage to register it and download shared files automatically. Use **brainpack connect** to require an existing store. No fork is required.

```text
brainpack exchange
brainpack devices
brainpack watch --interval 120
```

Version 0.2 exchanges selected Markdown and keeps competing edits available for review. Storage contains readable text and earlier revisions. Use a trusted private destination. GitHub mode makes network requests through gh. [Read the device guide](docs/devices.md) before sharing.

## Give your assistant one link

Copy this request into the assistant you are leaving.

> Pack my accessible context into HANDOFF.md using https://raw.githubusercontent.com/aliabusaleh/BrainPack-portable-ai-memory/refs/heads/master/PACK.md and, if running locally with BrainPack installed, save a private snapshot of your own supported profile. Report what you could not access.

[Read the assistant guide](PACK.md) or paste its text if the assistant cannot open links. Chat assistants can prepare a handoff from visible context. A local agent with file access can also capture a profile. No account credentials are needed.

```text
brainpack self-pack claude-code PrivateCopies
brainpack pack "Claude export.zip" PrivateCopies
brainpack verify PrivateCopies/SNAPSHOT_ID
```

Replace SNAPSHOT_ID with the printed directory name. Keep these unencrypted snapshots outside your vault. See [migration and recovery](docs/migration.md) before sharing any files.


---

You spent months teaching your AI how you work: your rules in `CLAUDE.md`, your skills, your sub-agents, your
slash commands, your MCP servers, hundreds of conversations. Then a better model ships in a different tool and…
**all of it is stuck where you left it.** Every tool wants its own files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`,
`.cursor/rules/*.mdc`, `copilot-instructions.md`, `config.toml`, three flavours of MCP JSON.

**brainpack** keeps all of it in **one plain-text vault you own** and compiles it into every tool's native format.
Change it once, `brainpack sync`, done. Move to a new tool tomorrow — it already knows you.

## ⚡ 60-second start

```bash
# install (Python 3.11+)
uv tool install git+https://github.com/aliabusaleh/BrainPack-portable-ai-memory     # or: pipx install git+https://…

brainpack init --from claude-code     # create ~/.brainpack and import what you already have
brainpack sync --dry-run              # see every file it would touch
brainpack sync                        # unpack into Claude Code, Codex, Gemini CLI, OpenCode (edit brain.yaml)
```

Already on Codex or Gemini? `brainpack init --from codex` / `--from gemini`. Have all three? Repeat `--from`.

## 🧳 Moving between assistants? Bring everything.

| What you have | Command |
|---|---|
| Claude Code setup (`CLAUDE.md`, skills, agents, commands, MCP) | `brainpack import claude-code` |
| Claude Code session history (local, redacted) | `brainpack import claude-code --history` |
| Codex CLI (`AGENTS.md`, skills, prompts, `config.toml` MCP) | `brainpack import codex` |
| Gemini CLI (`GEMINI.md`, commands, `settings.json` MCP) | `brainpack import gemini` |
| **ChatGPT** data export (`.zip`) | `brainpack import chatgpt ~/Downloads/chatgpt-export.zip` |
| **Claude.ai** data export | `brainpack import claude-ai ~/Downloads/claude-export/` |

Then ask any assistant to run **`/distill`**. The built-in `brain-curator` skill reads your history and proposes
the preferences, decisions, facts and repeated workflows worth keeping, and you approve them one by one.
Secrets in imported MCP configs become `${ENV_VAR}` references; history is redacted (keys, tokens, emails, IPs, phone numbers).

> **Mid-task and switching models?** Type **`/handoff`** in the old tool. It writes a one-page handoff note to your
> vault; in the new tool say *"read handoffs/<file> and continue"*.

## 🔌 What each tool gets

| | Context file | Skills | Sub-agents | Commands | MCP servers | Scope |
|---|---|---|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | ✅ native | ✅ native | ✅ native | ✅ `~/.claude.json` · `.mcp.json` | global · project |
| **OpenAI Codex CLI** | `AGENTS.md` | ✅ native | 📄 | ✅ prompts | ✅ `config.toml` | global · project |
| **Gemini CLI** | `GEMINI.md` | 📄 | 📄 | ✅ TOML | ✅ `settings.json` | global · project |
| **Cursor** | `.cursor/rules/*.mdc` | ✅ as agent-requested rules | 📄 | ✅ | ✅ `mcp.json` | project (+ global MCP) |
| **GitHub Copilot** (VS Code) | `copilot-instructions.md` | ✅ `.github/skills` | ✅ `.agent.md` | ✅ `.prompt.md` | ✅ `.vscode/mcp.json` | project |
| **OpenCode** | `AGENTS.md` | 📄 | ✅ native | ✅ native | ✅ `opencode.json` | global · project |
| **Windsurf** | `global_rules.md` / `.windsurf/rules` | 📄 | 📄 | ✅ workflows | ✅ `mcp_config.json` | global · project |
| **AGENTS.md** (any agent) | `AGENTS.md` | 📄 | 📄 | 📄 | — | project |
| **Any MCP client** (Claude Desktop, Zed, LM Studio, …) | `brainpack serve` | via MCP | via MCP | via MCP | — | — |

📄 = no native format in that tool, so brainpack lists it in the context file with the path to read on demand.
Some features require manual adaptation. Exact paths per tool: [docs/targets.md](docs/targets.md).

## 🗂️ The vault: just files

```
~/.brainpack/                    ← keep it in a private git repo; sync it across machines
├── brain.yaml                   name + which tools to sync
├── identity.md                  who you are
├── instructions.md              how AI should work with you
├── memory/                      preferences.md · decisions.md · facts.md   (dated bullets)
├── skills/<name>/SKILL.md       Agent Skills — the open SKILL.md format, with scripts/references
├── agents/<name>.md             sub-agents (generic tools: read, write, edit, shell, web)
├── commands/<name>.md           slash commands with $ARGUMENTS
├── mcp.yaml                     MCP servers — secrets only as ${ENV_VAR}
├── knowledge/                   notes your AI reads on demand
└── history/                     imported conversations (redacted) + INDEX.md
```

Local use requires no service account. Cloud exchange is optional. Read it, grep it, diff it, review it in a pull request.
Full format: [docs/vault-format.md](docs/vault-format.md).

## 🧩 Your vault as an MCP server

```yaml
# already in the starter mcp.yaml, so every synced tool gets it automatically
servers:
  brainpack:
    command: brainpack
    args: [serve]
```

Any MCP client can now call `get_context`, `search`, `read`, `list`, `get_skill` and **`remember`**.
Tell Claude Desktop, Cursor or Zed *"remember that I deploy with Fly.io"*: the fact lands in
`memory/facts.md`, and the next `brainpack sync` hands it to every other tool.
The server is **zero-dependency** (pure Python, stdio JSON-RPC), refuses paths outside the vault, never serves
hidden files, rejects anything that looks like a secret, and has a `--read-only` mode.

## 🛡️ Safe by design

- **Never clobbers your files.** In files you also edit (`CLAUDE.md`, `AGENTS.md`, `config.toml`), brainpack owns
  only one clearly marked block. In JSON configs it owns only the server entries it added. Your own entries win.
- **Tracks what it wrote.** A file is updated or removed only if brainpack created it *and* you haven't edited it since.
- **Backups** of every file before its first change, in `.brainpack/backups/`.
- **`--dry-run`** shows the full plan. **`brainpack clean`** removes everything it ever wrote.
- **MCP credential references.** `${ENV_VAR}` references are translated to each tool's syntax (`${env:X}`, `{env:X}`,
  `env_vars`, `bearer_token_env_var`). `brainpack doctor` fails on literal keys.
- **Local by default.** No telemetry. GitHub exchange uses the network when selected. One Python dependency (PyYAML).

## 📖 Commands

| Command | What it does |
|---|---|
| `brainpack init [PATH] [--from TOOL…] [--history]` | Create a vault from the starter, optionally importing your current setup |
| `brainpack sync [-t TOOL…] [-p DIR] [-n] [--force]` | Unpack into tools (global), or into project `DIR` with `-p` |
| `brainpack import SOURCE [PATH]` | `claude-code`, `codex`, `gemini`, `chatgpt <zip>`, `claude-ai <dir>` |
| `brainpack serve [--read-only]` | Run the MCP server over stdio |
| `brainpack status` · `doctor` · `targets` | Summary · validation + secret scan · supported tools |
| `brainpack show context\|files\|mcp -t TOOL` | Print exactly what a tool would receive |
| `brainpack clean [-t TOOL…] [-p DIR]` | Remove everything brainpack wrote |

The starter vault ships with skills (`brain-curator`, `skill-builder`, `code-review`, `research-brief`),
agents (`reviewer`, `researcher`) and commands (`/remember`, `/handoff`, `/distill`).

## ❓ FAQ

**Why not just use AGENTS.md everywhere?** AGENTS.md is great for project context, and brainpack writes it. But it
doesn't carry skills, sub-agents, commands, MCP servers or personal memory, and several tools still read their own
files first. brainpack covers all of it, and native features stay native.

**Is this tied to one AI company?** No. It's MIT-licensed, local-first and works with all of them. The point is that
your context belongs to you, not to whichever tool you used last.

**Can my team share a vault?** Yes. A vault is a git repo, so `brainpack sync --project .` turns a shared one into
repo-level rules, skills and MCP config for every teammate's tool. Personal and team vaults can live side by side.

**Will it break if a tool changes its format?** Each tool adapter is one ~50-line file in
[`src/brainpack/targets/`](src/brainpack/targets). Formats drift; PRs that fix one are the most welcome kind.

**Windows?** Paths are resolved through your home directory and nothing uses symlinks. Reports welcome.

## 🗺️ Roadmap

- [ ] PyPI release (`pipx install brainpack`)
- [ ] More targets: Zed, Continue, Cline, Roo, Kiro, Amp, Aider, JetBrains AI
- [ ] Shareable skill packs: `brainpack add github:user/skill-pack`
- [ ] Optional encrypted `memory/` (age)
- [ ] Import from Cursor and Windsurf memories

## 🤝 Contributing

Adding a tool means one file in `src/brainpack/targets/` plus one line in the registry. See [CONTRIBUTING.md](CONTRIBUTING.md).
Issues and PRs for format drift, new tools, importers and skills are very welcome.
If brainpack saved your setup during a move, **a ⭐ helps others find it.**

<sub>Not affiliated with Anthropic, OpenAI, Google, Anysphere, GitHub, SST or Codeium. Product names are used only to describe compatibility.</sub>
