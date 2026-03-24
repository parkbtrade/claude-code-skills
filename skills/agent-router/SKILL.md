---
name: agent-router
description: >
  키워드 기반 전문 에이전트/스킬 자동 라우팅.
  TRIGGER: 사용자 요청이 특정 도메인에 해당하지만 직접 스킬을 호출하지 않았을 때.
allowed_tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Agent
---

# 에이전트 라우터

사용자 요청을 분석하여 최적의 전문 에이전트/스킬에게 라우팅한다.

**한국어로 진행한다.**

## 안티 재귀 가드

**서브에이전트 내에서 호출된 경우 라우팅을 건너뛴다.**
- 현재 컨텍스트가 이미 서브에이전트인 경우 → 직접 작업 수행
- 사용자가 명시적으로 특정 에이전트를 지정한 경우 → 해당 에이전트로 직접 라우팅

## 라우팅 테이블

| 키워드 | 대상 | 설명 |
|--------|------|------|
| 코드 리뷰, 리뷰, review, audit | **code-review** 스킬 (--audit/--review/--bugs) | 코드 품질, 보안, 버그 |
| 버그, bug, 에러 찾아 | **code-review --bugs** 스킬 | 버그 헌팅 |
| 보안, security, OWASP | **code-review --audit** 스킬 | 보안 집중 감사 |
| 테스트, test, tdd | **tester** 에이전트 | 테스트 작성 및 실행 |
| 문서, docs, document | **documenter** 에이전트 | 문서화 작업 |
| 모니터, 상태, status, health, 헬스 | **health** 스킬 (--quick/--full) | 시스템 상태 점검 |
| 일일 점검, daily, 아침 점검 | **health --full** 스킬 | 종합 점검 + 텔레그램 |
| 트레이딩, 매매, trade, PnL | **pnl-analyzer** 스킬 | 트레이딩 분석 |
| 전략, strategy | **strategy-architect** 스킬 | 전략 개발 및 설계 |
| 백테스트, backtest | **backtest** 스킬 | 전략 검증 |
| 콘텐츠, 글쓰기, content | **content-generator** 스킬 | 콘텐츠 작성 |
| 블로그, velog | **velog-writer** 스킬 | 기술 블로그 |
| 유튜브, youtube, 대본 | **youtube-script** 스킬 | 유튜브 대본 |
| 인스타, instagram | **insta-content** 스킬 | 인스타 콘텐츠 |
| 봇 운영, deploy, 배포 | **deploy-pipeline** 스킬 | 배포 파이프라인 |
| 결정, decide, 선택, A vs B | **decide** 스킬 | 의사결정 지원 |
| 체크포인트, checkpoint, 저장 | **checkpoint** 스킬 | 상태 저장/복원 |
| 컨텍스트 리셋, context reset | **checkpoint --reset** 스킬 | 컨텍스트 리셋 |
| 스킬 만들어, skill create | **skill-craft** 스킬 | 스킬 생성/수정 |
| 플랜, plan, 설계 | **Plan** subagent_type | 설계 및 계획 수립 |

## 라우팅 절차

1. 사용자 메시지에서 키워드를 추출한다
2. 라우팅 테이블에서 매칭되는 대상을 찾는다
3. 매칭된 대상에 사용자의 원본 요청을 전달한다
4. 매칭되지 않으면 사용 가능한 스킬 목록을 안내한다

## 매칭 실패 시 안내

```
사용 가능한 스킬/에이전트:
- 코드: /code-review (--audit/--review/--bugs), /risk-audit
- 테스트: tester 에이전트
- 문서: documenter 에이전트
- 모니터링: /health (--quick/--full), /emergency
- 트레이딩: /pnl-analyzer, /backtest, /scalper, /signal-report
- 전략: /strategy-architect, /strategy-change
- 콘텐츠: /content-generator, /velog-writer, /youtube-script, /insta-content
- 리포트: /client-report, /market-briefing
- 배포: /deploy-pipeline, /vps-manage
- 워크플로우: /decide, /checkpoint, /skill-craft, /work-prep
- 분석: /problem-definer, /needs-analyzer, /process-mapper
- 설계: Plan mode, /context-architect
```
