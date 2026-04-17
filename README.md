# Agent Planning With Gemini

Cursor에서 계획 품질을 높이고 실행 전환을 안전하게 만들기 위한 워크플로 패키지입니다.  
핵심은 **계획(검토)과 실행(구현)을 분리**해 품질을 높이고 시행착오를 줄이는 것입니다.

**최신 반영(패키지 정합):** 계획 초안은 `.cursor/docs/plans/execution-plans/drafts/` 에 두고, `/gemini-assist-plan`의 외부 리뷰는 **json 우선 + 폴백 체인**, 헤드리스 **최대 300초 관찰**, `.cursor/tmp_*` 정리 규칙을 따릅니다. 상세는 각 커맨드 파일과 `.cursor/skills/external-review-runner/SKILL.md`를 보세요.

## 🚀 Quick Start

| 단계 | 실행 |
| --- | --- |
| 1 | `plan 모드`에서 계획 초안 작성 |
| 2 | `/gemini-assist-plan` 실행 |
| 3 | `/cm_run` 실행 |

`plan 모드 -> /gemini-assist-plan -> /cm_run(작업 실행)`

---

## 🎯 이 워크플로를 만든 이유

| 문제 | 설명 |
| --- | --- |
| 범위 흔들림 | 계획 없이 구현을 시작하면 범위가 쉽게 흔들립니다. |
| 근거 없는 수용 | 외부 리뷰를 받더라도 근거 없이 수용하면 품질이 불안정해집니다. |
| 라우팅 불일치 | 실행 직전 입력 형식이 제각각이면 라우팅 일관성이 깨집니다. |

그래서 다음 원칙으로 설계했습니다.

| 원칙 | 설명 |
| --- | --- |
| **분리** | `/gemini-assist-plan`은 계획 전용, `/cm_run`은 실행 전용 |
| **검증** | Reconciliation(채택/불채택/부분 + 이유)으로 의사결정 근거 기록 |
| **표준화** | Phase C 핸드오프로 실행 입력 형식 통일 |
| **추적성** | 나중에 왜 그렇게 실행했는지 문서로 재구성 가능 |

---

## 👥 누구에게 유용한가

| 대상 | 효용 |
| --- | --- |
| **비전문가** | 정해진 절차를 따라가며 실수 확률을 낮출 수 있습니다. |
| **비전문가** | 문서 기준 복구가 쉬워집니다. |
| **전문가** | 복잡한 작업에서 범위/리스크/근거를 명확히 관리할 수 있습니다. |
| **전문가** | 팀 표준으로 이식하기 쉽습니다. |

---

## 📦 구성 파일 (현재 패키지 기준)

### 🧭 커맨드

| 파일 |
| --- |
| `.cursor/commands/gemini-assist-plan.md` |
| `.cursor/commands/cm_run.md` |

### 🤖 에이전트

| 파일 |
| --- |
| `.cursor/agents/orchestrator.md` |
| `.cursor/agents/planner.md` |
| `.cursor/agents/feature.md` |
| `.cursor/agents/ui.md` |
| `.cursor/agents/api.md` |
| `.cursor/agents/test.md` |
| `.cursor/agents/commit.md` |
| `.cursor/agents/tdd.md` |
| `.cursor/agents/agentCritic.md` |

### 🧠 스킬

| 파일 |
| --- |
| `.cursor/skills/orchestrator-skills/SKILL.md` |
| `.cursor/skills/external-review-runner/SKILL.md` |

### 📂 계획 문서 위치 (경로 규약)

| 용도 | 경로 |
| --- | --- |
| 새 초안 (권장) | `.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_topic.md` |
| 운영/태그용 (선택) | `.cursor/docs/plans/execution-plans/live/` |

### 📏 규칙

| 파일 |
| --- |
| `.cursor/rules/orchestrator.mdc` |
| `.cursor/rules/agent-handoff.mdc` |
| `.cursor/rules/research-recency-authority.mdc` |
| `.cursor/rules/gemini-cli-safety.mdc` |

**호스트 전용(이 번들에 없음):** 디자인 토큰/컴포넌트 강제 규칙이 필요하면 대상 앱 레포의 `.cursor/rules/`에 추가하세요.

