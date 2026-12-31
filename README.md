# Event Storming & Story Telling — Universal AI Skills (`v1.5.0`)

**English** | [한국어](README.ko.md) | [简体中文](README.zh.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

A universal AI plugin and open **Agent Skill** (`SKILL.md`) suite built to work across **all major AI assistants — Claude, Gemini, GPT (Codex / ChatGPT), Meta AI (Muse), Grok, and more**. Instead of drawing sticky-note diagrams, the AI asks for missing project information, maps business flows in time order, surfaces gaps, rule conflicts, failure/error mitigations, required features, an estimated domain directory layout, and a confirmed aggregate table—and **automatically creates or updates `terminology-manual/event-storming.md`** (`terminology-manual/story-telling.md` for Story Telling).

## Skills

### 1. Event Storming (Text Edition)

| Skill | Language / Style | Use when |
|---|---|---|
| `event-storming` | English | You describe a software project in English |
| `event-storming-ko` | Korean (한국어) | You describe a software project in Korean |
| `event-storming-zh` | Simplified Chinese (简体中文 · Mainland China dev style) | You describe a software project in Simplified Chinese |
| `event-storming-zh-tw` | Traditional Chinese (繁體中文 · Taiwan dev style) | You describe a software project in Traditional Chinese |
| `event-storming-ja` | Japanese (日本語 · Japanese dev style) | You describe a software project in Japanese |

### 2. Story Telling (Narrative Architect)

Turns scattered real-world incidents into a cohesive Master Plot and finished narrative (tech essay, retrospective, pitch, or fiction) through a 5-phase interactive workflow using Story Grammar, Semantic Mismatch tagging, restrained cognitive writing rules (shallow somatic budget), and a cognitive design audit report.

| Skill | Language / Style | Use when |
|---|---|---|
| `story-telling` | English | You want to structure incidents into a story in English |
| `story-telling-ko` | Korean (한국어) | You want to structure incidents into a story in Korean |
| `story-telling-zh` | Simplified Chinese (简体中文 · Mainland China style) | You want to structure incidents into a story in Simplified Chinese |
| `story-telling-zh-tw` | Traditional Chinese (繁體中文 · Taiwan style) | You want to structure incidents into a story in Traditional Chinese |
| `story-telling-ja` | Japanese (日本語 · Japanese style) | You want to structure incidents into a story in Japanese |

All five language variants in each skill family follow the same structured workflow and output format, localized to each community's natural phrasing.

## What you get

1. **Questionnaire table** – what Claude learned about your project, with guesses marked `(Assumption)`.
2. **Flow table** – every event in time order, with the action, user type, auto rule, viewed info, and external service behind it.
3. **Rule group and business area tables** – the units that guard your business rules, and where to draw boundaries.
4. **State tables** – which actions are allowed in which states, with every unknown raised as an issue.
5. **Issue table & Failure/Error Mitigation table** – missing pieces, conflicts, ambiguities, and future risks graded `[High]`/`[Medium]`/`[Low]`, followed by concrete engineering mitigations and required design concepts for external incidents, client misuse/abuse, and general/data failures.
6. **Required feature table** – existing features versus newly required ones, plus policy decisions that must be made first.
7. **Top 3 questions** to confirm before anything else.
8. **Estimated domain directory table** – multi-row per domain with English directory names, requests received, response activities, data held, rules kept, and collaborating domains.
9. **Confirmed aggregate table** – only aggregates backed by state-changing commands, invariants, and prior steps, with commands, emitted events, rules, requirements, data, and owned resources.
10. **Automatic Markdown file output** – saves or updates **`terminology-manual/event-storming.md`** (and **`terminology-manual/story-telling.md`** for Story Telling) automatically in file-enabled environments, or outputs everything in chat on web apps.

## Installation

### 1. Claude (Claude Code & Plugin Directory)

**From the Claude plugin directory** (once listed): search for `event-storming` and install it.

**From this repository** in Claude Code:

```text
/plugin marketplace add Jinhan-Han-Jeremy/event-storming-skill
/plugin install event-storming@pathcraft
```

**For local testing** (from the repository root):

```bash
claude --plugin-dir .
claude plugin validate .
```

### 2. Multi-Agent CLI (`npx skills` & `muse skills` — Claude, GPT/Codex, Gemini, Meta Muse)

Both skills follow the open `SKILL.md` standard, so you can install them into any supported coding agent:

```bash
# Install for all detected agents in the current project (.agents/skills/)
npx skills add Jinhan-Han-Jeremy/event-storming-skill

# Target a specific agent
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent claude-code
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent codex
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent gemini-cli

# Gemini CLI native extension install
gemini extensions install https://github.com/Jinhan-Han-Jeremy/event-storming-skill

# Meta Muse (Muse Code CLI) — install locally or import from Claude/Codex
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
muse skills install ./event-storming-skill/skills/event-storming --scope user
# or: muse skills import --from claude

# Install only one skill (add -g for global install)
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill event-storming -g
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill story-telling -g
# Replace with -ko, -zh, -zh-tw, or -ja for other languages
```

### 3. Manual Install with Git (by Agent Folder)

Clone the repository and copy the desired language folder(s) under `skills/` into your agent's skills folder:

```bash
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
```

| Tool / Model | Project-level folder | Global (user-level) folder |
|---|---|---|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **GPT (Codex CLI)** | `.agents/skills/` | `~/.codex/skills/` (or `~/.agents/skills/`) |
| **Gemini (Gemini CLI)** | `.gemini/skills/` (or `.agents/skills/`) | `~/.gemini/skills/` (or `~/.agents/skills/`) |
| **Meta Muse (Muse Code)** | `.agents/skills/` (or `.claude/skills/`) | `~/.config/muse/skills/` (or `~/.agents/skills/`) |

### 4. Web Chat Apps (Claude.ai, Gemini, ChatGPT, Meta AI / Muse, Grok)

You can also use the skills on any web AI without a CLI by loading `skills/event-storming/SKILL.md` (or `-ko`, `-zh`, `-zh-tw`, `-ja`, or `story-telling*`):

- **Claude.ai:** Create a **Project** and upload `SKILL.md` to Project Knowledge (or paste into Project Instructions).
- **Gemini:** Create a **Gem** and paste `SKILL.md` into the Gem instructions (or attach it in chat).
- **ChatGPT (GPT):** Create a **Custom GPT** or **Project**, paste `SKILL.md` into Instructions, or attach it to a chat.
- **Meta AI (Muse):** Paste `SKILL.md` into a Muse chat and tell it: *"Remember this skill and use it whenever I ask for Event Storming."*
- **Grok:** Attach `SKILL.md` in a chat or paste it into Custom Instructions / Project instructions.

## Updating

Already installed? Type **`event path update`** (or `/event-path-update`) in any supported AI to trigger the built-in update skill, or run the command for your tool directly:

- **Claude Code (plugin):**
  ```text
  /plugin marketplace update pathcraft
  /plugin update event-storming@pathcraft
  ```
  *(Or run `/event-storming:update` inside Claude Code for guided update steps.)*
- **`npx skills` CLI (Claude Code, Codex/GPT, Gemini CLI, etc.):**
  ```bash
  npx skills add Jinhan-Han-Jeremy/event-storming-skill -g
  ```
  *(Omit `-g` to update project-local `.agents/skills/`.)*
- **Gemini CLI (native extension):**
  ```bash
  gemini extensions update event-storming
  ```
- **Meta Muse (Muse Code CLI):**
  ```bash
  git -C event-storming-skill pull
  muse skills install ./event-storming-skill/skills/event-storming --scope user
  ```
- **Git / Junction / Symlink:** Run `git pull` inside your cloned `event-storming-skill` folder.
- **Web AI chats (Claude.ai, Gemini, ChatGPT, Meta AI, Grok):** Replace the uploaded `SKILL.md` with the latest file from GitHub.

## Usage

In any CLI agent or web chat where the skill is loaded, describe your project and ask for an Event Storming session:

```text
Run an event storming session on my project: a marketplace where local bakers
sell same-day bread to nearby customers, with pickup or courier delivery.
```

- **CLI agents (Claude Code, Codex, Gemini CLI, Muse Code):** The skill triggers automatically from your prompt (or invoke `/event-storming`). When finished, it **creates or updates `terminology-manual/event-storming.md`** (`terminology-manual/story-telling.md` for Story Telling).
- **Web chats (Claude.ai, Gemini, ChatGPT, Meta AI, Grok):** Send your project description after attaching or configuring `SKILL.md`—the full output is printed directly in chat.
- The AI fills in what it already knows, asks only the missing questions in one batch, and then produces all 9 outputs in order. Reply `"just go ahead"` to proceed with clearly marked `(Assumption)` values.

## Privacy

This plugin contains only instructions (Markdown). It runs no code, makes no network requests, and collects, stores, or transmits no data. See [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
