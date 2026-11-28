# Table Tennis Equipment Advisor (Agent Skill)

Интерактивный AI-аналитик и тренер по подбору инвентаря для настольного тенниса в формате **Agent Skill** (основания, накладки, физика отскока, живой поиск метрик **TTGearLab** и отзывов **Revspin.net**).

Interactive physics-based Table Tennis Equipment Analyst & Coach packaged as an **Agent Skill** (blade & rubber analysis, custom racket recommendations, live **TTGearLab** lab metrics, and **Revspin.net** player consensus).

---

## Структура репозитория / Repository Structure

```text
tt-equipment-advisor/
├── SKILL.md                         # Главные инструкции агента / Core skill instructions
└── references/
    ├── blade-construction.md        # Слои оснований и композиты / Blade plies & fibers
    ├── rubber-mechanics.md          # Механика накладок и окно активации / Rubber mechanics
    ├── beginner-builder.md          # Первая сборная ракетка / First custom racket guide
    └── trajectory-magnus.md         # Траектория и эффект Магнуса / Magnus effect & arc
```

---

## Русский

### Вариант 1. Подключить как Agent Skill

Склонируйте репозиторий или скачайте папку `tt-equipment-advisor/`:

```bash
git clone https://github.com/vitalii-marchenko/tt-equipment-advisor.git
```

Затем скопируйте папку `tt-equipment-advisor/` (внутри которой лежат `SKILL.md` и `references/`) в директорию навыков вашей среды:

- **Claude (Claude Code / Claude Desktop):**
  - **Claude Code:** скопируйте папку `tt-equipment-advisor/` в `~/.claude/skills/tt-equipment-advisor/` (глобально) или в `.claude/skills/tt-equipment-advisor/` (для текущего проекта).
  - **Claude.ai / Claude Desktop:** заархивируйте папку `tt-equipment-advisor/` в `.zip` и загрузите в **Settings → Capabilities → Skills**.
- **Gemini / Antigravity:**
  - Скопируйте папку `tt-equipment-advisor/` в директорию навыков воркспейса `.agent/skills/tt-equipment-advisor/` или в глобальную папку навыков `~/.gemini/antigravity/skills/tt-equipment-advisor/` (либо подключите папку через раздел **Skills** в интерфейсе).
- **OpenAI Codex:**
  - Скопируйте папку `tt-equipment-advisor/` в `~/.codex/skills/tt-equipment-advisor/` (глобально) или в `.agents/skills/tt-equipment-advisor/` (внутри проекта).

После подключения просто напишите агенту, например: *«Помоги разобрать мою ракетку для настольного тенниса»* или *«Подбери накладки под моё основание»* — навык активируется автоматически.

### Вариант 2. Использование в обычном веб-чате (ChatGPT, Claude, Gemini)

Если вы не пользуетесь агентскими средами, навык можно запустить прямо в браузере:

1. Откройте файл `tt-equipment-advisor/SKILL.md` и скопируйте всё его содержимое (можно без первых 4 строк между `---`).
2. **Быстрый способ (один чат):** вставьте текст в первое сообщение нового чата в ChatGPT, Claude или Gemini, прикрепите 4 файла из папки `tt-equipment-advisor/references/` и добавьте в конце: *«Начинай»*.
3. **Постоянный ассистент (удобнее всего):**
   - **ChatGPT:** создайте **Project** или **Custom GPT** → вставьте текст `SKILL.md` в поле **Instructions**, а 4 файла из `references/` загрузите в **Files / Knowledge**.
   - **Claude:** создайте **Project** → вставьте `SKILL.md` в **Project Instructions**, а файлы из `references/` добавьте в **Project Knowledge**.
   - **Gemini:** создайте **Gem** → вставьте `SKILL.md` в **Instructions** и прикрепите файлы из `references/`.
4. Включите **веб-поиск (Web Search)** в настройках чата, чтобы ассистент мог в реальном времени проверять лабораторные замеры на `ttgearlab.com` и отзывы игроков на `revspin.net`.

---

## English

### Option 1. Install as an Agent Skill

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

### Option 2. Use in a Regular Web Chat (ChatGPT, Claude, Gemini)

If you don't use agentic coding tools, you can run this advisor in any standard web chat:

1. Open `tt-equipment-advisor/SKILL.md` and copy its contents (you may omit the 4-line YAML frontmatter between `---`).
2. **Quick one-off chat:** paste the text into your first message in ChatGPT, Claude, or Gemini, attach the 4 files from `tt-equipment-advisor/references/`, and add *"Start"* at the end.
3. **Reusable assistant (recommended):**
   - **ChatGPT:** create a **Project** or **Custom GPT**, paste `SKILL.md` into **Instructions**, and upload the 4 files from `references/` to **Files / Knowledge**.
   - **Claude:** create a **Project**, paste `SKILL.md` into **Project Instructions**, and upload the `references/` files to **Project Knowledge**.
   - **Gemini:** create a **Gem**, paste `SKILL.md` into **Instructions**, and attach the files from `references/`.
4. Make sure **Web Search** is enabled so the assistant can run live lookups on `ttgearlab.com` and `revspin.net`.
