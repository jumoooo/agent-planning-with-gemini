# Gemini Assist Plan 워크플로 — 새 채팅 작업 TODO

> **참고 (2026-04):** 이 파일은 초기 구현 시 체크리스트로 쓰인 **이력 문서**입니다. 계획 파일 **권장 경로**는 `.cursor/docs/plans/execution-plans/drafts/` 입니다. 아래 본문 중 옛 경로(`.cursor/docs/plans/YYYY-MM-DD_...`만) 언급은 [PLAYBOOK.md](PLAYBOOK.md)·[커맨드](mdc:.cursor/commands/gemini-assist-plan.md)를 정본으로 해석합니다.

## Internal Instructions (English)

**Goal:** Implement the agreed **C+D** workflow: split phases (Plan vs Agent/CLI for Gemini), a single slash command, and a plan template with mandatory **Reconciliation** (accept/reject with reasons). This folder is the **handoff artifact** for a **new chat session**—complete tasks in order; do not skip the “verify against repo” steps.

**Outcomes:**

1. `.cursor/commands/gemini-assist-plan.md` — instructs the agent/user through Phase 1→3.
2. `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md` — copy-per-plan template with Background, Options, Recommendation, External review, Reconciliation table.
3. Optional one-line cross-links from `AGENTS.md` or `orchestrator-skills/SKILL.md` only if needed (avoid doc sprawl).

**Constraints:**

- Plan mode has **no reliable terminal** for the agent → Phase 2 must state: run Gemini CLI in **Agent mode** or **user terminal**, then paste/append output.
- Do not add CI/sync scripts unless explicitly requested later.
- Match Cursor conventions: `.cursor/commands/*.md`, plan drafts under `.cursor/docs/plans/execution-plans/drafts/`.

---

## 사용자용 설명 (한글)

새 채팅에서 **아래 순서대로** 진행하면 됩니다. 체크박스는 작업할 때마다 갱신하세요.

---

## 0. 새 채팅에서 먼저 읽을 것 (5분)

| 순서 | 파일 | 이유 |
|------|------|------|
| 1 | [`PLAYBOOK.md`](PLAYBOOK.md) | Phase A~D 최적 운영 절차 (품질·효율·핸드오프) |
| 2 | 본 파일 `TODO.md` | 레포 내 구현·완료 기준 |
| 3 | [Slash commands](https://cursor.com/docs/cli/reference/slash-commands) (외부) | 커맨드 파일 형식·동작 확인 |
| 4 | `.cursor/AGENTS.md` | 에이전트 진입점·정본 위치 |
| 5 | (선택) `.cursor/agents/orchestrator.md` | 지시 충돌·불변 조건 |

---

## 1. 산출물 (이번 세션에서 만들 파일)

| # | 경로 | 설명 |
|---|------|------|
| A | `.cursor/commands/gemini-assist-plan.md` | `/gemini-assist-plan` 슬래시 커맨드 본문 — **완료** |
| B | `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md` | 계획 초안용 템플릿 — **완료** |
| C | `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md` | Phase A~D 최적 운영 절차 — **완료** |
| (선택) | `AGENTS.md` 워크플로 한 단락 | 외부 리뷰·PLAYBOOK 교차 참조 — **완료** |

**선택 (필요할 때만):**

| # | 경로 | 조건 |
|---|------|------|
| C | `AGENTS.md` 워크플로 단락 | 적용함 (짧은 교차 참조) |
| D | `orchestrator-skills/SKILL.md` | **생략** (orchestrator.md와 중복 방지) |

---

## 2. Phase 1 — 템플릿 (파일 B) 상세 TODO

- [x] **파일 생성:** `_TEMPLATE_gemini_assist_plan.md`
- [x] **Frontmatter (선택):** `title`, `date`, `status: draft` 정도만 두어 검색·정리에 도움 (과하지 않게)
- [x] **필수 섹션 포함 (의미가 비면 안 됨):**
  - [x] **배경 / 목표** — 왜 지금 이 계획인지
  - [x] **비목표 (Non-goals)** — 하지 않을 것 (범위 고정)
  - [x] **현재 상태 / 가정** — 레포·정책·제약
  - [x] **대안 비교** — 최소 2안, 짧게 표로 (장단점)
  - [x] **추천안** — 무엇을 왜 할지
  - [x] **리스크 / 미결정 사항** — 열린 질문 목록
  - [x] **외부 리뷰 (Gemini 등)** — *Phase 2 이후* 붙이는 자리 (빈 섹션 + “여기에 출력 붙여넣기” 안내)
  - [x] **Reconciliation (조정)** — 표: `항목 | 외부 의견 요지 | 결정(채택/불채택/부분) | 이유`
  - [x] **수정된 최종 계획 요약** — Reconciliation 반영 후 5~10줄
- [x] **네이밍 규칙 (문서 하단에 안내 문단):**  
  실제 계획 파일 예: `.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_주제_짧게.md`

---

## 3. Phase 2 — 슬래시 커맨드 (파일 A) 상세 TODO

- [x] **파일 생성:** `gemini-assist-plan.md` in `.cursor/commands/`
- [x] **첫 줄 규칙:** Cursor 커스텀 커맨드 관례에 맞게 짧은 설명(한 줄 요약)
- [x] **명시할 단계:**
  - [x] **Step 1 (Plan 모드 OK):** 사용자 주제를 받고, 템플릿 B를 복사해 새 계획 파일 경로 제안 → 파일 작성 또는 초안 채움
- [x] **Step 1 보조:** 애매하면 **AskQuestion 2단계** — 1) 객관식(마지막 `기타(직접 입력)`) 2) `기타` 선택 시 별도 주관식 후속 질문
  - [x] **Step 2 (Agent 모드 또는 사용자 터미널):** Gemini CLI 실행 안내 — **Plan 모드에서는 에이전트가 터미널로 CLI를 돌리기 어려울 수 있음**을 명문화
  - [x] **Step 2 출력:** 외부 리뷰 프롬프트에 **역할, 비목표, 원하는 출력 형식(불릿/표), 반례·거절 환영** 포함 (긍정 편향만 받지 않기)
  - [x] **Step 3:** 외부 출력을 계획 문서의 “외부 리뷰”에 붙인 뒤, **Reconciliation 표** 채우고 최종 요약 수정
