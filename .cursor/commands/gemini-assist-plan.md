# /gemini-assist-plan — 계획 초안(템플릿) → 외부 리뷰(Gemini 등) → Reconciliation → /cm_run 핸드오프

## Internal Instructions (English)

This command drives a **planning workflow** (not implementation). Follow the steps below in order.

### No-Execution Guard (critical)

- This command is strictly for **plan generation/review/reconciliation**.
- Do NOT perform implementation, scaffolding, or bulk file creation from this command.
- If the user asks for explanation/questions/review only, do least action (explain only, no edits).
- After Step 4.5, always stop at the execution gate and present fixed choices:
  - `1) 설명만 더 보기`
  - `2) 계획 수정`
  - `3) 실행 전환 (/cm_run)`
- Before user selects `3)`, never enter execution flow.

### Step 1 — Draft

- If user already has a plan file ready: skip to Step 2 and tell them so.
- Otherwise run scope collection with `hybrid_followup`.
  1) AskQuestion must be multiple-choice and include the last option `기타(직접 입력)`.
  2) If user picks `기타(직접 입력)`, immediately request free-text follow-up.
  3) If free-text follow-up is empty, soft block: short warning + re-ask same question.
  4) Do not model this as embedded bottom free-text in same AskQuestion form.
- After valid scope collection, copy `_TEMPLATE_gemini_assist_plan.md` to a new file:
  `.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_topic.md`
  and fill Background / Non-goals / Assumptions / Options / Recommendation / Risks.
  Leave **「외부 리뷰」** empty for now.

### Step 2 — External review via Gemini CLI

#### Step 2.1 — Preflight & error/quotas (always required)

Detect risk patterns before running Gemini CLI and classify them using **stderr + exit code**:

- `long_prompt_inline`
- `missing_toolchain`
- `quota_retry` (stderr에 `You have exhausted your capacity on this model. Your quota will reset after` 또는 반복되는 `Attempt .* failed` 패턴 포함)
- `headless_timeout` (timeout으로 종료(exit code `124`)되고 유효한 본문이 없는 상태에서 quota/timeout 패턴이 함께 관찰되는 경우)
- `wrapper_runtime_failure` (예: `python -c` 런처 실패, 셸에서 `gemini` 프로세스를 생성하지 못하는 경우)

Apply `detect -> warn -> fallback`:

- `long_prompt_inline` -> warn + `json-stdin`(stdin pipe)로 전환
- `missing_toolchain` -> warn + 최소한의 fallback 커맨드 템플릿 사용
- `quota_retry` -> warn + `quota_retry` 플래그 설정 후 `json-stdin-plan`으로 1회 재시도, 이후 제한 모드(text) 요약으로 다운그레이드
- `headless_timeout` -> warn + 페이로드를 축소/분할 후 `json-stdin-plan`으로 1회 재시도, 재실패 시 제한 모드로 간주
- `wrapper_runtime_failure` -> warn + shell-native stdin-file 실행으로 전환

필요 시, 본 리뷰 전에 **경량 health check**를 추가로 수행할 수 있습니다.

- health check에서조차 `quota_retry`/`headless_timeout`이 발생하면, 해당 실행에서는 외부 리뷰를 건너뛰고 `제한 사항`에만 원인을 기록합니다.
- health check가 통과하면 동일 모델/세션을 재사용해 본 리뷰를 진행합니다.

#### Step 2.2 — Execute strategy (json-first with required fallback chain)

자동화(headless) 플로우에서는 기본적으로 **구조화된 `json` 출력**을 사용하고, `text`는 최후의 폴백으로만 사용합니다.

선택 가능한 전략:

- `json-stdin` (기본): 전체 프롬프트를 stdin으로 전달하고 `--output-format json`을 사용.
- `json-stdin-plan` (fallback): `json-stdin`과 동일하되, `--approval-mode plan`을 강제해 도구 호출/인터랙션을 억제.
- `text-stdin-plan` (최후 수단): `--output-format text` + `--approval-mode plan`으로 짧은 요약만 받는 제한 모드.

