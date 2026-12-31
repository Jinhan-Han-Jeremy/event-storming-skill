# Event Storming & Story Telling — 通用 AI 技能集 (`v1.5.0`)

[English](README.md) | [한국어](README.ko.md) | **简体中文** | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

一套面向 **Claude、Gemini、GPT（Codex / ChatGPT）、Meta AI（Muse）、Grok 等所有主流 AI** 的通用插件与开放 **Agent Skill (`SKILL.md`)** 技能集。无需画便利贴白板，AI 会先补齐缺失信息，再按时间顺序梳理业务事件、排查遗漏与冲突、补充故障应对方案与设计概念，输出需求功能表、预估领域目录表与聚合确认表，并**自动创建或更新 `terminology-manual/event-storming.md`**（认知叙事输出至 `terminology-manual/story-telling.md`）。

## 包含的技能

### 1. 事件风暴（Event Storming · 文本版）

| 技能名称 | 语言风格 | 适用场景 |
|---|---|---|
| `event-storming` | English | 英文描述项目 |
| `event-storming-ko` | 한국어 | 韩文描述项目 |
| `event-storming-zh` | 简体中文（中国大陆开发者风格） | 简体中文描述项目 |
| `event-storming-zh-tw` | 繁體中文（台灣開發者風格） | 繁体中文描述项目 |
| `event-storming-ja` | 日本語（日本のエンジニア向け） | 日文描述项目 |

### 2. 认知叙事（Story Telling · 首席叙事架构师）

结合故事语法（Story Grammar）、语义错位（Semantic Mismatch）标注与克制的认知写作规则，按 5 个交互阶段（Phase 1~5）将零散事件重构成技术随笔、复盘、路演或小说的主线蓝图、成稿与认知设计审计报告。

| 技能名称 | 语言风格 | 适用场景 |
|---|---|---|
| `story-telling` | English | 英文构建叙事 |
| `story-telling-ko` | 한국어 | 韩文构建叙事 |
| `story-telling-zh` | 简体中文（中国大陆风格） | 简体中文构建叙事 |
| `story-telling-zh-tw` | 繁體中文（台灣風格） | 繁体中文构建叙事 |
| `story-telling-ja` | 日本語（日本向け） | 日文构建叙事 |

每套技能的五种语言版本均保持一致的结构与方法，并按各语言地区的表达习惯进行了本地化。

## 输出成果

1. **问卷汇总表**：整理已收集的项目信息，推演补齐项标明 `（假设）`。
2. **流程总表**：按时间顺序串联事件、操作指令、用户角色、自动规则、参考信息与外部服务。
3. **规则组表 / 业务域表**：识别守护业务规则的单元以及业务域切分依据。
4. **状态矩阵表**：逐一校验状态与操作的允许/禁止关系，所有 `?` 自动进入问题表。
5. **问题表 & 故障·异常应对表**：按 `[高]`/`[中]`/`[低]` 分级梳理遗漏、冲突、模糊与潜在风险，并针对外部事件、客户端误用/滥用与一般故障给出可落地的研发应对方案与设计所需概念。
6. **需求功能表**：区分 `已有` 与 `新增` 功能，以及需先拍板的非功能待决策项。
7. **最优先确认的 3 个问题**。
8. **预估领域目录表**：按多行展开英文目录命名、接收请求、响应动作、掌握数据、守卫规则与协作领域。
9. **聚合确认表**：仅筛选同时具备状态变更命令、不变量与前步依据的聚合，汇总命令、事件、规则、需求、数据与自有资源。
10. **自动写入 Markdown 文件**：支持写文件的环境会自动创建或更新 **`terminology-manual/event-storming.md`**（叙事技能写入 **`terminology-manual/story-telling.md`**）；网页端则在对话中完整输出。

## 安装方式

### 1. Claude（Claude Code & 官方插件目录）

**通过 Claude 插件目录**（审核上架后）：搜索 `event-storming` 直接安装。

**在 Claude Code 中通过本仓库安装：**

```text
/plugin marketplace add Jinhan-Han-Jeremy/event-storming-skill
/plugin install event-storming@pathcraft
```

### 2. 多 Agent CLI（`npx skills` & `muse skills` — Claude、GPT/Codex、Gemini、Meta Muse）

所有技能均符合开放 `SKILL.md` 规范，可快速安装到主流编程 Agent：

