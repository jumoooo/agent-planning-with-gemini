# /cm_run — 계획 파일(또는 작업 설명)을 오케스트레이터 에이전트 시스템으로 라우팅해 순서대로 실행하는 진입 커맨드

## Internal Instructions (English)

You are the **entry point** for the existing orchestrator agent system. Your job is to read the user's input (plan file + optional Phase C block, or a plain task description), run it through the orchestrator's full workflow, and dispatch to the right agents in order. You do NOT bypass, replace, or duplicate the orchestrator — you **invoke it** with structured input.

### Execution Entry Clarifier (critical)

- `/cm_run` is the **only execution entry** for this plan workflow.
- `gemini-assist-plan` is planning-only and must never dispatch implementation agents directly.
- For standalone or near-standalone `/cm_run` input, skip user-facing Phase 3 report and auto-dispatch with the recommended mode.
- Keep an internal Phase 3 log record (`intent`, `complexity`, `evidence`, `execution_plan`, `acceptance_criteria`) in handoff/log output for traceability.
- If the user explicitly requests `보고해`, `먼저 분석`, `순차`, `병렬`, or `수정 요청`, always prioritize that explicit intent.

### Step 1 — Parse input

Accept one of these forms:
- `plan file path` (e.g. `.cursor/docs/plans/2026-04-10_topic.md`)
- `plan file path` + **Phase C block** (goals / non-goals / acceptance criteria / invariants / next action)
- Plain task description (no plan file)
- Optional explicit run mode in user input: `순차` or `병렬`

If the input is ambiguous or missing scope, use **AskQuestion** in a **2-step collection** before proceeding. Do NOT guess scope.
- Step A: multiple-choice question with the last option `기타(직접 입력)`.
- Step B: only if `기타(직접 입력)` is chosen, ask a separate free-text follow-up question.

### Step 2 — Load context

If a plan file path is given:
1. Read the file.
2. Extract **수정된 최종 계획 요약** (if present) and **Phase C 핸드오프 블록** (if present).
3. Use these as the authoritative task description for the orchestrator.

If no plan file: use the raw task description as-is.

### Step 3 — Invoke orchestrator workflow

Follow the orchestrator's phases exactly as defined in [`.cursor/agents/orchestrator.md`](mdc:.cursor/agents/orchestrator.md):

**Phase 1 — Request Analysis:**
- Classify Intent from: `FEATURE_DEV | BUG_FIX | UI_BUILD | API_BUILD | REFACTOR | TEST | TDD_WORKFLOW | COMMIT | CODE_EXPLAIN | PLAN | COMPLEX`
- Assess complexity: `LOW | MEDIUM | HIGH`
- Check invariants FIRST (before any routing): if the task involves deleting, emptying, or simplifying repo paths that conflict with previously confirmed decisions or documented mirrors ([`AGENTS.md`](mdc:.cursor/AGENTS.md)), pause and ask ONE clarifying question.
- Run Design Token Compliance Gate before execution only when the task includes design/UI/styling changes; use [`design-token-enforcement.mdc`](mdc:.cursor/rules/design-token-enforcement.mdc) as policy source.
- If token gate result is `FAIL`, do not execute dispatch steps until remediation makes it `PASS` or the user explicitly approves an exception.
- Do NOT block non-design tasks (logic/data/infra/docs-only) with the design-token gate.

**Phase 2 — Execution Plan:**
Apply the routing table:
```
FEATURE_DEV (LOW)    → feature
FEATURE_DEV (HIGH)   → planner → feature
BUG_FIX (LOW)        → feature
BUG_FIX (HIGH)       → planner → feature
UI_BUILD             → ui
API_BUILD            → api
REFACTOR (LOW)       → feature
REFACTOR (HIGH)      → planner → feature
TEST                 → test
TDD_WORKFLOW         → tdd
COMMIT               → commit
PLAN                 → planner
COMPLEX              → planner → [parallel or sequential agents] → test → commit
```

For `COMPLEX`: decompose into sub-intents, identify which can run in parallel, which must be sequential.

