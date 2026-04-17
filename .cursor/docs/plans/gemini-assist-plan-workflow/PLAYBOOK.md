# 최적 사용 워크플로 — PLAYBOOK

## Internal Instructions (English)

**Purpose:** Single reference for **high-quality, efficient planning** from Cursor Plan mode through external review to **orchestrator handoff**. This doc is **operational** (human + agent behavior), not executable automation.

**Phases:** A = draft in Plan mode (template-aligned). B = `/gemini-assist-plan` (optional Step 1 skip; **Agent mode: Gemini CLI runs automatically**; Plan mode: user runs CLI manually; Step 3 Reconciliation + Phase C block auto-appended). D = `/cm_run 계획 파일: ...` invokes the orchestrator agent system in order; use `planner` first when file-level scope is unclear ([agent-handoff.mdc](mdc:.cursor/rules/agent-handoff.mdc)).

**Principles:** Markdown plan ≠ `planner` JSON handoff—**translate** before execution (Phase C block). Structure deletes / mirror changes must respect [orchestrator invariants](mdc:.cursor/agents/orchestrator.md) and [AGENTS.md](mdc:.cursor/AGENTS.md).

**Related files:** [gemini-assist-plan.md](mdc:.cursor/commands/gemini-assist-plan.md), [\_TEMPLATE_gemini_assist_plan.md](_TEMPLATE_gemini_assist_plan.md), [TODO.md](TODO.md).

---

## 사용자용 설명 (한글)

고품질·효율·명확한 핸드오프를 위한 **권장 운영 절차**입니다. 에이전트·사용자 모두 이 순서를 기본으로 삼으면 됩니다.

### 원칙 (3가지)

- **역할 분리**: [`/gemini-assist-plan`](mdc:.cursor/commands/gemini-assist-plan.md) 산출물은 **의사결정·비판 검토 로그**용 마크다운이다. `planner`의 **파일 단위 구현 계획·핸드오프 JSON**과 형식이 다를 수 있으므로, Phase C 블록이 그 번역 역할을 한다.
- **Agent 모드 자동 실행**: Agent 모드에서 `/gemini-assist-plan`을 쓰면 Gemini CLI 실행·문서 반영·Reconciliation·Phase C 블록까지 에이전트가 자동 처리한다. Plan 모드에서는 CLI를 실행할 수 없으므로 Agent 모드로 전환 후 사용한다.
- **불변·충돌 선행**: 구조 삭제·미러 정리 등은 [`orchestrator`](mdc:.cursor/agents/orchestrator.md)·[`AGENTS.md`](mdc:.cursor/AGENTS.md)와 겹치면 실행 전에 범위를 고정한다.

### Anti-Overrun 운영규칙

- `설명해줘`, `질문`, `계획 검토` 요청에서는 설명/검토 응답만 수행하고 구현 작업으로 확장하지 않는다.
- `/gemini-assist-plan` 단계에서는 계획 파일 편집(초안, 외부 리뷰 반영, Reconciliation, Phase C, `.plan.md` 동기화) 외 작업을 금지한다.
- 실행 전환은 `/cm_run`에서만 허용하며, Phase 3 선택 전에는 dispatch를 시작하지 않는다.
- 종료 고정 문구: `계획이 완성됐습니다. 실행은 /cm_run 승인 후 진행합니다.`
- 종료 선택지 고정:
  - `1) 설명만 더 보기`
  - `2) 계획 수정`
  - `3) 실행 전환 (/cm_run)`

### Gemini CLI Failure Taxonomy

| 패턴 | 증상 예시 | 기본 대응 |
| --- | --- | --- |
| `long_prompt_inline` | 긴 인라인 인자 실패/잘림 | `json-stdin`(stdin 파이프)로 전환 |
| `missing_toolchain` | 보조 명령 미지원 | 최소 의존 템플릿으로 대체 |
| `quota_retry` | quota / rate limit | `json-stdin-plan` 1회 후 필요 시 요약 모드 |
| `headless_timeout` | 지연·타임아웃 | 300초 관찰 정책, 분할 재시도 ([gemini-assist-plan 커맨드](mdc:.cursor/commands/gemini-assist-plan.md)) |
| `wrapper_runtime_failure` | 래퍼 실행 실패 | 셸 네이티브 stdin 파일 경로로 전환 |

### Soft Block Policy

- 위험 패턴 감지 시 즉시 하드 중단하지 않고, 경고 + 안전 경로를 먼저 제시한다.
- 기본 실행은 [gemini-assist-plan.md](mdc:.cursor/commands/gemini-assist-plan.md)의 **json 우선·폴백 체인**을 따른다.
- `.cursor/tmp_*` 는 실행 후 정리한다.
- 폴백까지 실패하면 중단 대신 제한사항을 명시한 최소 출력으로 Reconciliation이 가능해야 한다.
- Step 1에서 `기타(직접 입력)` 선택 후 자유 입력이 비어 있으면 Step 2로 진행하지 않고 재수집한다.

```mermaid
flowchart LR
  subgraph phaseA [Phase_A]
    P[Plan_mode_초안]
  end
  subgraph phaseB [Phase_B]
    G["/gemini-assist-plan"]
    E2[외부검토_Gemini]
    R[Reconciliation]
  end
  subgraph phaseC [Phase_C]
    H[실행용_핸드오프_블록]
  end
  subgraph phaseD [Phase_D]
    O["/cm_run"]
    X[planner_feature_등]
  end
  P --> G
  G --> E2 --> R
  R --> H --> O --> X
```

