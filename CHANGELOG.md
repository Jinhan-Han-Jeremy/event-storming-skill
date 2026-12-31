# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.5.0] - 2026-12-31

### Added
- **Failure & Error Mitigation Table** right below the Issue Table in all 5 `event-storming` skills, covering external incidents, client misuse/abuse, and general/data failures with concrete engineering mitigations and required design concepts.
- **Automatic Markdown output:** `event-storming*` creates/updates `terminology-manual/event-storming.md` and `story-telling*` creates/updates `terminology-manual/story-telling.md`.
- **`/event-storming:update` command** (`commands/update.md`) and update instructions across all 5 READMEs.
- Universal AI compatibility guides across **Claude, Gemini, GPT (Codex / ChatGPT), Meta AI (Muse), and Grok**.

### Changed
- Removed redundant Step 2-3 sub-step (folded into Step 3), simplified `[Terms]` table to meaning + example, and compacted Step 6 self-check.
- Updated Estimated Domain Directory Table to multi-row per domain layout.

## [1.2.0] - 2026-12-13

### Added
- `event-storming-zh` skill (Simplified Chinese, Mainland China developer style).
- `event-storming-zh-tw` skill (Traditional Chinese, Taiwan developer style).
- `event-storming-ja` skill (Japanese developer style).
- Localized `README.zh.md`, `README.zh-TW.md`, and `README.ja.md`, plus unified language switchers and multi-agent guides (Claude, GPT, Gemini, Qwen).

## [1.1.0] - 2026-12-09

### Added
- Confirmed Aggregate Table at the end of Step 5 for both `event-storming` (English) and `event-storming-ko` (Korean) skills, with inclusion filters, causal/boundary rules, and `-` fallback for unrelated cells.

## [1.0.0] - 2026-11-23

### Added
- `event-storming` skill (English).
- `event-storming-ko` skill (Korean).
- Plugin manifest, marketplace manifest, MIT license, and privacy policy.
