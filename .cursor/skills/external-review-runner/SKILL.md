---
name: external-review-runner
description: Runs external review (Gemini CLI) with structured fallback and normalized limitations output for /gemini-assist-plan.
---

# external-review-runner

## 목적

`/gemini-assist-plan`의 외부 리뷰 실행을 전담한다.
이 스킬은 계획 실행을 하지 않으며, 리뷰 본문/제한사항을 안전하게 정규화한다.

## 입력 계약

- `plan_file_path` (required)
- `review_prompt_template` (required)
- `mode` (`agent|plan`, required)
- `strategy_hint` (`json-stdin|json-stdin-plan|text-stdin-plan`, default: `json-stdin`)

## 출력 계약

- `review_body`: string
- `strategy_used`: `json-stdin|json-stdin-plan|text-stdin-plan`
- `limitations`:
  - `stderr_summary`: string
  - `exit_code`: number
  - `retry_log`: string[]
- `evidence`: `{ command, exit_code, summary }[]`

## 오류 코드

- `INVALID_INPUT`: 필수 입력 누락, 경로/모드 형식 불일치
- `BLOCKED`: 도구체인/실행 환경 미충족
- `CONFLICT`: 전략 충돌(예: 강제 모드와 실행 모드 불일치)
- `FAIL`: 실행/파싱 실패 또는 본문 미확보

## 실행 절차

1. 입력 스키마와 계획 파일 접근 가능 여부를 검증한다.
2. preflight에서 quota/timeout/toolchain 패턴을 탐지한다.
3. 기본 전략 `json-stdin`으로 실행한다.
4. 실패 시 `json-stdin-plan` 1회 재시도한다.
5. 재실패 시 `text-stdin-plan` 제한 요약으로 다운그레이드한다.
6. 결과를 리뷰 본문/제한사항/증빙으로 정규화한다.

## fallback 규칙

- `quota_retry` 또는 `headless_timeout`이면 `json-stdin-plan`으로 1회 재시도
- 재실패 시 `text-stdin-plan`으로 제한 요약 시도
- fallback 재시도는 최대 1회
- 최종 실패 시 `summary`에 원인 분류(예: `quota`, `timeout`, `parse-failure`, `toolchain-missing`)를 반드시 포함