- [x] **금지/주의 한 줄:** “외부 의견을 무조건 반영하지 말 것. Reconciliation에서 이유와 함께 기록.”
- [x] **상대 경로 링크:** 템플릿 B와 `plans/` 네이밍 규칙을 커맨드 본문에서 찾기 쉽게 링크

---

## 4. Phase 3 — 레포 정합성 점검 (필수)

- [x] `orchestrator.md` / `orchestrator.mdc`의 “지시 충돌·불변” 절과 **문구 충돌 없음** 확인 (같은 말 반복만 하지 않기) — 본 워크플로는 구조 삭제·미러와 무관, 중복 서술 없음
- [x] 기존 `.cursor/docs/plans/*.md` 두 파일과 **목적 중복** 없음 (이 워크플로는 “외부 LLM 보조 계획” 전용)
- [x] `pnpm`/빌드는 **이번 산출물이 마크다운-only면 생략 가능**; TS/훅 수정 시에만 `pnpm lint` 등 실행

---

## 5. 완료 정의 (Definition of Done)

- [x] 파일 A·B가 레포에 존재하고, 새 채팅에서 경로만 보고도 따라 할 수 있음
- [x] Phase 2가 **Plan vs Agent 제약**을 사용자가 오해하지 않게 적혀 있음
- [x] 템플릿에 **Reconciliation**이 없으면 “미완”으로 간주
- [x] (선택 C) `AGENTS.md` 한 단락만 추가, orchestrator-skills(D)는 생략 (중복 최소화)

---

## 6. 새 채팅용 한 줄 프롬프트 (복사)

```text
.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md 를 읽고, 체크리스트 순서대로 파일 A·B를 구현해줘. 완료 후 Phase 3 정합성 점검까지 하고, 변경 파일 목록을 요약해줘.
```

---

## 이력

| 날짜 | 내용 |
|------|------|
| 2026-04-06 | C+D 워크플로 기준 상세 TODO 초안 작성 |
| 2026-04-06 | A/B 구현, AGENTS.md 교차 참조, Phase 3 점검 완료 |
| 2026-04-06 | PLAYBOOK.md 추가, 커맨드·AGENTS·TODO 링크 정리 |