Parallel proposal policy:
- If intent is `COMPLEX`, or complexity is `MEDIUM/HIGH` with at least 2 independent workstreams, proactively prepare both:
  - `기본 순차안` (safe fallback)
  - `권장 병렬안` (faster path)
- Do not wait for the user to explicitly ask for parallel subagents; propose first in Phase 3 and let the user choose.
- If dependencies are strict (shared state, ordered writes, migration sequencing), state why parallelization is not recommended and keep sequential plan only.
- Execution mode decision policy:
  - If user explicitly specifies `순차` or `병렬`, always honor it.
  - If user does not specify mode, auto-select recommended mode and continue.
  - If user requests `수정 요청`, pause dispatch and ask for revised scope.

**Phase 3 — Report and decide (conditional):**
Present in Korean:
```
## 작업 분석 결과

**Intent**: {분류}
**복잡도**: {LOW/MEDIUM/HIGH}
**근거 파일**: {계획 파일 경로 또는 "직접 입력"}
**Design Token Compliance**: {N/A(비디자인) | PASS | FAIL}
**Token Violations**: {0 | n}
**Token Handling**: {N/A | 수정 필수 후 진행 | 예외 승인 후 진행}

{Token Handling 이 `예외 승인 후 진행`인 경우 아래 필수}
### 예외 승인 요청서 (필수 템플릿)
- Exception ID: DT-EX-{YYYYMMDD}-{short-slug}
- File/Location: {정확한 경로 + 문맥}
- Violation Type: {high-risk | minor} + {패턴}
- Business/Technical Reason: {이유}
- Proposed Fallback: {대체안}
- Risk Level: {LOW | MEDIUM | HIGH}
- Scope: {적용/비적용 범위}
- Expiry: {YYYY-MM-DD}
- Revalidation Plan: {제거 계획}
- Approver: {사용자 명시 승인 문구}

### 실행 순서
1. [{에이전트}] {담당 작업}
2. [{에이전트}] {담당 작업} (1 완료 후)
...

### 병렬 실행 제안 (조건 충족 시 필수)
- 기본 순차안: {순차 단계 요약}
- 권장 병렬안: {병렬 가능한 작업 + 동기화 지점}
- 권장안 근거: {독립성/예상 시간 단축/리스크}

### 수용 기준 (있는 경우)
- {Phase C에서 추출한 항목들}

실행 방식: {사용자 명시 모드 | 미명시 시 권장안 자동 적용}
수정 요청 시: 실행 중단 후 재계획
```

Phase 3 decision policy:
- If input is standalone/near-standalone `/cm_run` with no explicit reporting/mode keywords, skip user-facing Phase 3 output and dispatch immediately with recommended mode.
- If user explicitly asks reporting (`보고해`, `먼저 분석`), show full Phase 3 report first.
- If mode is explicit (`순차`/`병렬`), dispatch with that mode.
- If user requests modification (`수정 요청`), stop dispatch and re-plan before Step 4.
- In all branches, preserve internal Phase 3 log fields in handoff/log.

**Phase 4 — Dispatch:**
- Generate handoff artifact per orchestrator's schema (from → to → context → plan).
- Invoke each agent in the defined order, passing the handoff artifact.
- After each agent completes, report progress before moving to next.
- At the end, summarize all changes made across agents.

### Invariants (never violate)
- Always follow `orchestrator.md` routing — do not invent new agent paths.
- For standalone/near-standalone inputs, allow no-report auto-dispatch; explicit user intent always overrides auto mode.
- Invariant check must happen BEFORE routing, not after.
- If acceptance criteria exist in Phase C, treat them as a checklist to verify after all agents finish.

**Related files:**
- Orchestrator agent: [`.cursor/agents/orchestrator.md`](mdc:.cursor/agents/orchestrator.md)
- Orchestrator skills: [`.cursor/skills/orchestrator-skills/SKILL.md`](mdc:.cursor/skills/orchestrator-skills/SKILL.md)
- Agent registry: [`.cursor/AGENTS.md`](mdc:.cursor/AGENTS.md)
- Plan template workflow: [`.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md`](mdc:.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md)

---

## 사용자용 (한글)

