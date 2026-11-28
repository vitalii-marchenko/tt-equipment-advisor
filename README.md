# Table Tennis Equipment Advisor (Agent Skill)

Interactive physics-based Table Tennis Equipment Analyst & Coach packaged as an **Agent Skill** (blade & rubber analysis, custom racket recommendations, live **TTGearLab** lab metrics, and **Revspin.net** player consensus).

## Repository Structure

```text
tt-equipment-advisor/
├── README.md
├── tt-equipment-advisor-prompt.md   # Standalone all-in-one copy-paste prompt
└── tt-equipment-advisor/
    ├── SKILL.md                     # Core skill instructions
    └── references/
        ├── blade-construction.md    # Blade plies & composite fibers
        ├── rubber-mechanics.md      # Rubber mechanics & activation window
        ├── beginner-builder.md      # First custom racket guide
        ├── trajectory-magnus.md     # Magnus effect & arc physics
        └── source-hierarchy.md      # Evidence tiers, weight & calibration rules
```

## Option 1. Install as an Agent Skill

Clone this repository or download the `tt-equipment-advisor/` folder:

```bash
git clone https://github.com/vitalii-marchenko/tt-equipment-advisor.git
```

Then copy the `tt-equipment-advisor/` directory (containing `SKILL.md` and `references/`) into your agent's skills folder:

- **Claude (Claude Code / Claude Desktop):**
  - **Claude Code:** copy `tt-equipment-advisor/` to `~/.claude/skills/tt-equipment-advisor/` (global) or `.claude/skills/tt-equipment-advisor/` (project-level).
  - **Claude.ai / Claude Desktop:** zip the `tt-equipment-advisor/` folder and upload it under **Settings → Capabilities → Skills**.
- **Gemini / Antigravity:**
  - Copy `tt-equipment-advisor/` to `.agent/skills/tt-equipment-advisor/` (workspace) or `~/.gemini/antigravity/skills/tt-equipment-advisor/` (global), or add it via the **Skills** settings panel.
- **OpenAI Codex:**
  - Copy `tt-equipment-advisor/` to `~/.codex/skills/tt-equipment-advisor/` (global) or `.agents/skills/tt-equipment-advisor/` (repository-level).

Once installed, simply ask your agent to evaluate your table tennis setup or recommend a blade and rubbers—the skill will trigger automatically.

## Option 2. Use in a Regular Web Chat (ChatGPT, Claude, Gemini)

If you don't use agentic coding tools, you can run this advisor in any standard web chat:

- **Fastest way (Single Copy-Paste Prompt):** Open [`tt-equipment-advisor-prompt.md`](./tt-equipment-advisor-prompt.md) ([Raw](https://raw.githubusercontent.com/vitalii-marchenko/tt-equipment-advisor/main/tt-equipment-advisor-prompt.md)), copy its contents, and paste it directly into ChatGPT, Claude, or Gemini (or into Custom Instructions / Project Instructions). Also available as a [GitHub Gist](https://gist.github.com/vitalii-marchenko/cf504fab1c536af0c52acebdb3ef8b9e).
- **From this repository:**
  1. Open `tt-equipment-advisor/SKILL.md` and copy its contents (you may omit the 4-line YAML frontmatter between `---`).
  2. **Quick one-off chat:** paste the text into your first message in ChatGPT, Claude, or Gemini, attach the 5 files from `tt-equipment-advisor/references/`, and add *"Start"* at the end.
  3. **Reusable assistant (recommended):**
     - **ChatGPT:** create a **Project** or **Custom GPT**, paste `SKILL.md` into **Instructions**, and upload the 5 files from `references/` to **Files / Knowledge**.
     - **Claude:** create a **Project**, paste `SKILL.md` into **Project Instructions**, and upload the `references/` files to **Project Knowledge**.
     - **Gemini:** create a **Gem**, paste `SKILL.md` into **Instructions**, and attach the files from `references/`.
- Make sure **Web Search** is enabled so the assistant can run live lookups on `ttgearlab.com` and `revspin.net`.
