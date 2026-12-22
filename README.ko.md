# Event Storming for Claude (이벤트 스토밍)

[English](README.md) | **한국어** | [简体中文](README.zh.md) | [繁體中文（台灣）](README.zh-TW.md) | [日本語](README.ja.md)

설명한 프로젝트를 **텍스트 이벤트 스토밍**으로 분석하는 Claude 플러그인이자 오픈 **Agent Skill (`SKILL.md`)**입니다. **Claude, GPT(Codex / ChatGPT), Gemini, Meta Muse**에서 모두 사용할 수 있습니다. 포스트잇 그림을 그리는 대신, AI가 빠진 정보를 질문으로 채우고 업무에서 일어나는 일을 시간순으로 정리한 뒤, 누락·규칙 간 모순·앞으로 생길 문제를 체계적으로 찾아 표로 정리합니다. 마지막에는 실제 개발에 쓸 추정 도메인 디렉토리 표와 애그리거트 확정 표까지 만들어 줍니다.

## 스킬

### 1. 이벤트 스토밍 (Event Storming · 텍스트판)

| 스킬 | 언어 / 스타일 | 사용 시점 |
|---|---|---|
| `event-storming` | 영어 (English) | 영어로 프로젝트를 설명할 때 |
| `event-storming-ko` | 한국어 | 한국어로 프로젝트를 설명할 때 |
| `event-storming-zh` | 중국어 간체 (简体中文 · 중국 본토 개발자 스타일) | 중국어 간체로 설명할 때 |
| `event-storming-zh-tw` | 중국어 번체 (繁體中文 · 대만 개발자 스타일) | 대만 번체로 설명할 때 |
| `event-storming-ja` | 일본어 (日本語 · 일본 개발자 스타일) | 일본어로 설명할 때 |

### 2. 스토리텔링 (Story Telling · 서사 아키텍트)

흩어진 여러 현실 사건을 인지심리학의 이야기 문법(Story Grammar), 언어 충돌(Semantic Mismatch) 태깅, 얕은 신체 감각 총량제 기반의 5단계(Phase 1~5) 대화형 워크플로우로 구조화해 기술 에세이·회고록·피칭·소설의 마스터 플롯, 완성 본문, 인지 설계 감사 리포트를 작성합니다.

| 스킬 | 언어 / 스타일 | 사용 시점 |
|---|---|---|
| `story-telling` | 영어 (English) | 영어로 사건들을 스토리로 엮을 때 |
| `story-telling-ko` | 한국어 | 한국어로 사건들을 스토리로 엮을 때 |
| `story-telling-zh` | 중국어 간체 (简体中文 · 중국 본토 스타일) | 중국어 간체로 스토리 설계 시 |
| `story-telling-zh-tw` | 중국어 번체 (繁體中文 · 대만 스타일) | 대만 번체로 스토리 설계 시 |
| `story-telling-ja` | 일본어 (日本語 · 일본 스타일) | 일본어로 스토리 설계 시 |

각 스킬 군의 5개 언어판은 동일한 절차와 결과 구조를 따르며, 각 언어권 표현에 맞춰 자연스럽게 현지화되어 있습니다.

## 결과물

1. **질문지 표**: 프로젝트 정보 정리. 추측한 답은 `(가정)` 표시
2. **흐름 정리 표**: 일어난 일을 시간순으로, 행동·유저 유형·자동 규칙·보는 정보·외부 서비스와 함께 정리
3. **규칙 묶음 표 / 업무 영역 표**
4. **상태 표**: 상태별로 가능한 행동, 모르는 칸은 이슈로 올림
5. **이슈 표**: 누락·충돌·모호·미래 위험을 `[높음]`/`[중간]`/`[낮음]`으로 등급화하고 확인 질문 포함
6. **필요 기능 표**: 이미 있는 기능과 새로 필요한 기능, 먼저 정해야 할 결정 사항
7. **가장 먼저 확인해야 할 질문 3개**
8. **추정 도메인 디렉토리 표**: 영문 디렉토리 이름, 받는 요청, 지키는 규칙, 함께 일하는 도메인
9. **애그리거트 확정 표**: 상태 변경 명령·불변식·앞 단계 근거가 있는 애그리거트만 선별해 명령, 이벤트, 규칙, 요구사항, 보유 데이터, 소유 자원 정리

## 설치

### 1. Claude (Claude Code & 공식 디렉토리)

**Claude 플러그인 디렉토리에서** (등록 후): `event-storming`을 검색해 설치합니다.

**이 저장소에서** (Claude Code):

```text
/plugin marketplace add Jinhan-Han-Jeremy/event-storming-skill
/plugin install event-storming@pathcraft
```

