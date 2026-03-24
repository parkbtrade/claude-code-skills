# 스킬 작성 가이드 (Authoring Guide)

## 스킬 = SOP 폴더

스킬은 단일 파일이 아니라 **폴더**다.

```
~/.claude/skills/{skill-name}/
  SKILL.md              # 메인 지시사항 (필수)
  references/           # 참고 자료 (선택)
    example.md
    schema.json
```

SKILL.md가 진입점이고, references/에 긴 참고 자료를 분리한다.

## Frontmatter 규칙

```yaml
---
name: my-skill
description: >
  한 줄 설명. Use when... 패턴으로 트리거 조건을 기술한다.
  최대 1024자.
---
```

- **name**: kebab-case, 짧고 명확하게
- **description**: 트리거 조건 중심. 워크플로우 요약 금지.
- Frontmatter에는 name과 description만 필수. 나머지(effort, model 등)는 선택.

## Description 작성법: CSO (Claude Search Optimization)

Description은 Claude가 스킬을 찾는 검색 키워드 역할을 한다.

### 원칙
1. **"Use when..." 패턴**: 언제 이 스킬을 사용하는지 명시
2. **트리거 조건만**: 실행 절차는 Body에 작성
3. **키워드 커버리지**: 사용자가 입력할 수 있는 다양한 표현을 포함
4. **증상 기반**: "X를 하고 싶을 때" 보다 "X가 필요할 때, Y라고 말할 때"
5. **한국어 + 영어**: 양쪽 키워드 모두 포함

### 좋은 예
```
description: >
  코드 리뷰를 수행한다. Use when 사용자가 "리뷰", "review",
  "코드 봐줘", "PR 확인" 등을 요청할 때.
```

### 나쁜 예
```
description: >
  파일을 읽고 분석하여 코드 품질을 평가하고 개선점을 제안하는
  워크플로우를 실행합니다.  # ← 절차 설명, 키워드 부족
```

## Body 작성법: Point, Don't Dump

### 토큰 효율 원칙
- **짧게**: 50~100줄 이내 권장
- **지시형**: "~한다", "~하라" (설명형 X)
- **구조화**: 번호 매기기, 테이블, 체크리스트 활용
- **참조 분리**: 긴 예시, 스키마, 가이드는 references/로 분리

### Body 필수 섹션
1. 언어 선언 (예: "한국어로 진행한다")
2. 모드/명령어 판별 (있는 경우)
3. 단계별 지시사항
4. 규칙/제약조건
5. 사용 예시
6. 완료 조건 (Completion Status Protocol)

## Anti-patterns

| Anti-pattern | 문제 | 해결 |
|-------------|------|------|
| Narrative 스타일 | 토큰 낭비, 모호함 | 지시형으로 전환 |
| Multi-language body | 혼란 | 하나의 언어로 통일 |
| Code in flowcharts | 파싱 어려움 | 단계 번호로 대체 |
| 거대 단일 파일 | 컨텍스트 오버로드 | references/ 분리 |
| 모호한 완료 조건 | 스킬 종료 불명확 | Status Protocol 명시 |

## TDD 매핑 테이블

| TDD 단계 | 스킬 작성 단계 | 산출물 |
|----------|---------------|--------|
| RED | 압력 시나리오 설계 + baseline 기록 | 시나리오 3개 + baseline |
| GREEN | 최소 SKILL.md 작성 | SKILL.md (동작하는 최소 버전) |
| REFACTOR | 루프홀 발견 + 보강 + 재테스트 | SKILL.md (최종 버전) |

### RED: 압력 시나리오 설계
- 일반 사용: 가장 흔한 사용 케이스
- 엣지 케이스: 모호한 입력, 경계 조건
- 실패 케이스: 잘못된 입력, 누락된 데이터

### GREEN: 최소 스킬 작성
- 압력 시나리오를 통과하는 최소한의 지시사항
- 완벽하지 않아도 됨, 동작만 하면 OK

### REFACTOR: 보강
- RED 시나리오 재테스트
- 빠져나갈 수 있는 경로(루프홀) 차단
- 토큰 최적화 (불필요한 설명 제거)

## Skill Creation Checklist

스킬 생성 시 아래 항목을 확인한다:

- [ ] name이 kebab-case인가?
- [ ] description이 1024자 이내인가?
- [ ] description에 "Use when..." 또는 트리거 키워드가 있는가?
- [ ] 한국어 + 영어 키워드가 모두 포함되었는가?
- [ ] Body가 100줄 이내인가? (초과 시 references/ 분리)
- [ ] 완료 조건(Completion Status Protocol)이 명시되었는가?
- [ ] RED/GREEN/REFACTOR 3단계를 거쳤는가?
- [ ] 기존 스킬과 중복되지 않는가?
- [ ] .env/시크릿 관련 안전장치가 있는가?

## 합리화 테이블 (Rationalization Guard)

스킬을 만들기 전에 이 테이블로 자기 검증한다:

| 질문 | YES면 | NO면 |
|------|-------|------|
| 이 작업이 3회 이상 반복되었는가? | 스킬 만들기 정당화됨 | 아직 이르다, 기다려라 |
| 기존 스킬로 80%+ 해결 가능한가? | 기존 스킬 UPDATE | 새 스킬 CREATE |
| 사용자가 명시적으로 요청했는가? | 즉시 진행 | 제안만 하고 확인 대기 |
| 스킬 없이 할 때 실수 확률이 높은가? | 스킬이 안전장치 역할 | 편의성 스킬 (우선순위 낮음) |
| 10분 안에 만들 수 있는가? | 바로 만들어라 | 계획 먼저 세워라 |
