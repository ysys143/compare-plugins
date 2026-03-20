# Claude Code Plugin 교차 비교분석

> 분석 대상: CWF (claude-plugins), OMC (oh-my-claudecode), gstack, GSD (get-shit-done), Beads
> 분석 방식: 공통 문제 영역별 4개 도구의 해법 비교
> 분석일: 2026-03-20

---

## 목차

1. [한눈에 보기](#1-한눈에-보기)
2. [Context Preservation — 컨텍스트 보존](#2-context-preservation--컨텍스트-보존)
3. [Planning Pipeline — 계획 수립 파이프라인](#3-planning-pipeline--계획-수립-파이프라인)
4. [Parallel Execution — 병렬 실행](#4-parallel-execution--병렬-실행)
5. [Hook Architecture — 훅 시스템](#5-hook-architecture--훅-시스템)
6. [Quality Gates — 품질 검증 게이트](#6-quality-gates--품질-검증-게이트)
7. [Multi-AI Integration — 외부 AI 연동](#7-multi-ai-integration--외부-ai-연동)
8. [State Persistence — 상태 영속화](#8-state-persistence--상태-영속화)
9. [Skill Extensibility — 스킬 확장성](#9-skill-extensibility--스킬-확장성)
10. [종합: 패턴과 철학](#10-종합-패턴과-철학)

---

## 1. 한눈에 보기

| | CWF | OMC | gstack | GSD | Beads |
|-|-----|-----|--------|-----|-------|
| **핵심 은유** | 거버넌스 레이어 | 오케스트레이터 | 소프트웨어 팩토리 | 파이프라인 엔진 | 그래프 태스크 DB |
| **Context 보존 방식** | SessionStart 훅 자동 주입 | PreCompact 훅 + 다중 레이어 | 없음 (수동) | pause/resume 수동 핸드오프 | `bd prime` (PostCompact 재주입) + 2-tier memory decay |
| **계획 검증 단계** | 1단계 (증거 기반 plan) | 3단계 (Planner/Architect/Critic) | 3단계 역할 분리 (CEO/Eng/Design) | 3단계 (discuss/plan/execute) | 없음 (태스크 트래커, 플래너 아님) |
| **병렬화 방식** | 2-lane research 병렬 | Unlimited (ultrawork) | Sprint 병렬 (Conductor) | Wave 기반 (depends_on) | `bd ready` + `bd --claim` (원자적 태스크 클레임) |
| **훅 수** | 8개 훅 포인트 (shell) | 11개 훅 포인트 (Node.js) | 없음 (skill 내장) | 4개 훅 (JS) | git hooks 2개 (pre-commit, post-merge) + MCP |
| **코드 리뷰 방식** | 6-reviewer 병렬 (내/외부 혼합) | verifier 에이전트 (증거 기반) | 2-pass + WTF-likelihood | 없음 (advisory) | `bd doctor` (워크플로우 무결성만) |
| **외부 AI** | Codex + Gemini (review slot) | Codex + Gemini (tmux/team) | Codex (review/challenge/consult) | 없음 (Claude 전용) | 없음 |
| **상태 저장 포맷** | YAML + TSV + JSON | JSON + SQLite + Markdown | JSON (daemon only) | Markdown + JSON | SQL (Dolt) |
| **Git 추적 여부** | gitignored | gitignored | gitignored | **committed** | **refs/dolt/data 자동** |
| **스킬 검증** | CORCA 게이트 (deterministic) | frontmatter 스키마 | LLM-judge E2E eval | 없음 | 없음 |

---

## 2. Context Preservation — 컨텍스트-보존

### 문제 정의
Claude Code는 컨텍스트 윈도우가 가득 차면 자동으로 compact(압축)한다. 이때 진행 중인 모드 상태, 결정 사항, 작업 위치 등이 소실된다. 4개 도구가 이 문제를 어떻게 다르게 해결하는가?

---

### CWF

**트리거:** `SessionStart` 훅, `compact` 소스 감지 시 자동 실행

**보존 대상 (`cwf-state.yaml` live 섹션):**
```yaml
live:
  session_id: "xxx"
  dir: "/path/to/project"
  branch: "feature/auth"
  phase: "impl"           # 현재 워크플로우 단계
  task: "step 3: add JWT"
  key_files: [...]        # 반드시 다시 읽어야 할 파일들
  dont_touch: [...]       # 수정 금지 파일
  decisions: [...]        # 결정 요약
  decision_journal: [...]  # 결정 + 근거 + 출처 전체
  worktree_root: "..."
  worktree_branch: "..."
```

**추가 보존:** `.git/cwf-session-worktree-map.tsv` — session_id -> worktree path 매핑

**복구 메커니즘:** `compact-context.sh`가 live 섹션을 파싱해 `hookSpecificOutput.additionalContext` JSON으로 주입. 최근 대화 3턴 (`/tmp/cwf-session-log-{id}/out_file`의 100줄 이내)도 함께 주입.

**특징:** 워크트리 바인딩 검증 포함 — 잘못된 디렉토리에서 재개할 경우 경고 주입.

---

### OMC

**트리거:** `PreCompact` 훅 (compact 직전), `SessionStart` 훅 (세션 시작)

**보존 레이어 (3중):**

1. **체크포인트 JSON** (`.omc/state/checkpoints/{timestamp}.json`):
   ```json
   {
     "active_modes": {
       "autopilot": { "phase": "...", "originalIdea": "..." },
       "ralph":     { "iteration": 3, "prompt": "..." },
       "ultrawork":  { "original_prompt": "..." },
       "ultraqa":    { "cycle": 2, "prompt": "..." }
     },
     "todo_summary": { "pending": 3, "in_progress": 1, "completed": 7 },
     "background_jobs": {
       "active": [...],   // SQLite jobs.db에서 조회
       "recent": [...]
     }
   }
   ```

2. **Project Memory** (`.omc/project-memory.json`):
   - techStack, build/test 커맨드, conventions, userDirectives
   - SessionStart 시 자동 재스캔 (staleness 감지 포함)
   - 포맷: `systemMessage`로 재주입

3. **Notepad** (`.omc/notepad.md`):
   - Priority 섹션: 500자 이내, 항상 로드
   - Working 섹션: 타임스탬프, 7일 후 자동 pruning
   - Manual 섹션: 삭제 안됨

**동시성 처리:** per-directory mutex (`Map<string, Promise<HookOutput>>`) — ultrawork/team에서 여러 서브에이전트가 동시에 compact를 트리거할 때 race condition 방지 (issue #453). 500ms rapid-fire debounce 추가.

---

### gstack

**보존 메커니즘: 없음**

gstack은 context preservation 훅을 구현하지 않는다. `/retro` 스킬이 `.context/retros/{date}.json`에 engineering metrics(커밋 수, 테스트 비율, 기여자별 통계)를 저장하지만, 이는 **컨텍스트 복구용이 아닌 분석용**이다.

`/freeze`가 생성하는 `.gstack/freeze-dir.txt`는 편집 범위 제한용이지 상태 보존용이 아니다.

**실제 결과:** compact 발생 시 진행 중이던 스프린트 상태가 소실된다. gstack은 각 스프린트를 stateless하게 설계했으며, 스프린트 간 상태 전달이 아닌 스프린트 내 집중 실행을 철학으로 한다.

---

### GSD

**트리거:** `/gsd:pause-work` 수동 실행 (자동 아님)

**보존 아티팩트 (이중 포맷):**

기계 가독형 (`.planning/HANDOFF.json`):
```json
{
  "phase": 2,
  "plan": 1,
  "task": 3,
  "total_tasks": 7,
  "status": "paused",
  "completed_tasks": [{ "id": 1, "commit": "abc1234" }],
  "remaining_tasks": [...],
  "blockers": [{ "type": "technical|human_action|external" }],
  "human_actions_pending": [{ "blocking": true }],
  "decisions": [...],
  "next_action": "..."
}
```

인간 가독형 (`.planning/phases/XX/.continue-here.md`): YAML frontmatter + 마크다운 섹션

**복구:** `/gsd:resume-work` 실행 -> HANDOFF.json 로드 -> STATE.md 업데이트 -> **HANDOFF.json 삭제** (one-shot, 재개 후 재평가 강제)

---

### Beads

**트리거:** `bd prime` 수동 실행 (또는 `/bd prime` 커맨드)

**보존 방식 (2가지):**

1. **`bd prime`** — 컴팩션 후 bd 워크플로우 규칙 + 명령어 레퍼런스를 에이전트 컨텍스트에 재주입. "마크다운 TODO 대신 bd를 써라"라는 핵심 규칙 복원.

2. **Memory Decay (semantic compaction):**
   - Tier 1: 30일+ closed 이슈 -> 시맨틱 압축 (~70% 크기 감소)
   - Tier 2: 90일+ closed 이슈 -> 초압축 (~95% 크기 감소)
   - `bd admin compact --dry-run` 미리보기, `--all` 전체 적용
   - 5 parallel workers, 10 issues/batch
   - 원본은 Dolt git history에 보존 (`bd restore` 복원 가능)

**접근 방식:** CWF/OMC처럼 세션 상태를 보존하는 게 아니라, 태스크 DB 자체의 크기를 관리해 컨텍스트 소모를 줄이는 방식.

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **자동화** | [++] (SessionStart 훅) | [++] (PreCompact 훅) | [-] 없음 | [-] 수동만 | [-] (수동 prime) |
| **보존 범위** | 세션 상태 + 최근 대화 | 모드 상태 + 프로젝트 메모리 + jobs | 없음 | 실행 상태 (phase/plan/task) | 태스크 그래프 + 규칙 |
| **동시성 안전** | session-worktree map | mutex + debounce | N/A | agent-history 기반 | Dolt cell-level merge |
| **one-shot 여부** | 아니오 (누적) | 아니오 (누적) | N/A | 예 (resume 후 삭제) | 아니오 (누적) |
| **복구 대상** | 워크플로우 위치 + 결정 + 대화 | 실행 모드 + TODO + 배경 jobs | N/A | 태스크 진행률 + 블로커 | 태스크 그래프 워크플로우 규칙 |

**핵심 차이:** CWF/OMC는 compact를 자동 감지해 컨텍스트를 보존. gstack은 stateless 스프린트 설계로 문제 자체를 우회. GSD는 인간이 명시적으로 pause/resume하는 수동 방식. Beads는 DB 크기 관리로 컨텍스트 소모 자체를 줄이는 방식.

---

## 3. Planning Pipeline — 계획 수립 파이프라인

### 문제 정의
구현 전에 요구사항을 어떻게 정제하고 계획을 검증하는가? 인간 게이트는 어디에 있는가?

---

### CWF

**파이프라인 (cwf:plan):**
```
Phase 0: live-state 업데이트
Phase 1: scope 파싱 -> 사용자에게 요약 제시 [게이트 1]
Phase 2: 증거 수집 (병렬 2-lane)
  2.3: gap triage — 각 gap이 codebase-specific vs external 분류
  2.4: Prior Art Researcher + Codebase Analyst 병렬 스폰 (gap 있을 때만)
  2.6: persistence gate — 연구 파일 미완성 시 hard-fail
Phase 3: plan.md 초안 (cross-cutting pattern gate, 사전 리팩토링 체크)
Phase 4: plan.md + lessons.md 저장
Phase 5: cwf:review 제안 [게이트 2, 선택적]
```

**특징:** 증거 없이 진행 불가 (hard-fail). gap이 없으면 병렬 연구 스킵.

---

### OMC

**파이프라인 (ralplan — 3단계 합의):**
```
Stage 1: Planner (Opus) — 초안 + RALPLAN-DR 요약
  - Principles, Decision Drivers, Viable Options, Pros/Cons
  [인터랙티브 모드: 게이트 — 사용자에게 초안 제시]
Stage 2: Architect (Opus) — 아키텍처 검토, steelman antithesis
  (Stage 1 완료 후 순차 실행)
Stage 3: Critic (Opus) — 품질 기준 검증
  (Stage 2 완료 후 순차 실행)

반복 루프 (최대 5회):
  Critic이 ITERATE/REJECT 반환 -> Planner 재수정 -> Architect -> Critic
  APPROVE 받으면 종료

[인터랙티브 모드: 게이트 — 실행 모드 선택 (team/ralph/context clear)]
```

**출력:** `.omc/plans/ralplan-*.md` (ADR 구조: 결정, 드라이버, 대안, 선택 이유, 결과)

---

### gstack

**파이프라인 (역할 분리 3-review):**
```
/office-hours    — CEO처럼 문제 재정의
  6 forcing questions: demand reality, desperate specificity,
  narrowest wedge, status quo bias, observation, future-fit

/plan-ceo-review — 제품 관점 검토
  14 cognitive patterns: Bezos(1-way door), Grove(paranoid scan),
  Munger(inversion), Horowitz(wartime CEO)...
  4 scope modes: Expansion / Selective Expansion / Hold / Reduction

/plan-eng-review — 아키텍처 잠금
  ASCII 다이어그램, 상태 기계, 테스트 매트릭스, 실패 모드
  15 engineering patterns: Larson, McKinley, Brooks, Beck...

/plan-design-review — 0-10 점수 기반 디자인 감사
  12 design patterns: Rams, Norman, Zhuo, Gebbia, Ive...
  [게이트: 각 스킬마다 사용자 승인]
```

**특징:** 역할별 전문 지식 프레임워크 주입. 인간이 각 단계 결과를 승인 후 다음으로.

---

### GSD

**파이프라인 (3 phase 라이프사이클):**
```
discuss-phase:
  1. ROADMAP에서 페이즈 로드
  2. 코드베이스 스카우트 (재사용 가능 에셋 탐색)
  3. 회색 지대(gray areas) 식별
  4. 사용자가 논의할 항목 선택 [게이트 1: multiSelect]
  5. 항목별 Q&A (one-at-a-time or batch 5개)
  6. CONTEXT.md + DISCUSSION-LOG.md 작성 및 커밋

plan-phase:
  1. CONTEXT.md 로드 (없으면 discuss-phase 먼저 실행 요구)
  2. gsd-phase-researcher 스폰
  3. VALIDATION.md 생성 (Nyquist: 코드 작성 전 요구사항-테스트 매핑)
  4. UI-SPEC.md 게이트 (프론트엔드 페이즈인 경우) [게이트 2]
  5. gsd-planner 스폰
  6. gsd-plan-checker (최대 3회 수정) -> requirements coverage gate
  [게이트 3: 선택적 --interactive 모드]

execute-phase:
  Wave 기반 병렬 실행 (후술)
```

**출력:** CONTEXT.md, DISCUSSION-LOG.md, RESEARCH.md, VALIDATION.md, PLAN.md, UI-SPEC.md (선택), SUMMARY.md, VERIFICATION.md

---

### Beads

**계획 수립 파이프라인: 없음**

Beads는 플래너가 아닌 태스크 트래커다. 계획 수립, 검증, 인간 게이트 등의 파이프라인이 없다. 대신 계획 수립이 완료된 후의 태스크 관리를 담당:

```bash
bd create "Implement auth" -p 1 -t feature     # 태스크 생성
bd dep add bd-b1c2 bd-a1b2                      # 의존성 선언
bd ready                                         # 실행 가능 태스크 조회
```

계층적 에픽 구조:
- `bd-a3f8` (Epic)
- `bd-a3f8.1` (Task)
- `bd-a3f8.1.1` (Sub-task)

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **검증 단계 수** | 1 (증거 확인) | 3 (Planner/Architect/Critic) | 3 (CEO/Eng/Design) | 3 (discuss/plan/execute) | N/A |
| **인간 게이트 수** | 1-2 | 0-2 (모드에 따라) | 3 (각 리뷰마다) | 1-3 (설정에 따라) | N/A |
| **재수정 루프** | 없음 | 최대 5회 (Critic 기반) | 없음 (각 리뷰 독립) | 최대 3회 (plan-checker) | N/A |
| **증거 요구** | [++] hard-fail | [+] Architect 검토 | [-] 없음 | [+] Nyquist validation | N/A |
| **디자인 포함** | [-] | [~] (designer 에이전트) | [++] (전용 스킬) | [+] (UI-SPEC 게이트) | N/A |
| **전문가 프레임워크** | 없음 | 없음 | Bezos/Munger 등 14개 | 없음 | N/A |

---

## 4. Parallel Execution — 병렬 실행

### 문제 정의
독립적인 작업들을 어떻게 병렬로 실행하고, 의존성과 실패를 어떻게 처리하는가?

---

### CWF

**병렬화 단위:** 2개 research lane (Prior Art Researcher + Codebase Analyst)

**의존성 분석:**
- Adaptive gap triage: 각 정보 gap이 codebase-specific인지 external best-practice인지 분류
- 두 도메인 모두 gap 있을 때만 병렬 스폰; 한 쪽만이면 단일 스폰

**실패 처리:** hard-fail — 연구 파일 미완성 시 중단. 부분 데이터로 진행하지 않음.

**최대 동시성:** 2 (연구 단계). 단계 간은 순차.

---

### OMC

**병렬화 단위:** 에이전트 태스크 (모델 티어 자동 라우팅)

**3가지 병렬 모드:**

**ultrawork:** 무제한 병렬 (독립 태스크 전부 동시 실행)
- 의존성 분석: 호출자가 수동으로 독립/의존 분류
- 실패 처리: lightweight verify (빌드/테스트 통과) + 반복 에러 3회 시 중단
- 상태: stateless (각 실행 독립)

**ralph + ultrawork:** persistence + 병렬
- ultrawork 감싸기: 상태 영속화 + verify/fix 루프
- 루프 감지: 동일 에러 3회 = 중단 및 보고
- 최대 5 QA 사이클

**team 모드 (권장):** staged pipeline
```
team-plan -> team-prd -> team-exec -> team-verify -> team-fix
```
- 독립 에이전트는 병렬; 의존 에이전트는 순차
- task dependency로 순서 강제

---

### gstack

**병렬화 단위:** 스프린트 (Conductor로 10-15개 병렬)

- 각 스프린트는 독립적인 Claude Code 세션
- 스프린트 내부는 순차 (office-hours -> plan -> build -> review -> qa -> ship)
- Conductor가 외부 오케스트레이터 역할

**특징:** gstack 자체는 병렬화 메커니즘 없음. 병렬성은 외부 Conductor 도구에 위임.

---

### GSD

**병렬화 단위:** Wave (의존성 분석 후 그룹화)

**Wave 기반 실행:**
```
Wave 1: [Plan A] [Plan B] [Plan C]  (병렬, 서로 독립)
    |
    v (Wave 1 전체 완료 대기)
Wave 2: [Plan D] [Plan E]           (Wave 1에 의존)
    |
    v
Wave 3: [Plan F]                    (Wave 2에 의존)
```

**의존성 선언:** plan frontmatter의 `depends_on` 필드로 명시적 선언

**실패 처리:**
- spot-check: SUMMARY.md 존재 + 커밋 확인 + Self-Check: FAILED 없음
- spot-check 실패 시: "나머지 wave 계속?" 사용자 결정
- fallback: 에이전트 완료 신호 없어도 파일시스템으로 성공 판단
- regression gate: 이전 페이즈 테스트 재실행

**체크포인트 타입:**
- `human-verify`: 자동 승인 가능
- `decision`: 사용자 선택 필요
- `human-action`: 인증 등 자동화 불가

---

### Beads

**병렬화 단위:** 태스크 (`bd ready` 결과 기반)

**멀티에이전트 병렬 실행 설계:**

```bash
# 에이전트 A
bd ready --json          # 실행 가능 태스크 목록 조회
bd update bd-a1 --claim  # 원자적 클레임 (동시 접근 방지)
# ... 작업 ...
bd close bd-a1 "Completed"

# 에이전트 B (동시에)
bd ready --json          # 다른 태스크 조회
bd update bd-b2 --claim
```

**의존성 분석:** `depends_on` 관계 그래프에서 자동으로 "블로커 없는 태스크" 산출. 선언적.

**실패 처리:**
- `bd doctor` — 고아 이슈(커밋에 ID 있지만 close 안 됨) 감지
- `bd doctor --fix` — 자동 remediation
- Dolt: cell-level 3-way merge로 충돌 최소화

**특징:** 4개 도구 중 유일하게 **원자적 태스크 클레임**으로 멀티에이전트 race condition을 DB 레벨에서 방지.

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **병렬화 단위** | research lane (2개) | 에이전트 태스크 (무제한) | 스프린트 (외부 Conductor) | Wave 내 Plan (무제한) | 태스크 (`bd ready`) |
| **의존성 분석** | gap 도메인 분류 | 수동 | 외부 도구 | frontmatter depends_on | Dolt 그래프 (자동) |
| **실패 전략** | hard-fail | lightweight verify | N/A | spot-check + 사용자 결정 | bd doctor + Dolt merge |
| **재시도** | 없음 | 3회 루프 감지 후 중단 | N/A | plan-checker 3회 | 없음 |
| **상태 공유** | 없음 | team 모드에서 task 공유 | 없음 | STATE.md + wave 순서 | Dolt DB (모든 에이전트 공유) |

---

## 5. Hook Architecture — 훅 시스템

### 문제 정의
Claude Code의 라이프사이클 이벤트에 어떻게 자동으로 반응하는가?

---

### CWF (8 훅 포인트, Shell 기반)

| 이벤트 | 매처 | 동작 |
|--------|------|------|
| SessionStart | `compact` | `compact-context.sh` — cwf-state.yaml에서 live 섹션 읽어 additionalContext 주입 |
| UserPromptSubmit | 전체 | `workflow-gate.sh` (5s) — cwf:run 시 setup 미완 차단; `track-user-input.sh` |
| Notification | `idle_prompt` | `attention.sh` (async) — Slack 알림 |
| PreToolUse | Bash | `check-deletion-safety.sh` — rm -rf 등 위험 명령 차단 |
| PreToolUse | Read | `read-guard.sh` — 파일 크기 경고(>500줄) / 차단(>2000줄) |
| PreToolUse | WebSearch | `redirect-websearch.sh` — cwf:gather로 리다이렉트 |
| PreToolUse | AskUserQuestion | `start-timer.sh` — 응답 타이머 시작 |
| PostToolUse | Write\|Edit | `check-markdown.sh` + `check-shell.sh` + `check-links-local.sh` |
| PostToolUse | AskUserQuestion | `cancel-timer.sh` |
| Stop | 전체 | `log-turn.sh` (async) — 세션 로그 기록 |
| SessionEnd | 전체 | `log-turn.sh session_end` |

---

### OMC (11 훅 포인트, Node.js 기반, 다중 훅 캐스케이드)

| 이벤트 | 주요 동작 |
|--------|----------|
| UserPromptSubmit | `keyword-detector.mjs` — autopilot/ralph/ulw/ralplan 키워드 감지; `skill-injector.mjs` — 매칭 스킬 컨텍스트 주입 |
| SessionStart | `session-start.mjs` — 세션 상태 초기화; `project-memory-session.mjs` — project memory 로드 |
| PreToolUse | `pre-tool-enforcer.mjs` — 위임 규칙 + 경로 제한 강제 |
| PermissionRequest (Bash) | `permission-handler.mjs` — Bash 실행 허가/거부 |
| PostToolUse | `post-tool-verifier.mjs`; `project-memory-posttool.mjs` |
| PostToolUseFailure | `post-tool-use-failure.mjs` |
| SubagentStart | `subagent-tracker.mjs start` |
| SubagentStop | `subagent-tracker.mjs stop`; `verify-deliverables.mjs` |
| PreCompact | `pre-compact.mjs` (10s); `project-memory-precompact.mjs` (5s) |
| Stop | `context-guard-stop.mjs`; `persistent-mode.cjs`; `code-simplifier.mjs` |
| SessionEnd | `session-end.mjs` (30s) |

---

### gstack (전역 훅 없음, Skill 내장 방식)

전역 `hooks.json` 없음. 훅은 각 SKILL.md의 YAML frontmatter에 인라인 선언:

```yaml
hooks:
  - trigger: PreToolUse
    matchers: [Edit, Write]
    script: check-freeze.sh
```

`/investigate` 스킬만 훅 사용 (디버깅 중 범위 벗어난 편집 차단).

**설계 의도:** 스킬 자급자족. 전역 부작용 없음. 스킬 간 훅 간섭 불가.

---

### GSD (4개 훅, JavaScript, silent fail-safe)

| 훅 | 이벤트 | 동작 |
|----|--------|------|
| `gsd-statusline.js` | statusLine | 모델 + 현재 태스크 + 컨텍스트 사용률 바 표시 |
| `gsd-context-monitor.js` | PostToolUse | 35% WARNING / 25% CRITICAL 임계값 경고 주입 (5회 debounce) |
| `gsd-workflow-guard.js` | PreToolUse | GSD 컨텍스트 밖 Write/Edit 시 advisory 주입 (차단 아님) |
| `gsd-check-update.js` | SessionStart | GSD 버전 업데이트 확인 |

**모든 훅 특징:** 에러 시 silent fail (절대 실행 차단 안 함). 3-10s timeout guard.

---

### Beads

**Git 훅 (2개) + MCP + Claude Plugin:**

**Git 훅 (`bd hooks install`):**
| 훅 | 이벤트 | 동작 |
|----|--------|------|
| pre-commit | git commit 전 | 미커밋 Dolt 변경사항 자동 커밋 |
| post-merge | git merge 후 | 원격 Dolt 변경사항 자동 pull |

**Claude Code 통합 (claude-plugin):**
- 20+ 슬래시 커맨드: `/bd create`, `/bd ready`, `/bd prime`, `/bd compact`, `/bd show`, `/bd update`, `/bd close` 등
- MCP 서버: `beads-mcp` (PyPI) — Claude Code에 bd 도구를 MCP 툴로 직접 노출

**Claude Code lifecycle 훅:** 없음 (SessionStart, PreCompact 등 미구현)

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **훅 수** | 8 포인트 | 11 포인트 | 0 전역 (skill 내장) | 4개 | 2 git hooks |
| **언어** | Shell | Node.js | JavaScript (skill YAML) | JavaScript | Go (CLI) + MCP (Python) |
| **캐스케이드** | 없음 | 포인트당 다중 훅 | 없음 | 없음 | 없음 |
| **실행 차단** | [++] (삭제 가드, read 가드) | [+] (path 제한) | [+] (freeze scope) | [-] (advisory만) | [-] |
| **PreCompact 훅** | [-] (SessionStart 대신) | [++] | [-] | [-] | [-] |
| **서브에이전트 추적** | [-] | [++] (SubagentStart/Stop) | [-] | [-] | [-] |

---

## 6. Quality Gates — 품질 검증 게이트

### 문제 정의
구현된 코드의 품질을 어떻게 보장하는가? 자동화 수준과 재시도 전략은?

---

### CWF

**Review 스킬 — 6-reviewer 병렬 파이프라인:**

```
Slot 1: Security (Claude Task, 내부)
Slot 2: UX/DX (Claude Task, 내부)
Slot 3: Correctness
  Primary: codex exec --sandbox read-only
  Fallback: gemini-cli -> Claude Task
Slot 4: Architecture
  Primary: gemini-cli
  Fallback: codex exec -> Claude Task
Slot 5: Domain Expert 1 (Claude Task + 특정 프레임워크 컨텍스트)
Slot 6: Domain Expert 2 (Claude Task + 대조 프레임워크 컨텍스트)
```

6개 동시 실행 후 합성 -> 서술형 판정 (PASS / FAIL / CONDITIONAL).

CAPACITY 에러 감지 시 즉시 Task fallback (할당량 소진으로 인한 대기 방지).

---

### gstack

**3종류 품질 검증, 각 독립:**

**Review 스킬 (2-pass):**
- Pass 1 CRITICAL: SQL 안전성, race condition, LLM trust boundary, enum 완전성
- Pass 2 INFORMATIONAL: 조건부 부작용, magic number, dead code
- AUTO-FIX vs ASK 분류: mechanical 수정 직접 적용, 판단 필요 항목만 사용자 질문
- Greptile 통합: 기존 리뷰 코멘트와 Claude 결과 교차 검증

**QA 스킬 (fix loop + self-regulation):**
- 실제 Chromium 브라우저로 앱 테스트
- health score 계산 (베이스라인 vs 최종)
- fix loop: 버그 수정 후 regression test 자동 생성
- WTF-likelihood 자기 규제 (5회마다 계산):
  - revert 시 +15%, 3개 파일 초과 수정 시 +5%, 무관련 파일 수정 +20%
  - 20% 초과 시 중단
- hard cap: 최대 50 fix

**Investigate 스킬 (4-phase root cause):**
- Phase 1: 증상 수집 + 최근 변경 확인 + 재현
- Phase 2: 패턴 분석 (race condition, nil propagation, 상태 오염 등)
- Phase 3: 가설 검증 (3-strike rule: 3회 실패 시 에스컬레이션)
- Phase 4: 최소 diff 수정 + regression test
- 디버깅 중 자동 freeze (범위 이탈 방지)

---

### OMC

**Verifier 에이전트 (증거 기반 검증):**

검증 프로세스:
1. DEFINE: 인수 기준 + 테스트 전략 + edge case + regression risk
2. EXECUTE (병렬): 테스트 스위트 + lsp_diagnostics_directory + 빌드
3. GAP ANALYSIS: 각 요구사항별 VERIFIED / PARTIAL / MISSING
4. VERDICT: PASS (모든 기준 검증, 타입 에러 없음) / FAIL

**즉시 거부 조건 (red flags):**
- "should", "probably", "seems to" 등 추측 표현 사용
- 신선한 테스트 결과 없음
- TypeScript 변경 시 타입 체크 미실시
- 빌드 결과 미확인

**UltraQA 스킬:** 최대 5 QA 사이클 자동 반복 (빌드 -> 테스트 -> 수정 -> 반복)

---

### GSD

**별도 품질 게이트 없음** (advisory 수준):
- gsd-plan-checker: 계획 단계에서 8차원 검증 (최대 3회 수정)
- gsd-verifier: 실행 후 페이즈 목표 달성 여부 확인
- gsd-context-monitor: 컨텍스트 경고 (차단 없음)
- 코드 리뷰 전용 스킬 없음

---

### Beads

**워크플로우 무결성 검사 (코드 품질 게이트 아님):**

`bd doctor`:
- 고아 이슈 감지: git 커밋 메시지에 이슈 ID 있지만 close 안 된 경우
- DB 상태 검증
- `bd doctor --fix`: 자동 remediation

**코드 리뷰, 브라우저 테스트, 자동 수정 등의 품질 게이트는 없음.** Beads의 품질 보장 범위는 "태스크 추적 워크플로우의 무결성"이며, 코드 자체의 품질은 다른 도구에 위임.

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **코드 리뷰** | 6-reviewer 병렬 | verifier 에이전트 | 2-pass + Greptile | [-] 없음 | [-] 없음 |
| **자동 수정** | [-] | [-] | [++] AUTO-FIX 분류 | [-] | [-] |
| **브라우저 테스트** | [-] | [~] | [++] 실제 Chromium | [-] | [-] |
| **재시도 전략** | CAPACITY 즉시 fallback | red flag 즉시 거부 | WTF-likelihood + 50 hard cap | plan-checker 3회 | bd doctor --fix |
| **증거 요구** | [+] 서술형 판정 | [++] fresh 결과 필수 | [+] 브라우저 실증 | [~] 파일 존재 확인 | [-] |
| **자기 규제** | [-] | 3회 동일 에러 중단 | WTF-likelihood | [-] | [-] |

---

## 7. Multi-AI Integration — 외부 AI 연동

### 문제 정의
Claude 외의 AI(Codex, Gemini 등)를 어떻게 활용하는가? 연동 방법과 역할은?

---

### CWF

**위치:** review 스킬 내 Slot 3 (Correctness) + Slot 4 (Architecture)

**실행 방식:**
```bash
# Codex (Slot 3 primary)
codex exec --sandbox read-only -c model_reasoning_effort='high' <<< "$prompt"

# Gemini (Slot 4 primary)
npx @google/gemini-cli -o text <<< "$prompt"
```

**에러 분류:**
- CAPACITY: 즉시 Task fallback (할당량 소진 대기 없음)
- AUTH: 사용자에게 로그인 안내
- TIMEOUT: fallback 또는 재시도
- PARSER: best-effort로 결과 처리

**역할:** 독립적 시각 제공. Claude(내부)가 Security/UX/Domain을, Codex(외부)가 Correctness를, Gemini(외부)가 Architecture를 검토 -> 교차 검증.

---

### gstack

**위치:** `/codex` 전용 스킬

**3가지 모드:**

| 모드 | 커맨드 | 특징 |
|------|--------|------|
| Review | `codex review --base <base>` | [P1] 마커 기반 PASS/FAIL 판정 |
| Challenge | `codex exec` + `xhigh` reasoning | 코드를 공격적으로 취약점 찾기 |
| Consult | `codex exec resume <session-id>` | 세션 재개 가능한 대화형 상담 |

**Reasoning trace 파싱:**
```
[codex thinking] ... <- 추론 과정
[codex ran] ...      <- 실행된 명령
```
JSONL 스트리밍으로 실시간 추론 과정 캡처.

**세션 지속성:** `.context/codex-session-id`에 session ID 저장 -> 다음 `/codex consult` 시 재개.

---

### OMC

**다중 패턴:**

```
/team N:codex "task"        # tmux에서 Codex CLI 워커 N개
/team N:gemini "task"       # tmux에서 Gemini CLI 워커 N개
omc ask codex "question"    # 단발 질문
omc ask gemini "question"   # 단발 질문
/ccg                        # Claude + Codex + Gemini 3자 합성
```

**team bridge:** MCP 기반 상태 공유 + task 라우팅. 각 외부 AI 워커가 완료한 결과를 중앙 task queue에 반환.

**fallback:** 외부 CLI 인증 실패 시 Claude로 자동 대체 (silent).

---

### GSD

**외부 AI 연동 없음.** Claude 전용.

`GEMINI_API_KEY` 환경변수 감지 시 일부 기능 활성화 가능하나 핵심 기능은 아님. 6개 런타임(Claude Code, OpenCode, Gemini CLI 등) 지원은 "Claude 대신 다른 AI로 GSD를 실행"하는 것이지, 다른 AI를 보조 도구로 쓰는 것이 아님.

---

### Beads

**외부 AI 연동 없음.** 태스크 트래킹 인프라이므로 AI 연동 기능 미포함. MCP 서버(`beads-mcp`)를 통해 Claude Code에 bd 도구를 노출하지만, 이는 Beads가 Claude를 보조 도구로 쓰는 것이 아니라 Claude가 Beads를 도구로 쓰는 방향이다.

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **지원 외부 AI** | Codex + Gemini | Codex + Gemini | Codex | 없음 | 없음 |
| **연동 방식** | Bash exec (stdin/stdout) | tmux 워커 + MCP bridge | Bash exec + JSONL 스트리밍 | N/A | N/A |
| **역할** | 독립 review slot | 병렬 작업 위임 | 독립 검토 + 추론 추적 | N/A | N/A |
| **세션 재개** | [-] | [-] | [++] (session ID 저장) | N/A | N/A |
| **fallback** | [++] (CAPACITY 즉시 전환) | [+] (silent fallback) | [~] (명시적 모드 선택) | N/A | N/A |
| **교차 검증** | [++] (6 reviewer 종합) | [+] (/ccg) | [+] (/codex challenge) | [-] | [-] |

---

## 8. State Persistence — 상태 영속화

### 문제 정의
실행 상태를 어디에, 어떤 포맷으로, 어떻게 저장하는가? 팀 공유 가능한가?

---

### CWF

**위치:** `.cwf/sessions/{sessionId}/`

```
cwf-state.yaml          # 워크플로우 상태 (YAML)
cwf-live-state.sh       # 상태 해석 shell script
phase-handoff.md        # context 복구용 마크다운
```

**cwf-state.yaml 구조:**
```yaml
workflow:
  current_stage: clarify | plan | impl | retro | handoff
tools:
  codex: unknown | available | unavailable
  gemini: unknown | available | unavailable
hooks:
  attention: true
  compact_recovery: true
  # ... 9개 훅 토글
live: {}    # 단계별 live 상태 (각 스킬이 채움)
```

**Git 추적:** gitignored. 팀 공유 없음 (세션별 독립).

---

### OMC

**위치:** `.omc/` (전체 gitignored)

```
.omc/
├── state/
│   ├── jobs.db              # SQLite (WAL 모드, concurrent access)
│   ├── autopilot-state.json
│   ├── ralph-state.json
│   ├── ultrawork-state.json
│   ├── ultraqa-state.json
│   ├── session/{id}/        # 세션 격리 상태
│   └── team/{name}/
│       ├── config.json
│       ├── tasks/task-{id}.json
│       ├── workers/{name}/  # heartbeat, inbox, outbox, status
│       ├── mailbox/{name}.json
│       └── events.jsonl     # append-only 이벤트 로그
├── notepad.md
├── plans/
└── project-memory.json
```

**동시성:** SQLite WAL 모드 (multiple readers), atomic write via tmp+rename (mode 0o600).

**세션 격리:** `sessionId` 파라미터로 세션별 상태 분리 (cross-session 누수 방지).

---

### gstack

**위치:** `.gstack/` (gitignored)

```
.gstack/
├── browse.json       # 데몬 상태 (pid, port, token, version)
├── browse.log        # ring buffer (50,000 entries)
├── console.log       # 브라우저 콘솔 ring buffer
├── network.log       # 네트워크 로그 ring buffer
└── sessions/         # 세션 마커 (mtime 기반, 120분 후 자동 삭제)
```

**특징:** 런타임 상태만 저장. 브라우저 데몬이 살아있는 동안만 유효. 세션 종료 후 의미 없음.

Ring buffer: async 1초 flush, 크래시 시 최대 1초 데이터 손실 허용.

---

### GSD

**위치:** `.planning/` (**git committed**)

```
.planning/
├── PROJECT.md        # 프로젝트 정의
├── REQUIREMENTS.md   # 요구사항 명세
├── ROADMAP.md        # 페이즈 구조
├── STATE.md          # 진행 상태 테이블
├── config.json       # 기능 플래그
├── phases/
│   └── {N}-{name}/
│       ├── CONTEXT.md       # 사용자 결정 + 레퍼런스
│       ├── DISCUSSION-LOG.md # Q&A 감사 로그
│       ├── RESEARCH.md
│       ├── VALIDATION.md    # Nyquist 테스트 매핑
│       ├── PLAN.md          # Wave frontmatter 포함
│       ├── SUMMARY.md       # 실행 결과
│       ├── VERIFICATION.md
│       └── HUMAN-UAT.md     # 수동 테스트 항목
└── sessions.jsonl    # 세션 감사 로그
```

**특징:** 비기술 이해관계자도 읽을 수 있는 완전한 마크다운 DB. 팀 전체가 git으로 공유.

---

### Beads

**위치:** `.beads/` (Dolt DB)

**Dolt 구조:**
```
.beads/
└── beads.db          # Dolt SQL 데이터베이스
                      # (git refs/dolt/data에 버전 관리)
```

**Dolt 특성:**
- SQL 스키마: issues, dependencies, messages, labels 테이블
- Cell-level 3-way merge — 필드 단위 충돌 해결
- 네이티브 브랜칭: `bd dolt branch feature-x`
- 원격 동기화: `bd dolt push/pull` (Dolt Hub 또는 self-hosted)
- 모든 write 연산이 자동으로 Dolt 커밋 생성 (audit trail)

**Git 추적:** `refs/dolt/data` — 일반 git refs와 분리된 공간에 자동 저장. git push/pull 시 함께 전송.

**Stealth 모드:** `BEADS_DIR=/path/to/.beads bd init --stealth` — git 없이 독립 운영 가능

**Compaction:**
- Tier 1 (30d+): 시맨틱 압축 ~70%
- Tier 2 (90d+): 초압축 ~95%
- 원본은 Dolt history에 보존 (`bd restore` 복원)

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **저장 위치** | `.cwf/` | `.omc/` | `.gstack/` | `.planning/` | `.beads/` |
| **주 포맷** | YAML | JSON + SQLite | JSON | Markdown | SQL (Dolt) |
| **Git 추적** | [-] gitignored | [-] gitignored | [-] gitignored | [++] committed | [++] refs/dolt/data 자동 |
| **팀 공유** | [-] 없음 | [+] team 모드 내 | [-] 없음 | [++] 완전 공유 | [++] Dolt remote sync |
| **동시성** | [-] 단일 세션 | [++] SQLite WAL | [+] atomic write | [-] 없음 | [++] cell-level 3-way merge |
| **내구성** | 세션별 | 지속적 | 데몬 생존 동안 | 영구 (git) | 영구 (Dolt history) |
| **사람 가독성** | [+] YAML | [-] JSON | [-] JSON | [++] Markdown | [-] SQL |

---

## 9. Skill Extensibility — 스킬 확장성

### 문제 정의
사용자가 새 스킬/커맨드를 어떻게 추가하는가? 자동 감지와 품질 보장은?

---

### CWF

**구조:**
```
plugins/cwf/skills/{name}/
├── SKILL.md           # 강제된 skeleton 순서
├── references/*.md    # 스킬별 레퍼런스
└── scripts/*.sh       # deterministic 게이트
```

**CORCA 게이트 (자동 검증):**
- `CORCA003`: skeleton 순서 강제
- `CORCA005`: frontmatter 스키마 검증
- `skill-skeleton-language-contract.cjs`: 언어 계약 준수

**Enforcement Map:**
| 항목 | Deterministic | Semantic |
|------|:---:|:---:|
| skeleton/순서 | 스크립트 | - |
| frontmatter | 스크립트 | - |
| context-deficit 복원력 | - | review-criteria.md |
| 의존성 누락 처리 | - | review-criteria.md |

**스코프:** global (`~/.claude/cwf/skills/`) + project-local

---

### OMC

**구조:**
```
skills/{name}/
├── SKILL.md    # frontmatter + 본문
└── AGENTS.md   # 에이전트 오버레이 (선택)
```

**frontmatter 스키마:**
```yaml
---
name: skillname
description: "one-liner. Triggers: keyword1, keyword2"
level: 1-4
model: haiku | sonnet | opus
agent: agent-name
aliases: [alias1]
---
```

**자동 감지:** `src/features/builtin-skills/skills.ts`가 `skills/*/SKILL.md` 파일 스캔. frontmatter 파싱으로 이름/별칭/모델 추출. 네이티브 Claude Code 커맨드(plan, review, help)와 충돌 시 `omc-` 접두사 자동 추가.

**스코프:** global (`~/.claude/skills/omc/`) + project-local (프로젝트 우선)

**Learner 스킬:** 현재 세션에서 패턴 추출 -> SKILL.md 자동 생성

---

### gstack

**구조:**
```
{name}/
├── SKILL.md.tmpl    # 편집 대상 (템플릿)
└── SKILL.md         # 빌드 시 자동 생성 (편집 금지)
```

**빌드 프로세스:**
```bash
bun run gen:skill-docs
# commands.ts의 {{COMMAND_REFERENCE}} 플레이스홀더를
# 실제 소스 코드 메타데이터로 채움
```

**검증 티어:**
| 티어 | 방법 | 비용 |
|------|------|------|
| 1 (Static) | 스키마 검증 | 무료 |
| 2 (E2E) | `claude -p` 세션 | ~$3.85/실행 |
| 3 (LLM-judge) | Sonnet 명확성 점수 | ~$0.15/실행 |

**특징:** 소스 코드가 문서의 단일 출처. 문서와 코드가 절대 drift하지 않음.

---

### GSD

**구조:**
```
commands/gsd/{name}.md           # 커맨드 진입점
get-shit-done/workflows/{name}.md # 오케스트레이션 로직
agents/{name}.md                  # 에이전트 정의 (선택)
```

**frontmatter:**
```yaml
---
name: command-name
description: "brief description"
allowed-tools: [Read, Bash, Edit]
---
```

**자동 감지:** 없음. 명시적 `/gsd:name` 호출.

**6 런타임 적응:** 설치 시 커맨드 파일이 각 런타임 포맷으로 변환.

**품질 보장:** 없음 (스키마 검증만).

---

### Beads

**Claude Code 통합 구조:**
```
claude-plugin/
├── commands/    # 20+ 슬래시 커맨드 (.md 파일)
├── skills/      # 스킬 디렉토리
└── agents/      # 에이전트 정의
```

**MCP 서버:** `pip install beads-mcp` -> Claude Code에 bd 도구를 네이티브 MCP 툴로 노출. 커맨드 없이 직접 함수 호출 방식.

**자동 감지:** Claude Code 플러그인 마켓플레이스 등록. `bd prime` 커맨드로 세션 시작 시 수동 주입.

**품질 검증:** 없음. 커맨드 파일은 순수 마크다운.

**스킬 확장 메커니즘:** 없음 (태스크 트래커이므로 스킬 생성/관리 기능 미포함).

---

### 비교 요약

| 차원 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| **추가 방법** | skeleton + CORCA 게이트 통과 | SKILL.md 작성 | .tmpl 작성 + 빌드 | 커맨드 + 워크플로우 파일 | 커맨드 .md 작성 |
| **자동 감지** | 훅 기반 키워드 | [++] 파일시스템 스캔 | 명시적 호출 | 명시적 호출 | 플러그인/MCP |
| **품질 검증** | [++] deterministic 게이트 | [+] 스키마 검증 | [++] LLM-judge E2E | [-] 없음 | [-] |
| **문서 drift** | 수동 관리 | 수동 관리 | [++] 소스코드 자동 생성 | 수동 관리 | 수동 |
| **자동 학습** | [-] | [++] /learner 스킬 | [-] | [-] | [-] |
| **런타임 다양성** | [-] Claude Code 전용 | [-] Claude Code 전용 | [+] Claude/Codex/Cursor 등 | [++] 6개 런타임 | MCP 지원 모든 클라이언트 |

---

## 10. 종합: 패턴과 철학

### 10.1 각 도구가 가장 잘 하는 것

**CWF:**
- 세션 경계를 넘는 자동 컨텍스트 복구 (SessionStart 훅)
- 6-reviewer 병렬 코드 리뷰 (내/외부 AI 혼합)
- 증거 없이 진행 불가 (hard-fail)

**OMC:**
- PreCompact 훅 + mutex (race condition 방지)
- 3단계 합의 계획 (Planner/Architect/Critic, 최대 5 revision)
- 서브에이전트 생명주기 추적 (SubagentStart/Stop 훅)

**gstack:**
- 실제 Chromium 브라우저 테스트 (~100ms, ARIA ref)
- WTF-likelihood 자기 규제 (블라스트 반경 통제)
- Codex reasoning trace 캡처 (JSONL 스트리밍)

**GSD:**
- Wave 기반 의존성 분석 병렬 실행 (frontmatter depends_on)
- .planning/ 전체 git committed (비기술 이해관계자 공유)
- 6 런타임 지원 (플랫폼 독립)

**Beads:**
- 유일한 원자적 태스크 클레임 (`bd --claim`) — DB 레벨 race condition 방지
- Dolt: SQL + git semantics = cell-level merge, 브랜칭, 원격 동기화
- 2-tier 시맨틱 memory decay — 태스크 DB 크기 자동 관리

---

### 10.2 공통적으로 해결하는 문제 (수렴 영역)

CWF/OMC/gstack/GSD 4개 도구가 공통적으로 다루는 문제들:

```
1. 계획 수립 품질       — 모두 검증 단계 포함 (1-3 단계)
2. 외부 AI 활용         — CWF/OMC/gstack 3개가 Codex 연동
3. 상태 영속화          — 모두 .{tool}/ 디렉토리에 JSON/YAML/MD 저장
4. 스킬 확장성          — 모두 SKILL.md 컨벤션 사용
5. 배포/PR 자동화       — 모두 ship/release 스킬 보유
```

특히 **SKILL.md 컨벤션**은 모든 도구가 독립적으로 수렴한 공통 패턴이다. Claude Code 생태계의 사실상 표준(de facto standard)이 되어가고 있다.

**Beads는 이 공통점에 해당하지 않는다.** 계획 수립 파이프라인도, 외부 AI 연동도, SKILL.md 컨벤션도 없다. 다른 카테고리의 도구다.

---

### 10.3 접근법의 근본적 차이

| 문제 | CWF | OMC | gstack | GSD | Beads |
|------|-----|-----|--------|-----|-------|
| Context 손실 | 자동 복구 (훅) | 자동 보존 (훅) | 우회 (stateless) | 수동 핸드오프 | DB 크기 관리 (memory decay) |
| AI 품질 불일치 | 거버넌스 프레임 | 자동 라우팅 | 역할 분리 | 신선 컨텍스트 | N/A (범위 외) |
| 팀 가시성 | 없음 | team 모드 | 없음 | git committed | Dolt remote sync |
| 반복 오류 | hard-fail | 루프 감지 중단 | WTF-likelihood | plan-checker 3회 | bd doctor --fix |
| 멀티에이전트 충돌 | 없음 | mutex + debounce | 없음 | 없음 | 원자적 --claim (DB 레벨) |

---

### 10.4 CWF + OMC 동시 사용 시 호환성

두 도구를 함께 설치하면 훅이 중복 실행된다. 실제로 문제가 되는지 분석했다.

**훅 중복 실행 지점:**

| 이벤트 | CWF | OMC | 충돌 수준 |
|--------|-----|-----|----------|
| SessionStart(compact) | cwf-state.yaml live 섹션 주입 | project-memory.json 주입 | 중간 (이중 주입) |
| UserPromptSubmit | workflow-gate.sh (차단 가능) | keyword-detector.mjs (자동 실행) | 높음 (철학 충돌) |
| PreToolUse Bash | check-deletion-safety.sh | pre-tool-enforcer.mjs | 높음 (이중 permissionDecision) |
| PostToolUse Write/Edit | markdown lint + shellcheck | post-tool-verifier + memory 업데이트 | 낮음 (오버헤드만) |
| PreCompact | 없음 | pre-compact.mjs (체크포인트) | 없음 |

**주입 내용 자체의 중복 여부:**

실제 소스 코드(`compact-context.sh`, `formatter.ts`)를 분석하면 두 시스템이 주입하는 내용은 거의 겹치지 않는다.

| 정보 | CWF | OMC |
|------|-----|-----|
| 현재 phase/task/branch | O | X |
| 수정 금지 파일, 결정 사항 | O | X |
| 최근 대화 3턴, plan.md | O | X |
| 빌드/테스트 커맨드 | X | O |
| tech stack, user directives | X | O |
| 자주 접근한 파일 | key_files (수동 기록) | hot paths (접근 횟수 자동 추적) |

유일한 부분 중복은 마지막 항목뿐이며, 출처가 달라 의미도 다르다.

**실제 문제는 내용 중복이 아니라 신뢰 충돌이다.** Claude 입장에서 CWF는 "지금 impl 3단계, 이 파일 건드리지 마세요"를 말하고, OMC는 "TypeScript 프로젝트, any 타입 금지"를 말한다. 내용이 겹치지는 않지만 두 개의 독립적인 "현재 상태" 기술이 공존하므로, 어느 쪽이 더 권위 있는지 모호해질 수 있다. 특히 CWF의 `dont_touch`와 OMC의 `userDirectives`가 서로 다른 제약을 걸면 충돌이 발생한다.

**결론:** 큰 문제는 아니다. 내용 자체는 상호 보완적이며, 토큰 오버헤드와 UserPromptSubmit/PreToolUse의 철학적 충돌이 주의할 지점이다.

---

### 10.5 선택 기준

- **자동으로 컨텍스트를 보존해야 한다** -> CWF 또는 OMC
- **계획에 3자 합의가 필요하다** -> OMC (ralplan)
- **UI 품질이 핵심이다** -> gstack (브라우저 QA + 디자인 리뷰)
- **팀 전체가 진행상황을 봐야 한다** -> GSD (.planning/ git committed)
- **벤더 중립이 필요하다** -> GSD (6 런타임)
- **실행 중 외부 AI 교차 검증이 필요하다** -> CWF (6-reviewer) 또는 gstack (/codex)
- **멀티에이전트가 태스크를 병렬 실행해야 한다** -> Beads (`bd --claim`)
- **태스크 이력을 SQL로 쿼리해야 한다** -> Beads (Dolt)
- **장기 프로젝트에서 태스크 DB가 비대해진다** -> Beads (memory decay)

### 10.6 Beads의 위치

다른 4개 도구는 "워크플로우 프레임워크"지만 Beads는 "태스크 메모리 인프라"다. 4개 도구 중 어느 것과도 병행 사용 가능하며, 특히 GSD의 `.planning/` 마크다운 방식을 SQL 그래프로 대체하는 용도로 적합하다. 멀티에이전트 환경에서 태스크 클레임 충돌이 문제라면 Beads가 유일한 해법이다.

### 10.7 CWF + OMC 스택에 Beads를 추가할 필요가 있는가

**결론: 대부분의 경우 불필요하다.**

CWF+OMC 스택이 이미 커버하는 영역과 Beads의 겹침이 크다:

| 필요 | CWF+OMC 현재 해법 | Beads가 추가하는 것 |
|------|------------------|-------------------|
| 태스크 추적 | OMC TodoWrite/TodoRead | Dolt SQL 그래프 |
| 컨텍스트 복구 | CWF SessionStart + OMC PreCompact (자동) | `bd prime` (수동) |
| 진행 상태 영속화 | OMC notepad + CWF cwf-state.yaml | 태스크 그래프 |
| 멀티에이전트 조율 | OMC team 모드 (파일 기반 mailbox) | `bd --claim` (DB 레벨 원자성) |

**Beads가 진짜 유의미한 경우는 하나다:** OMC `ultrawork`/`team` 모드로 **5개 이상 에이전트를 동시에 동일 태스크 풀에서 작업**할 때. OMC의 파일 기반 task queue는 동시 클레임 충돌 가능성이 있으나, `bd --claim`은 Dolt DB 레벨에서 원자성을 보장한다.

그 외 시나리오:
- **단독 개발자 순차 세션**: OMC notepad priority 섹션으로 `bd prime`을 대체 가능. 오버헤드 대비 이득 없음.
- **Memory decay**: 단기/중기 프로젝트라면 불필요. 수개월 이상 장기 프로젝트에서 태스크 수백 개가 쌓일 때 유효.
- **Dolt sync**: 혼자 쓰거나 OMC team 모드로 충분한 경우 불필요.

**추가 비용:** Go 바이너리 + Dolt 의존성 + `bd` 커맨드 체계 학습 + 컴팩션마다 `bd prime` 수동 실행 + OMC Todo와 Beads 태스크 중 어느 것을 정답으로 쓸지 결정 필요 (두 개 혼용 시 혼란).

**권고:** 대규모 병렬 에이전트 실행이 메인 워크플로우라면 도입 검토. 그렇지 않으면 CWF+OMC만으로 충분하다.

---

*분석 기준일: 2026-03-20 | 서브레포: claude-plugins/, oh-my-claudecode/, gstack/, get-shit-done/, beads/*
*소스: 실제 구현 파일 (hooks/, src/, skills/, SKILL.md, ARCHITECTURE.md 등) 직접 분석*
