# /gemini-assist-plan — 계획 초안(템플릿) → 외부 리뷰(Gemini 등) → Reconciliation 표로 조정하는 C+D 워크플로

## Internal Instructions (English)

This command drives a **planning workflow** (not implementation). Follow the steps below in order.

### No-Execution Guard (critical)

- This command is strictly for **plan generation/review/reconciliation**.
- Do NOT perform implementation, scaffolding, or bulk file creation from this command.
- If the user asks for explanation/questions/review only, do **least action** (explain only, no edits).
- After Step 4.5, always stop at the execution gate and present fixed choices:
  - `1) 설명만 더 보기`
  - `2) 계획 수정`
  - `3) 실행 전환 (/cm_run)`
- Before user selects `3)`, never enter execution flow.

### Step 1 — Draft

- If the user already has a plan file ready: skip to Step 2 and tell them so.
- Otherwise: run scope collection with `hybrid_followup`.
  1) AskQuestion is multiple-choice in this step. Include the last option `기타(직접 입력)`.
  2) If the user picks `기타(직접 입력)`, immediately request a free-text follow-up.
  3) If the free-text follow-up is empty, trigger a soft block: show a short warning and re-ask the same question before proceeding.
  4) Do not model this as an embedded "bottom free-text" field in the same AskQuestion form.
- After valid scope collection, copy `_TEMPLATE_gemini_assist_plan.md` to a new file (`.cursor/docs/plans/YYYY-MM-DD_topic.md`), fill Background / Non-goals / Assumptions / Options / Recommendation / Risks. Leave **「외부 리뷰」** empty for now.

### Step 2 — External review via Gemini CLI

#### Step 2.1 — Preflight (always required)

Before running Gemini CLI, detect risk patterns:

- `long_prompt_inline`: prompt body is too long for direct `-p` safety.
- `missing_toolchain`: helper command/tool mismatch by shell or environment.
- `quota_retry`: quota/rate-limit errors are likely or detected.
- `headless_timeout`: previous or current headless execution timeout risk.
- `wrapper_runtime_failure`: local wrapper runtime unavailable (example: `python -c` launcher failure).

Map each pattern using `detect → warn → fallback`:

- `long_prompt_inline` → warn and switch to `stdin-pipe`.
- `missing_toolchain` → warn and use minimal fallback command template.
- `quota_retry` → warn, retry with bounded timeout/backoff, then downgrade output scope.
- `headless_timeout` → warn, shorten payload or split, then retry once.
- `wrapper_runtime_failure` → warn and switch to shell-native stdin-file execution (no runtime wrapper).

#### Step 2.2 — Execute strategy

Select one strategy:

- `direct`: only allowed for short prompt inputs.
- `stdin-pipe`: default for long body input and preferred safety path.

Fallback chain is mandatory:

1. `direct` failure → retry with `stdin-pipe`
2. `stdin-pipe` failure → produce short review summary + explicit limitation notice

**Mode detection (critical):**

- **Agent mode (terminal available):** Run Gemini CLI headlessly yourself. Do NOT ask the user to do it manually. Use strategy from Step 2.2.
  - `direct` (short prompt only):
  ```
  gemini -p "REVIEW_PROMPT\n\n---\nPLAN_CONTENT" --output-format text
  ```
  - `stdin-pipe` (default for long prompt):
  ```
  printf "%s" "REVIEW_PROMPT\n\n---\nPLAN_CONTENT" | gemini -p - --output-format text
  ```
  - `stdin-file` (repo-safe fallback; recommended on wrapper/runtime instability):
  ```
  printf "%s" "REVIEW_PROMPT\n\n---\nPLAN_CONTENT" > ".cursor/tmp_gemini_review_prompt.txt"
  gemini --approval-mode plan -p "" --output-format text < ".cursor/tmp_gemini_review_prompt.txt"
  ```
  Read the plan file content first, build the full prompt (review prompt template below + plan file full text), run preflight, choose strategy, execute command, capture stdout, write the output into the **「외부 리뷰」** code block in the plan file.
- **Plan mode (no terminal):** Tell the user clearly: "Plan 모드에서는 CLI를 실행할 수 없습니다. Agent 모드로 전환하거나, 아래 프롬프트를 터미널에서 직접 실행해 주세요." Then provide the ready-to-paste CLI command.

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

