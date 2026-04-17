---
title: "(주제 한 줄)"
date: YYYY-MM-DD
status: draft
---

## Internal Instructions (English)

Copy this file to `.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_short-topic.md` (권장). 팀이 다른 관례를 쓰면 그에 맞춰도 됩니다. Fill every section before calling the workflow “done.” **External review** is pasted after running the prompt in `gemini-assist-plan` command Step 2. **Reconciliation** is mandatory: record accept/partial/reject with reasons.

---

# (주제) — 계획 초안

## 배경 / 목표

- 왜 지금 이 계획이 필요한지 (1~3문단)

## 비목표 (Non-goals)

- 이번에 **하지 않을** 것 (범위 고정)

## 현재 상태 / 가정

- 레포·정책·제약·의존성 등 검증 전제

## 대안 비교

| 대안 | 장점 | 단점 |
|------|------|------|
| A — … | | |
| B — … | | |

## 추천안

- 무엇을 할지, 왜 그 안을 택했는지

## 리스크 / 미결정 사항

- 열린 질문, 결정 필요한 지점

---

## 외부 리뷰 (Gemini 등)

_Plan 모드에서는 CLI를 쓰기 어려울 수 있음. `gemini-assist-plan` 커맨드 Step 2 프롬프트로 터미널/Agent에서 실행한 뒤, **여기에 출력 전체를 붙여넣기**._

```
(붙여넣기)
```

---

## Reconciliation (조정)

외부 의견을 **무조건 반영하지 말 것.** 결정과 이유를 남긴다.

| 항목 | 외부 의견 요지 | 결정 (채택 / 불채택 / 부분) | 이유 |
|------|----------------|-----------------------------|------|
| | | | |
| | | | |

---

## 수정된 최종 계획 요약

_Reconciliation 반영 후 5~10줄로 요약._

- (요약 문단 작성)

---

---

## 실행 핸드오프 — Phase C

_`/gemini-assist-plan` Step 4가 자동으로 채워 줍니다. 직접 써도 됩니다._

- **계획 파일**: (이 파일 경로)
- **목표**: (1~3줄)
- **비목표**: (1~3줄)
- **수용 기준**:
  - (체크 가능한 조건 1)
  - (체크 가능한 조건 2)
- **불변/위험**: (`.cursor` 핵심 자산 삭제·정합 이탈 등 invariants에 걸릴 항목)
- **다음 액션**: `planner` 선행 필요 / 또는 `feature`·`ui`·`api` 직행

_이 블록을 채운 뒤 새 채팅에서 `/cm_run 계획 파일: (경로)` 를 입력하면 오케스트레이터 시스템이 에이전트 순서대로 실행합니다._

---

## 파일 네이밍 (안내)

- 권장: `.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_주제_짧게.md`
- 기존 문서와 공존: `AGENT_UPGRADE_PLAN.md`, `PHASE_3.1_BATCH_SELECTION_DELETE_PLAN.md` 등 이름 규칙이 있으면 그 스타일을 따라도 됨.

---

**한글 설명 (사용자용)**: 이 템플릿을 복사해 날짜·주제를 바꾼 뒤, 초안을 채우고 외부 검토를 붙인 다음 **Reconciliation 표** → **Phase C 블록**까지 작성하면 `/cm_run`으로 바로 실행할 수 있습니다.
