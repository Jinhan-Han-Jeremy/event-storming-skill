# Event Storming（イベントストーミング・テキスト版）

[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh.md) | [繁體中文（台灣）](README.zh-TW.md) | **日本語**

**Claude** プラグインおよびオープンな **Agent Skill (`SKILL.md`)** として使える**テキスト版イベントストーミング**スキルです。**Claude・GPT（Codex / ChatGPT）・Gemini・Meta Muse** のすべてで利用できます。付箋で図を描く代わりに、AI が不足情報をヒアリングで補完し、業務上の出来事を時系列に整理したうえで、仕様の抜け漏れ・ルール矛盾・将来リスクを体系的に抽出します。最後には実開発でそのまま使える推定ドメインディレクトリ表と確定アグリゲート表まで出力します。

## 収録スキル

### 1. イベントストーミング（Event Storming・テキスト版）

| スキル名 | 言語スタイル | 用途 |
|---|---|---|
| `event-storming` | English | 英語でプロジェクトを説明するとき |
| `event-storming-ko` | 한국어 | 韓国語でプロジェクトを説明するとき |
| `event-storming-zh` | 简体中文（中国本土エンジニア向け） | 簡体字中国語で説明するとき |
| `event-storming-zh-tw` | 繁體中文（台湾エンジニア向け） | 繁体字中国語で説明するとき |
| `event-storming-ja` | 日本語（日本のエンジニア向け） | 日本語でプロジェクトを説明するとき |

### 2. ストーリーテリング（Story Telling・主席ナラティブ・アーキテクト）

点在する複数の現実事象を、物語文法（Story Grammar）、意味衝突（Semantic Mismatch）タギング、浅い身体感覚の総量規制を備えた5段階（Phase 1〜5）の対話ワークフローで整理し、技術エッセイ・振り返り・ピッチ・小説のマスタープロット、完成本文、認知設計監査レポートを作成します。

| スキル名 | 言語スタイル | 用途 |
|---|---|---|
| `story-telling` | English | 英語で出来事を物語に構成するとき |
| `story-telling-ko` | 한국어 | 韓国語で出来事を物語に構成するとき |
| `story-telling-zh` | 简体中文（中国本土向け） | 簡体字中国語で物語を構成するとき |
| `story-telling-zh-tw` | 繁體中文（台湾向け） | 繁体字中国語で物語を構成するとき |
| `story-telling-ja` | 日本語（日本の実務者向け） | 日本語で出来事を物語に構成するとき |

各スキル群の5言語版は共通の手順・構造を持ち、各言語圏の自然な表現へ最適化しています。

## 出力される成果物

1. **ヒアリング表**：把握したプロジェクト情報の一覧。推測で補った項目は `（仮定）` を付与。
2. **フロー整理表**：時系列の出来事・アクション・ユーザー種別・自動ルール・参照情報・外部サービスを整理。
3. **ルール群表 / 業務領域表**：ルールを守る単位と業務領域の分割基準を整理。
4. **状態表**：各状態で許可・禁止されるアクションを点検し、不明点 `?` はすべて課題表へ起票。
5. **課題表**：漏れ・矛盾・曖昧・将来リスクを `[高]` / `[中]` / `[低]` で重要度付けし、確認質問を添付。
6. **必要機能表**：`既存` と `新規` の機能一覧、および先に方針決定が必要な「機能以外の決定事項」。
7. **最優先で確認すべき質問 3 つ**。
8. **推定ドメインディレクトリ表**：英語ディレクトリ名、受けるリクエスト、応答処理、保有情報、守るべきルール、連携ドメイン。
9. **確定アグリゲート表**：状態変更コマンド・不変条件・前ステップ根拠が揃うアグリゲートだけを厳選し、コマンド・イベント・ルール・要件・データ・リソースを整理。

## インストール方法

### 1. Claude（Claude Code & 公式ディレクトリ）

**Claude プラグインディレクトリから**（掲載後）：`event-storming` を検索してインストールします。

**Claude Code でこのリポジトリからインストール：**

```text
/plugin marketplace add Jinhan-Han-Jeremy/event-storming-skill
/plugin install event-storming@pathcraft
```

### 2. マルチエージェント CLI（`npx skills` & `muse skills` — Claude・GPT/Codex・Gemini・Meta Muse）

すべてのスキルはオープンな `SKILL.md` 仕様に準拠しているため、主要コーディングエージェントへ手軽に導入できます。

```bash
# 全言語スキルを現在のプロジェクトへインストール（.agents/skills/）
npx skills add Jinhan-Han-Jeremy/event-storming-skill

# 対象エージェントを指定してインストール
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent claude-code
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent codex
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent gemini-cli

# Meta Muse（Muse Code CLI）— ローカル導入、または Claude/Codex から取り込み
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
muse skills install ./event-storming-skill/skills/event-storming-ja --scope user
# または：muse skills import --from claude

# 日本語スキルのみグローバル(-g)インストール
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill event-storming-ja -g
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill story-telling-ja -g
```

### 3. Git による手動インストール（エージェント別フォルダ）

```bash
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
```

`skills/event-storming-ja`（または必要な言語フォルダ）を以下のパスへコピーします。

| ツール / モデル | プロジェクト単位 | グローバル（ユーザー単位） |
|---|---|---|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **GPT (Codex CLI)** | `.agents/skills/` | `~/.codex/skills/`（または `~/.agents/skills/`） |
| **Gemini (Gemini CLI)** | `.gemini/skills/`（または `.agents/skills/`） | `~/.gemini/skills/`（または `~/.agents/skills/`） |
| **Meta Muse (Muse Code)** | `.agents/skills/`（または `.claude/skills/`） | `~/.config/muse/skills/`（または `~/.agents/skills/`） |

### 4. Web チャット（Claude.ai・ChatGPT・Gemini・Meta Muse）

CLI なしでも `skills/event-storming-ja/SKILL.md` を読み込んで使えます。

- **Claude.ai：** **Project** を作成し、`SKILL.md` を Project Knowledge にアップロード、またはプロジェクト指示に貼り付けます。
- **ChatGPT (GPT)：** **Custom GPT** または **Project** の指示欄に `SKILL.md` を貼り付けるか、チャットに添付します。
- **Gemini：** **Gem** を作成して指示欄に `SKILL.md` を貼り付けるか、チャットに添付します。
- **Meta Muse：** Muse チャットに `SKILL.md` を貼り付け、*「このスキルを記憶し、イベントストーミングを依頼したときに使って」*と指示します。

## 使い方

```text
次のプロジェクトでイベントストーミングをしてほしい：地元のパン屋が当日焼いたパンを
近隣の購入者へ販売するマーケットプレイスで、店頭受取と即日配達に対応する。
```

- **CLI エージェント：** 上のように依頼すると自動で起動します。`/event-storming-ja` や「event-storming-ja スキルで実行して」と明示しても使えます。
- **Web チャット：** `SKILL.md` を設定・添付した状態でプロジェクト概要を送るだけで開始します。
- AI が既知の項目を埋め、不足分だけをまとめて質問したうえで全9成果物を順番に出力します。「お任せで進めて」と返答すると `（仮定）` 付きで最後まで進めます。

## プライバシー

本プラグインは Markdown 形式の指示ファイルのみで構成されています。コード実行・外部通信・データ収集は一切行いません。詳細は [PRIVACY.md](PRIVACY.md) をご覧ください。

## ライセンス

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
