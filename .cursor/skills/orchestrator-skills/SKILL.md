---
name: orchestrator-skills
description: Core functions for Orchestrator agent - request analysis, agent selection, task distribution, conflict detection, multi-agent coordination. Use when orchestrating complex or multi-step tasks, distributing work across agents, or coordinating multiple agents.
---

# Orchestrator Skills

## Language Separation
**Internal (Agent reads)**: English. **User-facing**: Korean.

## Overview

Core functions for Orchestrator: request analysis, agent selection, task distribution, conflict detection, multi-agent coordination.

## Skills

### 1. Analyze User Request
Parse request, classify task type, assess complexity, identify required capabilities and dependencies. When answers depend on **current** framework/library facts or the web, apply **[research-recency-authority.mdc](mdc:.cursor/rules/research-recency-authority.mdc)**: session **Today** as recency anchor, **Context7 first** then tiered sources (vendor docs > standards > release notes > blogs); say **As of {Today}** when claiming “latest” behavior.

### 2. Discover Available Agents
List `.cursor/agents/`, extract name/description/capabilities/triggers from each agent file.

### 3. Select Appropriate Agent(s)
Match task requirements with agent capabilities. Document selection reasoning.

### 4. Create Distribution Plan
Define task sequence, workflow, expected completion per agent.

### 5. Detect Agent Conflicts
Check for overlapping tasks, contradictory instructions, resource conflicts, dependency issues.

### 6. Generate Distribution Report
Create user-friendly report in Korean with confirmation request.

### 7. Coordinate Multi-Agent Tasks
Define execution order (sequential/parallel), data flow, coordination checkpoints.

Parallel-first proposal rule:
- If intent is `COMPLEX`, or complexity is `MEDIUM/HIGH` with at least two independent workstreams, proactively prepare both `기본 순차안` and `권장 병렬안`.
- Do not wait for the user to ask for parallel execution; include the proposal in the pre-execution report first.
- If dependency coupling is high (shared state, ordered writes, migration sequence), report why parallelization is unsafe and recommend sequential execution only.

### 8. Monitor Task Progress
Track completion status, report progress, identify blockers.

### 9. Update Agent Registry
When new agents are added, check conflicts and update registry.

### 10. Design Token Compliance Gate
Before execution, if the request affects design/UI/styling, reference [design-token-enforcement.mdc](mdc:.cursor/rules/design-token-enforcement.mdc) and include compliance status in the pre-execution report. Do not block non-design requests with this gate.

### 11. UI Work Post-Review Routing (ThemeContrastAudit)
After a UI/styling implementation is complete (files: `*.tsx`, `*.css`, `globals.css`, `tailwind.config.*`):
1. Route to `agentCritic` with **Mode 4: ThemeContrastAudit** automatically.
2. Include result fields in the completion report: `token_gate_result`, `contrast_violations`, `violations_fixed`, `escalated`.
3. On FAIL: re-dispatch to the implementing agent (max **2 retries**). After 2 retries, escalate to user with the violation list and halt.
4. Non-styling changes (`lib/`, `types/`, `api/`, `actions/` without style imports) are **exempt** from ThemeContrastAudit.

## Usage Guidelines

- Always analyze request before distribution
- Always check for conflicts
- Always get user confirmation
- Always report in Korean
- Use Codebase Search / list_dir to discover agents
- When parallel trigger conditions are met, include both sequential and parallel options in the same report and ask user to pick `{순차 | 병렬(권장) | 수정 요청}` before dispatch
- **Repo invariants**: If routing would cause **deletion or emptying** of paths that match documented mirrors (see `.cursor/AGENTS.md`, `p_docs/.../01_에이전트_스킬_룰_매핑표.md` §2.1) or contradict an **earlier explicit user decision** in the thread, ask **one** clarifying question before proceeding (aligned with `.cursor/agents/orchestrator.md`).
- **Design-token gate scope**: apply only to design/UI/styling tasks; non-design tasks must proceed without unnecessary blocking.

## Quality Standards

- Clear task classification
- Documented selection reasoning
- Korean user reports
- Conflict-free distribution
- External-knowledge tasks respect **recency + authority** ([research-recency-authority.mdc](mdc:.cursor/rules/research-recency-authority.mdc))
- Pre-execution report includes design-token compliance result, violation count, and handling (stop-confirm or auto-fix+report) when applicable

## Related Cursor skill (Next.js)

- **`next-orchestrate`** (`.cursor/skills/next-orchestrate/SKILL.md`): Next 레포에서 멀티 에이전트 워크플로 설명·실행 힌트가 필요할 때 참고합니다. Intent에 **`TDD_WORKFLOW`** 가 있으면 **`tdd`** 로 라우팅합니다.

---

## 사용자용 설명 (한글)

오케스트레이터용 스킬 요약입니다.

**요청 분석**: 작업이 **최신** 프레임워크·라이브러리 사실이나 웹에 의존하면 [research-recency-authority.mdc](mdc:.cursor/rules/research-recency-authority.mdc)를 따릅니다 — 세션 **오늘** 기준, **Context7 우선**, 공식 문서보다 낮은 출처는 신중히.

**품질**: 외부 지식이 들어가는 분배도 **최신성·출처 권위** 규칙을 만족해야 합니다.

**디자인 토큰 게이트**: 디자인/UI/스타일 작업일 때만 정책 원본 [design-token-enforcement.mdc](mdc:.cursor/rules/design-token-enforcement.mdc)를 참조해 실행 전 확인합니다. 비디자인 작업은 이 게이트로 차단하지 않습니다.

**사전 보고 항목**: 적용 대상인 경우 토큰 준수 결과, 위반 개수, 처리 방식(수정 필수 후 진행 또는 예외 승인 후 진행)을 함께 안내합니다.
**강제 규칙**: 토큰 게이트 결과가 `FAIL`이면 구현 에이전트 dispatch를 진행하지 않습니다. 수정으로 `PASS`를 만들거나, 사용자의 명시적 예외 승인 후에만 진행합니다.

**병렬 선제 제안 규칙**: `COMPLEX`이거나 `MEDIUM/HIGH`에서 독립 작업이 2개 이상이면, 사용자가 따로 말하지 않아도 실행 전 보고에 `기본 순차안`과 `권장 병렬안`을 함께 제시합니다. 의존성이 높아 병렬이 위험하면 그 사유를 명시하고 순차안만 권장합니다.

**UI 작업 후속 라우팅 (ThemeContrastAudit)**: 스타일 파일이 포함된 UI 작업 완료 후 자동으로 `agentCritic` Mode 4를 실행합니다. FAIL 시 최대 2회 재시도, 초과 시 사용자에게 위반 목록 에스컬레이션 후 중단. 비스타일 작업(`lib/`, `types/`, `api/` 등)은 적용 제외입니다.