필수 폴백 체인:

1. `json-stdin` 실행
   - 유효한 `response` 필드를 가진 JSON이 돌아오면 그대로 사용합니다.
   - `quota_retry`/`headless_timeout` 또는 JSON 파싱 실패가 발생하면 2단계로 이동합니다.
2. `json-stdin-plan`으로 1회 재시도
   - 성공 시, 파싱된 `response`를 리뷰 본문으로 사용하고, 제한 모드(`plan`)에서 실행되었음을 기록합니다.
   - 여전히 실패/timeout/비정형 JSON이면 3단계로 이동합니다.
3. 짧은 프롬프트 + `text-stdin-plan`으로 제한 모드 요약만 요청
   - 어느 정도라도 유효한 텍스트가 나오면 **제한 모드 요약**으로 간주하고, 상세 에러/용량 정보는 `제한 사항`에 요약 기록합니다.
   - 여전히 본문이 없으면 **실패**로 간주하고, 시도한 전략/커맨드/exit code를 구조화해 `제한 사항`에만 남깁니다.

#### Step 2.3 — Headless wait/observe policy (two-level check, required)

느린 json 응답에서의 오판을 방지하기 위해, 두 레벨의 관찰 정책을 사용합니다.

- **레벨 1 — 진행 여부 확인 (0~60초)**
  - 최초 60초 동안 stdout/json 파일에 유효한 JSON 헤더나 `stream-json` init 이벤트, 일부 출력이 기록되는지 확인합니다.
  - 아무 출력이 없고 stderr에 quota 패턴이 보이면, 제한된 재시도만 허용한 뒤 빠르게 제한 모드로 전환합니다.
- **레벨 2 — 완료 여부 확인 (60~300초)**
  - 전체 관찰 창은 기존과 동일하게 120초 + 180초(총 300초)입니다.
  - 폴링 백오프는 `10초 → 20초 → 40초 → 40초 …`(최대 40초)로 유지합니다.

성공 조건:

- 아래 중 하나라도 충족하면 성공으로 간주합니다.
  - `json`: Step 2.4에서 정의한 규칙에 따라 파싱 가능한 `response` 필드 확보
  - `text`: 리뷰로 사용할 수 있을 만큼의 비어 있지 않은 텍스트 본문 확보

실패 조건:

1) 명시적인 비-0 exit + 에러 출력이 있고, 동시에 유효한 본문이 없는 경우
2) 300초 관찰에도 본문이 전혀 생성되지 않은 경우
3) 프로세스가 종료되었으나 재사용 가능한 텍스트/JSON이 없는 경우

실패 또는 제한 모드일 때는, 계획 파일의 `외부 리뷰` → `제한 사항`에 다음 정보를 기록합니다.

- 사용한 전략(`json-stdin` / `json-stdin-plan` / `text-stdin-plan`)
- stderr에서 발췌한 핵심 한 줄
- 최종 exit code

#### Step 2.4 — Temporary artifact lifecycle & cleanup (required)

`.cursor/tmp_*` 산출물은 모두 **임시 파일**로 취급하며, 성공/실패와 무관하게 항상 정리합니다.

- 실행 전 정리: 새 외부 리뷰 실행 전에 이전 잔여 `.cursor/tmp_*`를 먼저 삭제합니다.
- 실행 중 생성: 프롬프트 전달/출력 파싱/에러 수집에 필요한 최소 파일만 생성합니다.
- 실행 후 정리(always-run): 결과 파싱과 `외부 리뷰` 기록을 마치면 아래 경우를 포함해 `.cursor/tmp_*`를 삭제합니다.
  - `quota_retry`
  - `headless_timeout`
  - `wrapper_runtime_failure`
  - 폴백 경로(`json-stdin-plan`, `text-stdin-plan`)
- 디버깅 목적으로 tmp 파일을 남기지 않습니다. 대신 진단 정보는 `외부 리뷰 -> 제한 사항`에 구조화해 기록합니다.
  - 전략
  - 핵심 stderr 요약
  - exit code

**Mode detection (critical):**

