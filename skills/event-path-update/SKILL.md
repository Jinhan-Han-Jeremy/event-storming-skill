---
name: event-path-update
description: "Trigger when the user types 'event path update', '/event-path-update', or asks to update the pathcraft event-storming / story-telling skills to the latest version from GitHub. Works across Claude Code, Gemini CLI, Antigravity, Codex (GPT), Meta Muse, and web AI chats."
license: MIT
metadata:
  author: "Jinhan Han (pathcraft - Path Creator)"
  version: "1.5.0"
  language: "multi"
---

# Event Path Update (`event-path-update`)

Update the installed `event-storming` and `story-telling` skills from `https://github.com/Jinhan-Han-Jeremy/event-storming-skill` to the latest release.

## Procedure
1. Detect how the user's current environment installed the skills (or run the matching command if shell access is available; otherwise print the exact command for the user):
   - **Claude Code (plugin):**
     ```text
     /plugin marketplace update pathcraft
     /plugin update event-storming@pathcraft
     ```
   - **Gemini CLI (native extension):**
     ```bash
     gemini extensions update event-storming
     ```
   - **`npx skills` CLI (Claude Code, Codex/GPT, Gemini CLI, Cursor, etc.):**
     ```bash
     npx skills add Jinhan-Han-Jeremy/event-storming-skill -g
     ```
     *(Omit `-g` to update project-local `.agents/skills/`.)*
   - **Meta AI (Muse Code CLI):**
     ```bash
     git -C event-storming-skill pull
     muse skills install ./event-storming-skill/skills/event-storming --scope user
     ```
   - **Git clone / Junction / Symlink (Antigravity, local sync):**
     ```bash
     git -C <path-to-event-storming-skill> pull
     ```
   - **Web AI chats (Claude.ai, Gemini, ChatGPT, Meta AI, Grok):**
     Direct the user to download the latest `SKILL.md` from `https://github.com/Jinhan-Han-Jeremy/event-storming-skill/tree/main/skills` and replace the file or custom instructions in their Project / Gem / Custom GPT / chat.
2. After updating, report the newly installed version from `CHANGELOG.md` and remind the user to start a new chat session if metadata (`name`/`description`) changed.
