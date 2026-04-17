---
name: orchestrator-skills
description: 오케스트레이터 요청 분석·에이전트 선별·충돌 탐지·멀티 에이전트 조율. 탈부착 번들(단일 호스트 레포를 강제하지 않음).
---

# Orchestrator Skills

## 언어

**내부(에이전트)**: English. **사용자 응답**: Korean.

## 개요

오케스트레이터 핵심: 요청 분석, 에이전트 발견·선택, 분배 계획, 충돌 탐지, 다중 에이전트 조율.

## 스킬

### 1. Analyze User Request

Intent·복잡도·의존성 파악. **최신** 프레임워크 사실이 필요하면 [research-recency-authority.mdc](mdc:.cursor/rules/research-recency-authority.mdc) 준수.

### 2. Discover Available Agents

`.cursor/agents/` 목록을 읽고 각 파일의 역할·트리거를 추출.

### 3–9. 분배·충돌·보고·병렬

- 실행 순서(순차/병렬), 동기화 지점 정의
- `COMPLEX` 또는 `MEDIUM/HIGH` + 독립 작업 2개 이상이면 `기본 순차안` + `권장 병렬안` 함께 제시 (의존도가 높으면 순차만)
- 한국어 사전 보고·확인 정책은 **`/cm_run` 커맨드** 및 `.cursor/agents/orchestrator.md`와 맞출 것

### 10. UI / 스타일 요청

디자인/UI/스타일이 포함되면 **호스트 레포**의 스타일·토큰·린트 규칙을 우선한다. 이 탈부착 번들에는 **고정 `design-token-enforcement` 파일을 포함하지 않음**. 사전 보고에 **`N/A (portable pack)`** 또는 호스트 규칙 요약을 넣는다. 비디자인 작업은 이 게이트로 막지 않는다.

### 11. agentCritic (선택)

UI 완료 후 `agentCritic`을 호출할지는 **호스트 정책·agentCritic 모드 정의**에 따른다. 번들이 특정 ThemeContrastAudit 강제를 하지는 않는다.

## 불변·충돌

라우팅이 `.cursor/AGENTS.md`에 기록된 불변과 충돌하거나 스레드 내 이전 사용자 확정과 충돌하면 **한 문장으로 확인** 후 진행 ([orchestrator.md](mdc:.cursor/agents/orchestrator.md) 정합).

## 품질

- 외부 지식은 [research-recency-authority.mdc](mdc:.cursor/rules/research-recency-authority.mdc) 유지
- 호스트에만 있는 추가 스킬·명령은 **그 레포 문서**를 정본으로 따른다

## 사용자용 요약 (한글)

요청 분석 → 에이전트 매칭 → 순서/병렬 제안 → 한국어 보고. UI는 호스트 스타일 규칙 우선, 번들 단독으로 토큰 파일을 강제하지 않습니다.