- **Agent mode (terminal available):** Run Gemini CLI headlessly yourself. Do NOT ask the user to do it manually. Use strategy from Step 2.2.
  - `json-stdin` (기본):
  ```
  printf "%s" "REVIEW_PROMPT\n\n---\nPLAN_CONTENT" | gemini -p - --output-format json > ".cursor/tmp_gemini_review_output.json" 2> ".cursor/tmp_gemini_review_error.txt"
  ```
  - `json-stdin-plan` (fallback, approval-mode 제한):
  ```
  gemini --approval-mode plan -p "" --output-format json < ".cursor/tmp_gemini_review_prompt.txt" > ".cursor/tmp_gemini_review_output.json" 2> ".cursor/tmp_gemini_review_error.txt"
  ```
  - `text-stdin-plan` (최후 수단, 짧은 요약 전용):
  ```
  gemini --approval-mode plan -p "짧은 요약만" --output-format text < ".cursor/tmp_gemini_review_prompt_short.txt" > ".cursor/tmp_gemini_review_output.txt" 2> ".cursor/tmp_gemini_review_error.txt"
  ```
  먼저 계획 파일을 읽어 전체 프롬프트(아래 템플릿 + 계획 전문)를 구성한 후, preflight를 실행하고, 전략을 선택해 커맨드를 실행합니다.
  실행 결과는 json/text 출력 파일과 stderr 파일에서 읽어 파싱하고, 최종 리뷰 본문만 계획 파일의 **「외부 리뷰」** 코드블록에 기록합니다.
- **Plan mode (no terminal):** clearly tell user:
  "Plan 모드에서는 CLI를 실행할 수 없습니다. Agent 모드로 전환하거나, 아래 프롬프트를 터미널에서 직접 실행해 주세요."
  이때 제공하는 예시 커맨드에서도 기본 `--output-format json`을 사용합니다.

**Review prompt template (use as the `-p` value prefix, then append plan file content):**

```
역할: 이 계획 초안의 비판적 검토자. 무조건 동의하지 말 것.

컨텍스트:
- 목표·비목표·가정·추천안은 아래 문서에 있음.
- 긍정 편향을 피하고 싶음. 반례, 누락된 리스크, 대안, "하지 말아야 할 것"을 적극 제시해 달라.

출력 형식:
1) 핵심 이견 (불릿, 최대 7개)
2) 누락/오해 가능성 (짧은 표: 항목 | 우려)
3) 추천하는 수정 방향 (선택지 A/B/C 수준으로)

거절·부분 동의도 환영. 한국어로 답변.

---
아래가 계획 초안입니다:
```

### Step 3 — Reconciliation

After writing Gemini output to the plan file:

1. Fill **「Reconciliation」** table:
   `항목 | 외부 의견 요지 | 결정(채택/불채택/부분) | 이유`
   Every row requires a reason.
2. Rewrite **「수정된 최종 계획 요약」** (5~10 lines) consistent with table.
3. Ask user to review. Offer AskQuestion if decisions require user input.

### Step 4 — Handoff block

Append **Phase C block** at bottom:

```
## 실행 핸드오프 (Phase C)

- 계획 파일: (path)
- 목표: (1~3줄)
- 비목표: (1~3줄)
- 수용 기준: (체크 가능 문장 3~7개)
- 불변/위험: (invariants 있으면)
- 다음 액션: planner 선행 필요 여부
```

### Step 4.5 — Sync original Cursor plan file (always run)

After Handoff block, if pre-existing Cursor plan file exists
(usually `C:/Users/<user>/.cursor/plans/*.plan.md` from same topic):

1. Read original `.plan.md`.
2. Overwrite `overview` and `todos` frontmatter to reflect Reconciliation.
3. Replace body with concise sync block containing:
   - canonical plan file path (`.cursor/docs/plans/execution-plans/drafts/YYYY-MM-DD_topic.md`)
   - 최종 결정 요약 (<=10 lines)
   - 수용 기준
   - 핸드오프 `/cm_run` 커맨드
4. Keep original filename/frontmatter keys intact; only update values.

