# /cm_run — 오케스트레이터 에이전트 시스템으로 작업을 라우팅하는 실행 진입 커맨드

## Internal Instructions (English)

You are the entry point for the existing orchestrator agent system.
Read user input (plan file + optional Phase C block, or plain task description), invoke orchestrator with structured input, and dispatch in the right order.
Do not bypass or replace orchestrator logic.

### Step 1 — Parse input

Accept one of these forms:
- `plan file path` (root-relative)
- `plan file path` + optional **Phase C block**
- plain task description

If scope is ambiguous, use **AskQuestion** (multiple-choice + one free-text option). Do not guess target scope.

### Step 2 — Load context

If a plan file path is provided:
1. Read the file.
2. Extract **수정된 최종 계획 요약** and **Phase C 핸드오프 블록** if present.
3. Treat extracted content as authoritative task description.

If no plan file is provided, use raw user description.

### Step 3 — Invoke orchestrator workflow

Use orchestrator canonical workflow: `.cursor/agents/orchestrator.md`.

Mandatory points:
- Run invariant check before routing.
- UI/design/styling work: follow the **host repo** style/token/accessibility rules; this portable bundle does not ship a fixed token rule file.
- If intent is `COMPLEX`, or complexity is `MEDIUM/HIGH` with at least 2 independent workstreams, prepare both:
  - `기본 순차안` (safe fallback)
  - `권장 병렬안` (faster path)
- For standalone/near-standalone `/cm_run` input, skip user-facing Verify report and auto-dispatch with recommended mode.
- Preserve internal verify log fields (`intent`, `complexity`, `evidence`, `execution_plan`, `acceptance_criteria`) in handoff/log.
- If user explicitly specifies run mode (`순차`/`병렬`), honor it.
- If user explicitly requests reporting (`보고해`/`먼저 분석`), show Verify report first.
- If user does not specify mode, dispatch automatically with recommended mode.
- If user requests modification, pause dispatch and request revised scope.
- If dependencies are strict (shared state, ordered writes), explain why parallelization is not recommended and keep sequential plan only.

### Step 4 — Dispatch

- Create handoff artifact (`from -> to -> context -> plan`)
- Execute agents in confirmed order
- Report progress between agent steps
- Summarize final outcome with acceptance-criteria verification when present

### Invariants (never violate)
- Keep orchestrator routing table unchanged.
- Keep explicit user intent priority; allow no-report auto-dispatch only for standalone/near-standalone input.
- Never delete/empty/simplify mirrored agent assets without explicit approval.

---

## 사용자용 (한글)

### 이 커맨드가 하는 일

계획 파일(또는 작업 설명)을 입력하면, **기존 오케스트레이터·에이전트 시스템을 그대로 활용해** 적재적소 에이전트에 순서대로 작업을 시킵니다.

### 사용 방법

```text
/cm_run
계획 파일: .cursor/docs/plans/execution-plans/drafts/2026-04-10_주제.md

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
로그인 페이지 UI와 API 연동을 함께 만들어줘.
에러 처리는 사용자 메시지까지 포함해줘.
```

### 실행 흐름

```
입력(계획 파일 또는 설명)
  └─ 대상 범위 확인
       └─ Intent 분류 + 복잡도 평가
            └─ 병렬 조건 충족 시 `기본 순차안 + 권장 병렬안` 함께 제시
            └─ (기본) 내부 Verify 기록만 남기고 권장안 자동 실행
                 ├─ 보고/분석 명시: 사용자 대상 Verify 보고 후 실행
                 ├─ 모드 명시 있음: 명시 모드 즉시 실행
                 └─ 수정 요청: 재계획 후 실행
```

### 두 가지 실행 흐름

1. `plan -> /gemini-assist-plan -> /cm_run`
2. 계획 파일 없이 직접 `/cm_run` 입력

### 주의

- `/cm_run` 단독/유사 단독 입력은 사용자 대상 분석 보고를 생략하고 권장안으로 자동 실행합니다.
- 내부적으로는 Verify 기록(Intent/복잡도/근거/실행계획/수용기준)을 의무 보존합니다.
- `보고해`/`먼저 분석`을 명시하면 사용자 대상 Verify 보고를 먼저 제공합니다.
- `COMPLEX` 또는 `MEDIUM/HIGH`에서 독립 작업 2개 이상이면 병렬 요청이 없어도 권장 병렬안을 먼저 제안합니다.
- 실행 방식을 명시하면 해당 모드를 우선 적용합니다.
- UI 작업은 호스트 스타일 정책이 있으면 반영합니다.
- 비디자인 작업은 스타일 게이트로 불필요하게 막지 않습니다.
