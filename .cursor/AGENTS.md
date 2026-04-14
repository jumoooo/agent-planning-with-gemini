# AGENTS.md

이 저장소는 공유용 **minimal agent pack**입니다.

## 범위

- 목적: `/gemini-assist-plan` + `/cm_run` 워크플로를 다른 프로젝트에 이식 가능하게 제공
- 비목적: 앱 런타임 개발/빌드/배포

## 단일 정본 원칙

- 운영 자산은 `.cursor/`에만 둡니다.
- 문서/룰/커맨드 참조는 상대 경로(`.cursor/...`)만 사용합니다.
- 외부 프로젝트 절대 경로를 지시문에 넣지 않습니다.

## 현재 유지 자산

- 명령
  - `.cursor/commands/cm_run.md`
  - `.cursor/commands/gemini-assist-plan.md`
- 에이전트
  - `.cursor/agents/orchestrator.md`
  - `.cursor/agents/planner.md`
  - `.cursor/agents/feature.md`
  - `.cursor/agents/ui.md`
  - `.cursor/agents/api.md`
  - `.cursor/agents/test.md`
  - `.cursor/agents/commit.md`
  - `.cursor/agents/agentCritic.md`
- 스킬
  - `.cursor/skills/orchestrator-skills/SKILL.md`
- 룰
  - `.cursor/rules/orchestrator.mdc`
  - `.cursor/rules/design-token-enforcement.mdc`
  - `.cursor/rules/research-recency-authority.mdc`
  - `.cursor/rules/gemini-cli-safety.mdc`
- 워크플로 문서
  - `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md`
  - `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md`
  - `.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md`

## 운영 규칙

- 계획 검토 단계는 `/gemini-assist-plan`만 사용합니다.
- 실행 단계는 `/cm_run`으로만 진입합니다.
- 공유 패키지는 최소 유지 원칙을 따르며, 추가 자산은 필요할 때만 확장합니다.