If no original `.plan.md` exists: skip silently.

Tell the user: "계획이 완성됐습니다. 실행은 /cm_run 승인 후 진행합니다."
Then immediately present:

- `1) 설명만 더 보기`
- `2) 계획 수정`
- `3) 실행 전환 (/cm_run)`

### Invariants (never violate)

- Do not treat Gemini output as automatically correct — always Reconcile.
- Do not delete/simplify `.cursor` agent-asset structures without explicit approval.
- For this repo, do not use `python -c` wrappers as the primary Gemini execution path.
- Do not execute implementation from this command.
- Do not classify headless Gemini runs as failure before the 300s observe window unless explicit fatal error appears.
- Keep retry/fallback execution details delegated to `external-review-runner` skill when available.

---

## 사용자용 (한글)

### 이 커맨드가 하는 일

복잡한 주제를 **문서로 계획 초안**으로 잡고, **Gemini CLI**가 비판적으로 검토한 뒤, **채택/불채택을 표로 조정(Reconciliation)** 하고, `/cm_run`으로 넘길 **핸드오프 블록**까지 자동으로 만들어 줍니다.

### 사용자가 할 일 (4단계)

1. **Plan 모드**에서 주제·지시를 전달한다. 객관식이 뜨면 클릭해 범위를 좁힌다.
2. **`/gemini-assist-plan`** 을 입력한다.
   → **Agent 모드**라면 에이전트가 Gemini CLI를 **직접 실행**하고 결과를 문서에 반영한다.
   → **Plan 모드**라면 에이전트가 실행할 수 없으므로 "Agent 모드로 전환 또는 터미널에서 아래 명령어를 실행해 주세요" 안내를 준다.
3. 생성된 계획 파일을 확인한다. 필요하면 AskQuestion에 답해 Reconciliation을 조정한다.
4. 새 채팅에서 **`/cm_run 계획 파일: .cursor/docs/plans/...md`** 를 입력한다.

### 에이전트가 자동으로 하는 것 (Agent 모드 기준)

- 주제 파악 → 템플릿 복사 → 계획 파일 초안 작성
- `gemini -p - --output-format json` 우선 전략 실행
- 실패 시 `json-stdin-plan` → `text-stdin-plan` 제한 모드 순서로 자동 폴백
- 출력 → 「외부 리뷰」 섹션에 삽입
- Reconciliation 표 채우기 (이유 필수)
- 「수정된 최종 계획 요약」 재작성
- Phase C 핸드오프 블록 추가
- **기존 Cursor 플랜 파일(`.plan.md`)이 있으면 Reconciliation 결과로 동기화** (todos + 최종 결정 반영)

### Reconciliation 원칙

- 외부 의견을 **무조건 반영하지 않는다.** 행마다 이유를 남긴다.
- 불채택된 제안은 실행 단계에서 다시 살아나면 안 된다.
- `3) 실행 전환 (/cm_run)` 선택 전에는 구현/파일 대량 생성을 시작하지 않는다.

### Gemini 지연 응답 처리 규칙

- Gemini CLI 헤드리스 실행은 지연 응답이 있을 수 있으므로, 기본 120초 + 확장 180초(총 300초) 관찰 후 실패를 판정합니다.
- 본문 출력이 확인되면 실패로 단정하지 않고 종료까지 추적합니다.
- 실패 판정 시에는 `외부 리뷰`의 `제한 사항`에 원인을 명시합니다.
- 실행 전후 `.cursor/tmp_*` 임시 파일은 성공/실패와 무관하게 항상 정리합니다.

### 참고 경로

| 항목 | 경로 |
| --- | --- |
| 플레이북 | `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md` |
| 템플릿 | `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md` |
| 체크리스트 | `.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md` |

---

**한 줄 요약**: Plan으로 주제 전달 → `/gemini-assist-plan`(계획/검토까지만 수행) → `계획이 완성됐습니다. 실행은 /cm_run 승인 후 진행합니다.` 안내 후 선택지 확인 → `/cm_run 계획 파일: ...`으로 실행 전환.