---

### Phase A — Plan 모드에서 잘 쓰기 (품질)

**목표**: 템플릿 [`_TEMPLATE_gemini_assist_plan.md`](_TEMPLATE_gemini_assist_plan.md) 기준 **배경·비목표·가정·대안·추천·리스크**를 빈칸 없이 채울 수 있을 만큼 정리한다.

**효율**

- 처음부터 템플릿을 복사해 두면 Phase B 재작업이 줄어든다.
- **비목표**를 먼저 쓰면 외부 검토에서 범위 난립이 줄어든다.

**품질 게이트**: 「추천안이 왜 그 안인지」 한 단락이 없으면 Phase B로 넘기지 않는다.

---

### Phase B — `/gemini-assist-plan` (외부 검토 + 조정)

**목표**: [커맨드 전문](mdc:.cursor/commands/gemini-assist-plan.md) Step 1~3 완료.

**분기**

- Phase A에서 파일을 이미 채웠다면: **「Step 1 생략, 이 파일 기준 Step 2·3만」** + **계획 파일 경로**를 채팅에 명시한다.
- 비어 있었다면 `/gemini-assist-plan`만으로 Step 1부터 진행해도 된다.

**Step 2**: **Agent 모드**에서 `/gemini-assist-plan`을 쓰면 에이전트가 preflight 후 **`json-stdin` → `json-stdin-plan` → `text-stdin-plan`** 순으로 시도하고 「외부 리뷰」에 반영한다. 상세는 [gemini-assist-plan.md](mdc:.cursor/commands/gemini-assist-plan.md), 실행 정규화는 [external-review-runner/SKILL.md](mdc:.cursor/skills/external-review-runner/SKILL.md). **Plan 모드**에서는 CLI를 직접 못 쓰므로 Agent 모드 전환 또는 터미널에서 동일 정책(`--output-format json` 우선)으로 실행한다.

권장 재현용(제한 모드 요약):

```bash
gemini --approval-mode plan -p "" --output-format json < ".cursor/tmp_gemini_review_prompt.txt"
```

**Step 3**: Reconciliation에서 **부분 채택**도 **이유**가 있어야 한다. **수정된 최종 계획 요약**은 표와 모순되면 안 된다.

**품질 등급 표기**: Step 3 완료 시 외부 리뷰 품질 등급을 함께 남긴다.
- `완전`: 외부 리뷰 원문/핵심 논점이 정상 반영됨
- `부분`: 일부만 반영되었거나 축약 경로가 포함됨
- `제한`: 폴백 요약 중심으로 제한사항이 큼

---

### Phase C — 실행용 한 겹 정리 (오케스트레이터가 쓰기 좋게)

**목표**: 조율·구현 에이전트가 바로 쓸 **짧은 입력**으로 줄인다. 계획 문서 맨 아래에 붙이거나, 새 채팅 첫 메시지에만 써도 된다.

**권장 블록**

1. **단일 근거**: 확정 계획 파일 경로 한 줄 (`.cursor/docs/plans/execution-plans/drafts/...md` 권장).
2. **목표 / 비목표 / 가정** (각 2~4줄).
3. **수용 기준** (체크 가능한 문장 3~7개).
4. **위험·불변**: `.cursor` 핵심 자산 폴더 삭제, 라우팅/룰 정합 이탈 등 orchestrator invariants에 걸릴 수 있는 것.
5. **다음 액션**: 복잡 → `planner`에 파일·단계 쪼개기 요청 / 단순 → `feature`·`ui`·`api` 직행.

**품질**: Reconciliation에서 **불채택**한 외부 제안이 실행 단계에서 다시 살아나지 않게 Phase C에 반영 여부를 맞춘다.

---

### Phase D — 오케스트레이터로 진행

**목표**: [AGENTS.md](mdc:.cursor/AGENTS.md) 흐름대로 멀티스텝이면 `orchestrator`가 라우팅한다.

**첫 메시지 예시**

```text
/cm_run
계획 파일: .cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_topic.md
```

Phase C 블록이 계획 파일 안에 있으면 `/cm_run`이 자동으로 읽는다. 별도로 붙여넣어도 된다.

**분기**

- 구현 범위·파일 단위가 **불명확** → `planner` 선행이 안전하다 ([agent-handoff.mdc](mdc:.cursor/rules/agent-handoff.mdc)).
- 파일·단계가 **명확** → `feature`/`tdd` 등 단순 경로로 보낸다.

---

### 비효율·저품질 패턴 (피하기)

- Phase B 없이 바로 구현 → 긍정 편향만 남기 쉽다.
- Phase C 없이 긴 계획 전체를 오케스트레이터에 붙이기 → 컨텍스트 낭비.
- 구조 변경을 말만 하고 던지기 → invariants 충돌 시 진행이 멈춘다. Phase C에서 범위를 박아 둔다.

---

**한글 요약**: Plan으로 템플릿급 초안 → `/gemini-assist-plan`(Agent 모드에서 Gemini 자동 실행·Reconciliation·Phase C 블록까지) → `/cm_run 계획 파일: ...`으로 에이전트 순서 실행.