1. Fill the **「Reconciliation」** table: `항목 | 외부 의견 요지 | 결정(채택/불채택/부분) | 이유`. Every row needs a reason.
2. Rewrite **「수정된 최종 계획 요약」** (5–10 lines) to match the table. No contradictions.
3. Ask the user to review. Offer AskQuestion if any decision needs their input.

### Step 4 — Handoff block

After Reconciliation, append a **Phase C block** at the bottom of the plan file:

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

**After writing the Handoff block**, check if there was a **pre-existing Cursor plan file** (typically at `C:/Users/<user>/.cursor/plans/*.plan.md`) that originated this topic. If one exists (user may have mentioned it earlier in the conversation, or it was used as source material):

1. Read the original `.plan.md` file.
2. Overwrite its `overview` field and `todos` frontmatter to reflect the Reconciliation decisions.
3. Replace the body content with a concise sync block containing:
   - Reference link to the canonical plan file (`.cursor/docs/plans/YYYY-MM-DD_topic.md`)
   - 최종 결정 요약 (reconciliation outcome, 10 lines max)
   - 수용 기준 (acceptance criteria)
   - 핸드오프 `/cm_run` 커맨드
4. Keep the original filename and YAML frontmatter keys intact; only update values.

**If no original plan file exists:** skip this step silently.

**Why:** The Cursor plan file (`*.plan.md`) is used by the Cursor UI for todo tracking. Keeping it in sync with the Reconciliation outcome prevents stale guidance from surfacing in future sessions.

Tell the user: "계획이 완성됐습니다. 실행은 /cm_run 승인 후 진행합니다."
Then immediately present:

- `1) 설명만 더 보기`
- `2) 계획 수정`
- `3) 실행 전환 (/cm_run)`

### Invariants (never violate)

- Do not treat Gemini output as automatically correct—always Reconcile.
- Do not delete or simplify `.cursor` agent-asset structures unless user explicitly confirms.
- For this repo, do not use `python -c` wrappers as the primary Gemini execution path.

**Template path:** `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md`

**Full operational flow:** `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md`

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
- `gemini -p "검토 프롬프트 + 계획 전문" --output-format text` 실행
- 긴 입력/환경 불안정 시 `stdin-file` 안전 경로(`--approval-mode plan`)로 자동 폴백
- 출력 → 「외부 리뷰」 섹션에 삽입
- Reconciliation 표 채우기 (이유 필수)
- 「수정된 최종 계획 요약」 재작성
- Phase C 핸드오프 블록 추가
- **기존 Cursor 플랜 파일(`.plan.md`)이 있으면 Reconciliation 결과로 동기화** (todos + 최종 결정 반영)

### Reconciliation 원칙

- 외부 의견을 **무조건 반영하지 않는다.** 행마다 이유를 남긴다.
- 불채택된 제안은 실행 단계에서 다시 살아나면 안 된다.
- `3) 실행 전환 (/cm_run)` 선택 전에는 구현/파일 대량 생성을 시작하지 않는다.

### Gemini 실행 안정화 규칙

- 이 저장소에서는 Gemini 실행에 `python -c` 래퍼를 기본 경로로 쓰지 않습니다.
- 기본 경로는 셸 네이티브 `stdin` 전달이며, 실패 시 `stdin-file` 경로로 즉시 전환합니다.
- 타임아웃은 120초 1차, 필요 시 180초 1회 재시도 후 제한 모드(`제한`)로 종료합니다.

### 참고 경로

| 항목                       | 경로                                                                             |
| -------------------------- | -------------------------------------------------------------------------------- |
| 최적 운영 절차 (Phase A~D) | `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md`                     |
| 템플릿                     | `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md` |
| 작업 체크리스트 (선택)     | `.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md`                         |

---

**한 줄 요약**: Plan으로 주제 전달 → `/gemini-assist-plan`(계획/검토까지만 수행) → `계획이 완성됐습니다. 실행은 /cm_run 승인 후 진행합니다.` 안내 후 선택지 확인 → `/cm_run 계획 파일: ...`으로 실행 전환.  
전체 흐름: [PLAYBOOK.md](.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md)
