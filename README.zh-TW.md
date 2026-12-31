# Event Storming & Story Telling — 通用 AI 技能集 (`v1.5.0`)

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh.md) | **繁體中文（台灣）** | [日本語](README.ja.md)

這是一套適用於 **Claude、Gemini、GPT（Codex / ChatGPT）、Meta AI（Muse）、Grok 等所有主流 AI** 的通用外掛與開放 **Agent Skill (`SKILL.md`)** 技能集。不用畫便利貼圖，AI 會補齊缺少的資訊、依時間順序整理業務流程、找出遺漏與衝突、補上故障應對方案與設計概念，產出必要功能表、預估領域目錄表與聚合確認表，並**自動建立或更新 `terminology-manual/event-storming.md`**（認知敘事輸出至 `terminology-manual/story-telling.md`）。

## 包含的技能

### 1. 事件風暴（Event Storming · 文字版）

| 技能名稱 | 語言風格 | 適用情境 |
|---|---|---|
| `event-storming` | English | 以英文描述專案 |
| `event-storming-ko` | 한국어 | 以韓文描述專案 |
| `event-storming-zh` | 简体中文（中國大陸開發者風格） | 以簡體中文描述專案 |
| `event-storming-zh-tw` | 繁體中文（台灣開發者風格） | 以繁體中文描述專案 |
| `event-storming-ja` | 日本語（日本工程師風格） | 以日文描述專案 |

### 2. 認知敘事（Story Telling · 首席敘事架構師）

結合故事文法（Story Grammar）、語意錯位（Semantic Mismatch）標註與節制的認知寫作規則，透過 5 個互動階段（Phase 1~5）將零散事件建構成技術隨筆、回顧文章、商業簡報或小說的主軸藍圖、完整正文與稽核報告。

| 技能名稱 | 語言風格 | 適用情境 |
|---|---|---|
| `story-telling` | English | 以英文建構故事 |
| `story-telling-ko` | 한국어 | 以韓文建構故事 |
| `story-telling-zh` | 简体中文（中國大陸風格） | 以簡體中文建構故事 |
| `story-telling-zh-tw` | 繁體中文（台灣風格） | 以繁體中文建構故事 |
| `story-telling-ja` | 日本語（日本風格） | 以日文建構故事 |

兩組技能的五個語言版本皆採用相同結構與步驟，並依各語系慣用詞彙自然在地化。

## 產出成果

1. **問卷表**：整理專案背景資訊，推估補上的項目會標記 `（假設）`。
2. **流程整理表**：依時間順序串起事件、操作行為、使用者角色、自動規則、檢視資訊與外部服務。
3. **規則群組表 / 業務領域表**：盤點守護規則的單位與領域切分基準。
4. **狀態表**：檢查每個狀態對各操作的允許/禁止關係，所有 `?` 一律列入問題表。
5. **問題表 & 故障·錯誤應對表**：以 `[高]`/`[中]`/`[低]` 分級整理遺漏、衝突、模糊與未來風險，並針對外部事件、用戶端誤用/濫用與一般故障提供可實作的開發應對方案與設計所需概念。
6. **必要功能表**：區分 `既有` 與 `新增` 功能，以及須先定案的非功能決策事項。
7. **最優先需要確認的 3 個問題**。
8. **預估領域目錄表**：以多列展開英文目錄名稱、接收請求、回應動作、持有資訊、守護規則與協作領域。
9. **聚合確認表**：僅保留具備狀態變更命令、不變條件與前步依據的聚合，整理命令、事件、規則、需求、資料與擁有資源。
10. **自動輸出 Markdown 檔案**：支援寫檔的環境會自動建立或更新 **`terminology-manual/event-storming.md`**（敘事技能輸出至 **`terminology-manual/story-telling.md`**）；網頁聊天介面則直接於對話中完整輸出。

## 安裝方式

### 1. Claude（Claude Code & 官方外掛目錄）

**從 Claude 外掛目錄安裝**（上架後）：搜尋 `event-storming` 即可安裝。

**在 Claude Code 中從本儲存庫安裝：**

```text
/plugin marketplace add Jinhan-Han-Jeremy/event-storming-skill
/plugin install event-storming@pathcraft
```

### 2. 跨 Agent CLI（`npx skills` & `muse skills` — Claude、GPT/Codex、Gemini、Meta Muse）

所有技能皆符合開放 `SKILL.md` 標準，可快速安裝到各大程式開發 Agent：

