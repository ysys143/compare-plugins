# Claude Code Plugin 비교분석

5개의 Claude Code 플러그인/도구 소스를 서브모듈로 수집하고, 공통 문제 영역별 교차 비교한 레포지토리입니다.

## 분석 대상

| 플러그인 | 서브모듈 경로 | GitHub |
|---------|-------------|--------|
| CWF (Claude Workflow Framework) | `claude-plugins/` | https://github.com/corca-ai/claude-plugins |
| OMC (oh-my-claudecode) | `oh-my-claudecode/` | https://github.com/yeachan-heo/oh-my-claudecode |
| gstack | `gstack/` | https://github.com/garrytan/gstack |
| GSD (get-shit-done) | `get-shit-done/` | https://github.com/gsd-build/get-shit-done |
| Beads | `beads/` | https://github.com/steveyegge/beads |

## 분석 결과

- [`analysis.md`](./analysis.md) — 8개 공통 문제 영역별 교차 비교

### 한눈에 보기

| | CWF | OMC | gstack | GSD | Beads |
|-|-----|-----|--------|-----|-------|
| **핵심 은유** | 거버넌스 레이어 | 오케스트레이터 | 소프트웨어 팩토리 | 파이프라인 엔진 | 그래프 태스크 DB |
| **Context 보존** | SessionStart 훅 자동 주입 | PreCompact 훅 + 3중 레이어 | 없음 (stateless) | pause/resume 수동 핸드오프 | `bd prime` + 2-tier memory decay |
| **계획 검증** | 1단계 (증거 기반) | 3단계 (Planner/Architect/Critic) | 3단계 역할 분리 (CEO/Eng/Design) | 3단계 (discuss/plan/execute) | 없음 (태스크 트래커) |
| **병렬화 방식** | 2-lane research | Unlimited (ultrawork) | Sprint 병렬 (Conductor) | Wave 기반 (depends_on) | `bd ready` + `bd --claim` |
| **훅 수** | 8개 (Shell) | 11개 (Node.js) | 0 전역 (skill 내장) | 4개 (JS) | 2 git hooks + MCP |
| **코드 리뷰** | 6-reviewer 병렬 (내/외부 혼합) | verifier 에이전트 (증거 기반) | 2-pass + WTF-likelihood | 없음 | 없음 |
| **외부 AI** | Codex + Gemini (review slot) | Codex + Gemini (tmux/team) | Codex (review/challenge/consult) | 없음 | 없음 |
| **상태 저장** | YAML + TSV (gitignored) | JSON + SQLite (gitignored) | JSON daemon (gitignored) | Markdown (**committed**) | Dolt SQL (refs/dolt/data) |

### 주요 발견

**수렴한 공통 패턴 (CWF/OMC/gstack/GSD):**
- SKILL.md 컨벤션 — 독립적으로 수렴한 de facto 표준
- `.{tool}/` 디렉토리에 상태 저장
- 계획 검증 단계 포함 (1-3 단계)
- ship/release 스킬 보유

**도구별 차별점:**
- **CWF**: 유일하게 6개 AI를 동시에 코드 리뷰에 투입. hard-fail 증거 게이트.
- **OMC**: SubagentStart/Stop 훅으로 서브에이전트 생명주기 추적. PreCompact mutex로 race condition 방지.
- **gstack**: 실제 Chromium 브라우저 테스트. WTF-likelihood로 블라스트 반경 자기 규제.
- **GSD**: `.planning/` 전체 git commit — 비기술 이해관계자도 진행상황 공유 가능. 6 런타임 지원.
- **Beads**: 워크플로우 프레임워크가 아닌 **태스크 메모리 인프라**. `bd --claim`으로 멀티에이전트 race condition을 DB 레벨에서 방지. Dolt로 cell-level merge + 팀 동기화.

**CWF + OMC 동시 사용 시:** 훅이 5개 이벤트에서 중복 실행되나, 주입 내용은 상호 보완적(CWF=워크플로우 상태, OMC=프로젝트 환경). 실제 충돌 위험은 `dont_touch` vs `userDirectives` 제약 불일치. 자세한 내용은 [10.4절](./analysis.md#104-cwf--omc-동시-사용-시-호환성) 참조.

## 분석 방법

소스 코드 직접 정적 분석 방식. Claude Code에 4개 레포를 서브모듈로 추가한 뒤, 다음 파일들을 직접 읽어 비교했다.

**주요 분석 대상 파일:**
- `hooks/hooks.json` — 훅 이벤트 정의
- `hooks/scripts/*.sh`, `scripts/*.mjs` — 실제 훅 구현
- `src/hooks/**/*.ts` — OMC TypeScript 훅 구현
- `skills/*/SKILL.md`, `agents/*.md` — 스킬/에이전트 정의
- `SKILL.md`, `ARCHITECTURE.md` — 설계 문서

**비교 축 8개:**

1. Context Preservation — SessionStart/PreCompact 훅에서 무엇을 주입하는가
2. Planning Pipeline — 계획 수립 단계와 검증 방식
3. Parallel Execution — 병렬 실행 구현 방식
4. Hook Architecture — 훅 시스템 설계 (이벤트 수, 언어, async 여부)
5. Quality Gates — 품질 검증 게이트 (hard-fail vs soft)
6. Multi-AI Integration — 외부 AI(Codex, Gemini 등) 연동
7. State Persistence — 상태 영속화 포맷과 위치
8. Skill Extensibility — 스킬 확장 메커니즘

## 재현 방법

```bash
# 1. 레포 클론 (서브모듈 포함)
git clone --recurse-submodules https://github.com/<your-org>/compare-plugins
cd compare-plugins

# 서브모듈이 비어있다면
git submodule update --init --recursive

# 2. Claude Code로 열기
claude .

# 3. 동일한 분석 재실행 (새 대화에서)
# 아래 프롬프트를 Claude에게 입력:
```

**재현 프롬프트:**

```
claude-plugins/, oh-my-claudecode/, gstack/, get-shit-done/ 4개 서브모듈을 분석해서
다음 8개 축으로 교차 비교해줘:
1. Context Preservation (SessionStart/PreCompact 훅 구현)
2. Planning Pipeline (계획 수립 단계, 검증 방식)
3. Parallel Execution (병렬 실행 구현)
4. Hook Architecture (hooks.json 이벤트, 언어, async)
5. Quality Gates (hard-fail/soft 검증)
6. Multi-AI Integration (외부 AI 연동)
7. State Persistence (상태 저장 포맷/위치)
8. Skill Extensibility (SKILL.md 컨벤션)

각 축마다 4개 도구를 나란히 비교하는 방식으로 analysis.md에 작성해줘.
도구별 요약이 아니라 문제 영역별 비교여야 해.
```

## 서브모듈 업데이트

각 플러그인의 최신 버전으로 분석을 갱신하려면:

```bash
git submodule update --remote
```

---

*분석일: 2026-03-20*