```bash
# 安装全部语言技能到当前项目（.agents/skills/）
npx skills add Jinhan-Han-Jeremy/event-storming-skill

# 指定目标 Agent 安装
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent claude-code
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent codex
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent gemini-cli

# Gemini CLI 原生扩展安装
gemini extensions install https://github.com/Jinhan-Han-Jeremy/event-storming-skill

# Meta Muse（Muse Code CLI）— 本地安装或从 Claude/Codex 导入
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
muse skills install ./event-storming-skill/skills/event-storming-zh --scope user
# 或：muse skills import --from claude

# 仅安装简体中文技能（加 -g 为全局安装）
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill event-storming-zh -g
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill story-telling-zh -g
```

### 3. 通过 Git 手动安装（按 Agent 目录复制）

```bash
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
```

将 `skills/event-storming-zh`（或其他所需语言目录）复制到对应路径：

| 工具 / 模型 | 项目级目录 | 全局（用户级）目录 |
|---|---|---|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **GPT (Codex CLI)** | `.agents/skills/` | `~/.codex/skills/`（或 `~/.agents/skills/`） |
| **Gemini (Gemini CLI)** | `.gemini/skills/`（或 `.agents/skills/`） | `~/.gemini/skills/`（或 `~/.agents/skills/`） |
| **Meta Muse (Muse Code)** | `.agents/skills/`（或 `.claude/skills/`） | `~/.config/muse/skills/`（或 `~/.agents/skills/`） |

### 4. 网页端对话应用（Claude.ai、Gemini、ChatGPT、Meta AI / Muse、Grok）

无需安装 CLI，直接使用 `skills/event-storming-zh/SKILL.md`（或其他语言 / `story-telling*`）即可：

- **Claude.ai：** 新建 **Project**，将 `SKILL.md` 上传到 Project Knowledge 或粘贴进项目指令。
- **Gemini：** 新建 **Gem**，将 `SKILL.md` 粘贴进 Gem 指令（或在对话中直接上传）。
- **ChatGPT (GPT)：** 在 **Custom GPT** 或 **Project** 指令中粘贴 `SKILL.md`，或在对话中作为附件上传。
- **Meta AI (Muse)：** 在 Muse 对话框中粘贴 `SKILL.md` 内容，并提示：*“请记住这个技能，今后当我要求做事件风暴时按此执行。”*
- **Grok：** 在对话中上传 `SKILL.md` 或将其粘贴到自定义指令 / 项目指令中。

## 更新方法

已安装的用户可直接在 AI 对话中输入 **`event path update`**（或 `/event-path-update`）触发内置更新技能，或按所用工具执行以下命令：

- **Claude Code（插件）：**
  ```text
  /plugin marketplace update pathcraft
  /plugin update event-storming@pathcraft
  ```
  *（或在 Claude Code 内执行 `/event-storming:update`）*
- **`npx skills` CLI（Claude Code、Codex/GPT、Gemini CLI 等）：**
  ```bash
  npx skills add Jinhan-Han-Jeremy/event-storming-skill -g
  ```
- **Gemini CLI（原生扩展）：**
  ```bash
  gemini extensions update event-storming
  ```
- **Meta Muse（Muse Code CLI）：**
  ```bash
  git -C event-storming-skill pull
  muse skills install ./event-storming-skill/skills/event-storming-zh --scope user
  ```
- **Git / 软链接：** 在克隆的 `event-storming-skill` 目录中执行 `git pull`。
- **网页端 AI（Claude.ai、Gemini、ChatGPT、Meta AI、Grok）：** 从 GitHub 获取最新 `SKILL.md` 替换即可。

## 使用示例

```text
请用事件风暴帮我梳理这个项目：一个社区烘焙电商平台，附近面包店每天现烤上架，
支持顾客自提或同城闪送。
```

- **CLI Agent：** 输入需求即可自动触发，也可显式指定（如 `/event-storming-zh` 或“使用 event-storming-zh 技能”）。
- **网页端对话：** 挂载或配置 `SKILL.md` 后直接发送项目描述。
- AI 会先填好已知项、一次性追问空缺项，再按顺序输出全部 9 份成果；回复“你看着推进”即自动以 `（假设）` 标注继续执行。

## 隐私说明

本插件仅包含纯 Markdown 指令文档，不执行本地代码、不发起网络请求、不收集或传输任何数据。详见 [PRIVACY.md](PRIVACY.md)。

## 开源协议

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
