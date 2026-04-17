# AGENTS.md

이 저장소는 **탈부착 가능한** `.cursor` 번들입니다. 특정 단일 앱·모노레포를 전제로 하지 않으며, **호스트 레포**에 복사해 `/gemini-assist-plan` + `/cm_run` 워크플로를 쓰는 것을 목표로 합니다.

## 범위

- 목적: 위 두 슬래시 커맨드와 동일 **사용자 체감**(계획 → 검토·조정 → 실행 핸드오프)을 다른 프로젝트에 이식 가능하게 제공
- 비목적: 앱 런타임·CI·특정 프레임워크 배포 스택을 이 번들에 고정하는 것

## 단일 정본 원칙

- 운영 자산은 `.cursor/`에 둔다.
- 문서·룰·커맨드 참조는 상대 경로(`.cursor/...`)만 쓴다.
- 호스트에만 있는 규칙(디자인 토큰 등)은 **호스트의 `.cursor/rules`** 를 정본으로 삼는다.

## 현재 유지 자산

- 명령
  - `.cursor/commands/gemini-assist-plan.md`
  - `.cursor/commands/cm_run.md`
- 에이전트
  - `.cursor/agents/orchestrator.md`
  - `.cursor/agents/planner.md`
  - `.cursor/agents/feature.md`
  - `.cursor/agents/ui.md`
  - `.cursor/agents/api.md`
  - `.cursor/agents/test.md`
  - `.cursor/agents/tdd.md`
  - `.cursor/agents/commit.md`
  - `.cursor/agents/agentCritic.md`
- 스킬
  - `.cursor/skills/orchestrator-skills/SKILL.md`
  - `.cursor/skills/external-review-runner/SKILL.md`
- 룰
  - `.cursor/rules/orchestrator.mdc`
  - `.cursor/rules/agent-handoff.mdc`
  - `.cursor/rules/research-recency-authority.mdc`
  - `.cursor/rules/gemini-cli-safety.mdc`
- 계획 경로(권장)
  - `.cursor/docs/plans/execution-plans/drafts/` — 새 초안
  - `.cursor/docs/plans/execution-plans/live/` — 운영/태그용(선택)
- 워크플로 문서
  - `.cursor/docs/plans/gemini-assist-plan-workflow/PLAYBOOK.md`
  - `.cursor/docs/plans/gemini-assist-plan-workflow/_TEMPLATE_gemini_assist_plan.md`
  - `.cursor/docs/plans/gemini-assist-plan-workflow/TODO.md` (이력·체크리스트 성격; 경로 정본은 PLAYBOOK/커맨드)

## 운영 규칙

- 계획 검토 단계는 `/gemini-assist-plan`만 사용한다.
- 실행 단계는 `/cm_run`으로만 진입한다.
- **디자인 토큰**: 이 번들은 고정 토큰 규칙 파일을 포함하지 않는다. UI가 필요하면 호스트에 `.cursor/rules` 등으로 추가한다.