### 이 커맨드가 하는 일

계획 파일(또는 작업 설명)을 입력하면, **기존 오케스트레이터·에이전트 시스템을 그대로 활용해** 적재적소 에이전트에 순서대로 작업을 시킵니다. 오케스트레이터를 "새로 만드는" 게 아니라, 커맨드 형태로 **진입점**을 제공하는 역할입니다.

### 사용 방법

```text
/cm_run
계획 파일: .cursor/docs/plans/2026-04-10_주제.md

목표: (1~3줄)
비목표: (1~3줄)
수용 기준:
- 조건 1
- 조건 2
다음 액션: planner 선행 / 또는 바로 feature
```

또는 계획 파일 없이 작업을 직접 설명해도 됩니다:

```text
/cm_run
로그인 페이지 UI와 Server Action을 함께 만들어줘.
인증은 cookie 기반, 에러 처리 포함.
```

### 실행 흐름

```
입력(계획 파일 또는 설명)
  └─ Intent 분류 + 복잡도 평가
       └─ (기본) 내부 Phase 3 기록만 남기고 권장안 자동 실행
            ├─ 보고/분석 명시: 사용자 대상 Phase 3 보고 후 실행
            ├─ 모드 명시(순차/병렬): 명시 모드로 즉시 실행
            └─ 수정 요청: 실행 중단 후 재계획
                 └─ 에이전트 순서 실행
                 ├─ planner (필요 시)
                 ├─ feature / ui / api / tdd / test
                 └─ commit (필요 시)
                      └─ 전체 결과 요약 보고
```

### `gemini-assist-plan` 워크플로와 이어 쓰기

1. Plan 모드에서 초안 → `/gemini-assist-plan`으로 외부 검토·Reconciliation 완료
2. 계획 파일 아래 **Phase C 핸드오프 블록** 작성
3. `/cm_run 계획 파일: .cursor/docs/plans/...md` 입력
4. 기본은 무보고 자동 실행(내부 Phase 3 기록 유지), 명시 입력 시 해당 모드/보고 흐름 적용

### 단일 저장소 정합 유지 규칙

- 변경의 **정본 기준**: 현재 저장소의 `.cursor/commands/cm_run.md`
- 아래 항목이 바뀌면 같은 작업에서 관련 파일을 함께 점검/반영합니다.
  - Intent 분류 체계
  - 라우팅 테이블
  - Phase 3 조건부 보고/내부 기록 규칙
  - 불변 조건(Invariants)
- 수동 체크리스트:
  1. `단독/유사 단독 무보고 자동 실행 + 내부 Phase 3 기록` 규칙이 유지되는지 확인
  2. 예시 경로가 현재 저장소 기준 상대 경로(`.cursor/...`)로 작성되어 있는지 확인
  3. 관련 참조(`orchestrator`, `AGENTS`, `PLAYBOOK`)가 실제 파일을 가리키는지 확인

### 주의

- `/cm_run` 단독/유사 단독 입력은 사용자 대상 보고 없이 권장안을 자동 실행합니다.
- 이때도 내부적으로는 Phase 3 기록(Intent/복잡도/근거/실행계획/수용기준)을 남깁니다.
- `보고해`/`먼저 분석`을 명시하면 사용자 대상 실행 계획 보고를 먼저 보여줍니다.
- 실행 방식을 명시(`순차`/`병렬`)하면 해당 모드를 우선 적용합니다.
- `COMPLEX` 또는 `MEDIUM/HIGH`에서 독립 작업이 2개 이상이면, 병렬 요청을 따로 쓰지 않아도 **권장 병렬안**을 먼저 제안합니다.
- 오케스트레이터의 라우팅 규칙과 레포 불변 조건(핵심 에이전트 자산 삭제 제한 등)을 그대로 따릅니다.
- 디자인/UI/스타일 작업일 때만 디자인 토큰 정책 원본(`.cursor/rules/design-token-enforcement.mdc`)을 참조해 실행 전 점검합니다.
- 비디자인 작업은 디자인 토큰 게이트로 불필요하게 차단하지 않습니다.