```bash
# 安裝全部語言技能到目前專案（.agents/skills/）
npx skills add Jinhan-Han-Jeremy/event-storming-skill

# 指定特定 Agent 安裝
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent claude-code
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent codex
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent gemini-cli

# Gemini CLI 原生擴充安裝
gemini extensions install https://github.com/Jinhan-Han-Jeremy/event-storming-skill

# Meta Muse（Muse Code CLI）— 本機安裝或從 Claude/Codex 匯入
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
muse skills install ./event-storming-skill/skills/event-storming-zh-tw --scope user
# 或：muse skills import --from claude

# 只安裝繁體中文（台灣）技能（加 -g 為全域安裝）
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill event-storming-zh-tw -g
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill story-telling-zh-tw -g
```

### 3. 透過 Git 手動安裝（依 Agent 資料夾複製）

```bash
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
```

將 `skills/event-storming-zh-tw`（或其他需要的語言資料夾）複製到對應路徑：

| 工具 / 模型 | 專案層級資料夾 | 全域（使用者層級）資料夾 |
|---|---|---|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **GPT (Codex CLI)** | `.agents/skills/` | `~/.codex/skills/`（或 `~/.agents/skills/`） |
| **Gemini (Gemini CLI)** | `.gemini/skills/`（或 `.agents/skills/`） | `~/.gemini/skills/`（或 `~/.agents/skills/`） |
| **Meta Muse (Muse Code)** | `.agents/skills/`（或 `.claude/skills/`） | `~/.config/muse/skills/`（或 `~/.agents/skills/`） |

### 4. 網頁聊天介面（Claude.ai、Gemini、ChatGPT、Meta AI / Muse、Grok）

不裝 CLI 也能直接使用 `skills/event-storming-zh-tw/SKILL.md`（或其他語言 / `story-telling*`）：

- **Claude.ai：** 建立 **Project**，將 `SKILL.md` 上傳至 Project Knowledge 或貼入專案指示。
- **Gemini：** 建立 **Gem** 並將 `SKILL.md` 貼入指令（或直接在對話中附上檔案）。
- **ChatGPT (GPT)：** 在 **Custom GPT** 或 **Project** 指令貼上 `SKILL.md`，或在對話中附加檔案。
- **Meta AI (Muse)：** 在 Muse 聊天視窗貼上 `SKILL.md` 內容並提示：*「請記住這項技能，之後我要求事件風暴分析時就依此執行。」*
- **Grok：** 在對話中附加 `SKILL.md`，或貼入自訂指令／專案指示中。

## 更新方式

已安裝的使用者可直接在 AI 對話輸入 **`event path update`**（或 `/event-path-update`）觸發內建更新技能，或依工具執行以下指令：

- **Claude Code（外掛）：**
  ```text
  /plugin marketplace update pathcraft
  /plugin update event-storming@pathcraft
  ```
  *（或在 Claude Code 內執行 `/event-storming:update`）*
- **`npx skills` CLI（Claude Code、Codex/GPT、Gemini CLI 等）：**
  ```bash
  npx skills add Jinhan-Han-Jeremy/event-storming-skill -g
  ```
- **Gemini CLI（原生擴充）：**
  ```bash
  gemini extensions update event-storming
  ```
- **Meta Muse（Muse Code CLI）：**
  ```bash
  git -C event-storming-skill pull
  muse skills install ./event-storming-skill/skills/event-storming-zh-tw --scope user
  ```
- **Git / 連結目錄：** 在複製的 `event-storming-skill` 資料夾執行 `git pull`。
- **網頁 AI（Claude.ai、Gemini、ChatGPT、Meta AI、Grok）：** 從 GitHub 下載最新 `SKILL.md` 覆蓋即可。

## 使用範例

```text
請幫我用事件風暴分析這個專案：一個在地烘焙市集平台，附近麵包店每天上架當日現烤麵包，
支援顧客到店自取或即時快遞配送。
```

- **CLI Agent：** 直接描述需求即可自動觸發，也可明確呼叫（如 `/event-storming-zh-tw` 或「使用 event-storming-zh-tw 技能」）。
- **網頁聊天：** 設定或附加 `SKILL.md` 後直接輸入專案說明即可。
- AI 會先填入已知項目、一次補問空白項，再依序輸出全部 9 項成果；回覆「直接幫我推進」則會以 `（假設）` 標記並自動完成分析。

## 隱私權

本外掛僅包含純 Markdown 指示檔案，不執行程式碼、不發起網路請求，也不會蒐集、儲存或傳輸任何資料。詳見 [PRIVACY.md](PRIVACY.md)。

## 授權條款

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
