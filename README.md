# visual-step-guide

A vendor-agnostic [Agent Skill](https://agentskills.io) that teaches any AI assistant to turn a verified answer into a **calm, plain-language, illustrated HTML step guide**.

Each generated guide is a single self-contained `.html` file (inline CSS + inline SVGs, light/dark mode, RTL support, print-ready) with zero external build steps, databases, or secrets.

## What it does

When you ask your AI for a visual or plain-language guide, the skill makes it:

1. **Verify the facts first** from the real source (codebase, docs, or tool output) rather than guessing from memory.
2. **Scope to 1 goal and 3–6 steps** (splitting longer workflows into two linked guides).
3. **Write in clear, literal language** — short sentences (≤15 words), verb-first steps, exact **bold** UI button names, no idioms, no sarcasm, and no patronizing words like *"simply"*, *"just"*, or *"obviously"*.
4. **Draw one simple inline SVG per step** (plus a "Big Picture" flow diagram for processes), with `role="img"` and descriptive `aria-label`s.
5. **Follow the same predictable layout every time:**
   - **What is it?** — everyday comparison in 2–3 sentences
   - **The short answer** — one direct sentence
   - **The big picture** *(optional)* — 3–5 box flow diagram
   - **Before you start** *(optional)* — what you need in hand
   - **Step cards (3–6)** — drawing + numbered action + *In plain words* analogy
   - **Words to know** *(optional)* — plain one-sentence definitions for technical terms
   - **If something goes wrong** — common issue and concrete fix
   - **You are done when...** — visible signs of success
6. **Run a safety & quality checklist** — ensures zero passwords, API keys, tokens, or private data ever end up in the guide.

> **Opt-in by design:** The skill only triggers when you explicitly ask for a visual or plain-language step guide. Ordinary questions, code edits, and slash commands are unaffected.

## Install on any AI

This repository follows the open [Agent Skills](https://agentskills.io) format (`skills/<name>/SKILL.md`), so it works across coding agents and chat assistants.

### Option 1: Universal CLI (recommended)

Works with Claude Code, Codex, Cursor, Windsurf, Antigravity, Gemini CLI, OpenCode, GitHub Copilot, and other Agent Skills-compatible tools:

```bash
npx skills add pupontech/visual-step-guide
```

### Option 2: Manual install for coding agents

Clone or copy `skills/visual-step-guide/` into your tool's skills folder:

| Tool | Project-level path | Global (user) path |
|---|---|---|
| **Cross-tool standard** (Codex, Cursor, Antigravity, Gemini CLI, OpenCode) | `.agents/skills/visual-step-guide/` | `~/.agents/skills/visual-step-guide/` |
| **Claude Code** | `.claude/skills/visual-step-guide/` | `~/.claude/skills/visual-step-guide/` |
| **OpenAI Codex** | `.agents/skills/visual-step-guide/` | `~/.codex/skills/visual-step-guide/` |
| **Cursor** | `.cursor/skills/visual-step-guide/` | `~/.cursor/skills/visual-step-guide/` |

Example (macOS / Linux):

```bash
git clone https://github.com/pupontech/visual-step-guide.git /tmp/visual-step-guide
mkdir -p ~/.agents/skills
cp -r /tmp/visual-step-guide/skills/visual-step-guide ~/.agents/skills/
```

Example (Windows PowerShell):

```powershell
git clone https://github.com/pupontech/visual-step-guide.git "$env:TEMP\visual-step-guide"
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse "$env:TEMP\visual-step-guide\skills\visual-step-guide" "$HOME\.agents\skills\"
```

### Option 3: Web chat UIs (ChatGPT, Claude.ai, Gemini, etc.)

Upload or attach the three files inside [`skills/visual-step-guide/`](skills/visual-step-guide/) to a **Claude Project**, **ChatGPT Custom GPT**, or **Gemini Gem**:

- `SKILL.md` (instructions)
- `references/guide-style.md` (style & writing rules)
- `templates/guide.html` (HTML template)

## Usage

Ask your AI explicitly for a visual guide, for example:

- *"Make a visual step guide for how to turn on two-factor authentication."*
- *"Create a plain-language visual guide explaining how our backup script works."*
- *"/visual-step-guide how to connect a printer on Windows"*

The AI saves a self-contained HTML file to `visual-guides/<YYYY-MM-DD>-<slug>.html` (and previews or attaches it if your AI environment supports HTML artifacts).

## Repository structure

```text
.
├── skills/
│   └── visual-step-guide/
│       ├── SKILL.md                  # Triggers, workflow, and quality checklist
│       ├── references/
│       │   └── guide-style.md        # Palette, section order, SVG & plain-language rules
│       └── templates/
│           └── guide.html            # Self-contained HTML template (light/dark, RTL, print)
├── examples/
│   └── connect-to-wifi.html          # Sample output you can open in any browser
├── LICENSE
└── README.md
```

## License

[MIT](LICENSE)