### 2. 멀티 에이전트 CLI (`npx skills` & `muse skills` — Claude, GPT/Codex, Gemini, Meta Muse)

스킬들은 표준 `SKILL.md` 규격을 따르므로 각 CLI 에이전트에 바로 설치할 수 있습니다.

```bash
# 현재 프로젝트에서 감지된 에이전트에 설치 (.agents/skills/)
npx skills add Jinhan-Han-Jeremy/event-storming-skill

# 특정 에이전트만 지정해서 설치
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent claude-code
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent codex
npx skills add Jinhan-Han-Jeremy/event-storming-skill --agent gemini-cli

# Meta Muse (Muse Code CLI) — 로컬 설치 또는 Claude/Codex에서 가져오기
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
muse skills install ./event-storming-skill/skills/event-storming-ko --scope user
# 또는: muse skills import --from claude

# 원하는 스킬만 전역(-g) 설치
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill event-storming-ko -g
npx skills add Jinhan-Han-Jeremy/event-storming-skill --skill story-telling-ko -g
# 다른 언어는 접미사를 -zh, -zh-tw, -ja 또는 생략(영문)으로 지정
```

### 3. Git으로 직접 설치 (에이전트별 폴더 복사)

저장소를 클론한 뒤 `skills/` 아래 원하는 언어 폴더를 아래 경로에 복사합니다.

```bash
git clone https://github.com/Jinhan-Han-Jeremy/event-storming-skill.git
```

| 도구 / 모델 | 프로젝트 폴더 | 전역(사용자) 폴더 |
|---|---|---|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **GPT (Codex CLI)** | `.agents/skills/` | `~/.codex/skills/` (또는 `~/.agents/skills/`) |
| **Gemini (Gemini CLI)** | `.gemini/skills/` (또는 `.agents/skills/`) | `~/.gemini/skills/` (또는 `~/.agents/skills/`) |
| **Meta Muse (Muse Code)** | `.agents/skills/` (또는 `.claude/skills/`) | `~/.config/muse/skills/` (또는 `~/.agents/skills/`) |

### 4. 웹 채팅 서비스 (Claude.ai, ChatGPT, Gemini, Meta Muse)

CLI 없이 웹에서도 `skills/event-storming-ko/SKILL.md`(또는 영어·중국어·대만어·일본어 파일)를 바로 쓸 수 있습니다.

- **Claude.ai:** **프로젝트(Projects)**를 만들고 `SKILL.md`를 프로젝트 지식에 업로드하거나 지침에 붙여 넣습니다.
- **ChatGPT (GPT):** **Custom GPT** 또는 **프로젝트** 지침에 `SKILL.md`를 붙여 넣거나 대화에 파일로 첨부합니다.
- **Gemini:** **Gem**을 만들어 지침에 `SKILL.md` 내용을 붙여 넣거나 대화에 첨부합니다.
- **Meta Muse:** Muse 채팅창에 `SKILL.md` 내용을 붙여 넣고 *"이 스킬을 기억하고 이벤트 스토밍을 요청할 때마다 사용해 줘"*라고 지시합니다.

## 사용법

스킬을 설치하거나 불러온 상태에서 프로젝트를 설명하고 이벤트 스토밍을 요청합니다.

```text
내 프로젝트로 이벤트 스토밍 해줘: 동네 빵집이 당일 구운 빵을 근처 손님에게 파는
마켓플레이스이고, 직접 픽업이나 퀵 배송을 지원해.
```

- **CLI 에이전트 (Claude Code, Codex, Gemini CLI, Muse Code):** 위처럼 요청하면 자동으로 스킬이 실행되며, 필요하면 `/event-storming-ko` 또는 "event-storming-ko 스킬로 진행해줘"처럼 직접 지정할 수 있습니다.
- **웹 채팅 (Claude.ai, ChatGPT, Gemini, Meta Muse):** `SKILL.md`를 지침에 넣거나 첨부한 상태에서 프로젝트 설명을 입력하면 됩니다.
- AI가 이미 아는 내용은 채우고 빈 항목만 한 번에 질문한 뒤 9가지 결과물을 순서대로 출력합니다. `"알아서 진행"`이라고 답하면 `(가정)` 표시와 함께 바로 진행합니다.

## 개인정보

이 플러그인은 지시문(Markdown)만 포함합니다. 코드를 실행하지 않고, 네트워크 요청을 하지 않으며, 어떤 데이터도 수집·저장·전송하지 않습니다. [PRIVACY.md](PRIVACY.md)를 참고하세요.

## 라이선스

[MIT](LICENSE) © 2026 Jinhan Han (pathcraft - Path Creator)
