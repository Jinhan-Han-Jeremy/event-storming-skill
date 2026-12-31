---
description: "Update the event-storming and story-telling skills from Jinhan-Han-Jeremy/event-storming-skill to the latest version."
---

# Update Event Storming & Story Telling Skills

Help the user update their installed `event-storming` and `story-telling` skills to the latest version from `https://github.com/Jinhan-Han-Jeremy/event-storming-skill`.

1. Detect how the user installed the skills (or ask which tool they are using):
   - **Claude Code plugin:** instruct or run:
     ```text
     /plugin marketplace update pathcraft
     /plugin update event-storming@pathcraft
     ```
   - **`npx skills` CLI (Claude Code, Codex/GPT, Gemini CLI, etc.):** run:
     ```bash
     npx skills add Jinhan-Han-Jeremy/event-storming-skill -g
     ```
     *(or omit `-g` to update project-local `.agents/skills/`)*
   - **Gemini CLI (native extension):** run:
     ```bash
     gemini extensions update event-storming
     ```
   - **Meta Muse (Muse Code CLI):** run:
     ```bash
     git -C event-storming-skill pull
     muse skills install ./event-storming-skill/skills/<skill-name> --scope user
     ```
   - **Git clone / Junction / Symlink:** run `git pull` inside the cloned `event-storming-skill` directory.
   - **Web AI chats (Claude.ai, Gemini, ChatGPT, Meta AI, Grok):** download the latest `SKILL.md` from `https://github.com/Jinhan-Han-Jeremy/event-storming-skill/tree/main/skills` and replace the file/instructions in their Project, Gem, Custom GPT, or chat.
2. Confirm the updated version matches the latest release in `CHANGELOG.md`.