### 📚 운영 문서

| 파일 |
| --- |
| `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md` |
| `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md` |
| `.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md` |
| `.cursor/AGENTS.md` |

---

## 🛠 실제 사용법 (권장)

| 단계 | 설명 |
| --- | --- |
| **1) plan 모드에서 초안 작성** | 목표/비목표/제약/완료조건을 먼저 정리하고, 템플릿 `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md`를 사용해 **drafts** 경로에 복사·작성 |
| **2) `/gemini-assist-plan` 실행** | 외부 관점 검토 + Reconciliation 정리, 이 단계의 목적은 **구현이 아니라 계획 품질 강화** (Gemini 실행은 json 우선, 실패 시 폴백·300초 관찰·tmp 정리는 커맨드/스킬 참고) |
| **3) `/cm_run` 실행** | 입력 예시: `/cm_run` + `계획 파일: .cursor/docs/plans/execution-plans/drafts/2026-04-14_my-topic.md`, 오케스트레이터가 Intent/복잡도/라우팅을 판단해 실행 체인으로 전환 |

---

## 🧩 Phase C 핸드오프 설명 (부가)

Phase C 블록은 `/cm_run`이 계획을 안정적으로 해석하도록 돕는 **실행 입력 레이어**입니다.

| 항목 | 내용 |
| --- | --- |
| 목적 | 긴 계획 문서를 실행 가능한 요약으로 변환 |
| 위치 | 계획 문서 하단 `## 실행 핸드오프 (Phase C)` |
| 원칙 | 서술형보다 체크 가능한 문장 중심 |

권장 필드:
- 계획 파일
- 목표 (1~3줄)
- 비목표 (1~3줄)
- 수용 기준 (3~7개)
- 불변/위험
- 다음 액션

예시:

```md
## 실행 핸드오프 (Phase C)

- 계획 파일: .cursor/docs/plans/execution-plans/drafts/2026-04-14_my-topic.md
- 목표: 계획 검토 결과를 반영해 실행 라우팅을 안정화한다.
- 비목표: UI 리디자인, 인프라 마이그레이션은 포함하지 않는다.
- 수용 기준:
  - Reconciliation 결정이 최종 계획 요약과 모순되지 않는다.
  - /cm_run 입력 시 의도 분류와 라우팅이 끊기지 않는다.
- 불변/위험:
  - 핵심 .cursor 자산 삭제 금지
- 다음 액션: planner 선행 후 feature 라우팅
```

---

## 🔄 팀 공유/이식 가이드

| 순서 | 작업 |
| --- | --- |
| 1 | 대상 프로젝트 루트에 `.cursor/` 복사 |
| 2 | 커맨드 인식 확인: `/gemini-assist-plan`, `/cm_run` |
| 3 | 작은 샘플 계획으로 스모크 테스트 |
| 4 | 팀 정책 차이가 있으면 `.cursor/rules/*.mdc`부터 조정 |

---

## ⚠️ 자주 하는 실수

| 실수 | 영향 |
| --- | --- |
| `/gemini-assist-plan` 단계에서 구현까지 시작 | 계획/실행 분리가 깨짐 |
| Reconciliation에 이유를 남기지 않음 | 의사결정 추적성 저하 |
| `/cm_run`에 계획 파일 경로 없이 모호한 입력 전달 | 라우팅 안정성 저하 |
| 계획 파일을 `execution-plans/drafts/`가 아닌 옛 경로로만 관리 | 커맨드·스모크 예시와 불일치 |
| 절대 경로를 문서에 하드코딩해 이식성 저하 | 팀/환경 재사용 어려움 |

---

## ✅ 최종 체크리스트

| 체크 | 질문 |
| --- | --- |
| 1 | 비목표가 명확한가? |
| 2 | Reconciliation이 작성됐는가? |
| 3 | Phase C 핸드오프가 포함됐는가? |
| 4 | `/cm_run` 입력이 계획 파일 기준으로 명확한가? (경로가 `execution-plans/drafts/` 기준인가?) |

4개가 모두 YES면, 실행 품질이 안정적으로 올라갑니다.
