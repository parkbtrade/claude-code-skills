---
name: skill-craft
description: >
  스킬 생성, 수정, 패턴 감지 자동화를 수행한다.
  TRIGGER: 사용자가 "스킬 만들어", "skill", "스킬 수정", "패턴 감지",
  "반복 작업 자동화", "스킬 팩토리" 등을 요청할 때.
  MODE: --create(수동생성), --detect(패턴감지자동생성)
effort: high
allowed_tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
model: opus
---

# skill-craft 스킬

한국어로 진행한다.
스킬 작성 가이드: `references/authoring-guide.md` 를 반드시 참조한다.

## 모드 판별

- `--create` 또는 "스킬 만들어", "스킬 생성" → **수동 생성 모드**
- `--detect` 또는 "패턴 감지", "반복 작업", "자동 생성" → **패턴 감지 모드**
- 모드 미지정 시 사용자에게 묻는다.

## --create 모드: 수동 스킬 생성 (TDD 방식)

### RED 단계: Baseline 테스트
1. 사용자에게 스킬의 목적/트리거/기대 결과를 확인한다.
2. 압력 시나리오 3개를 설계한다:
   - 일반 사용 케이스
   - 엣지 케이스 (모호한 입력)
   - 실패 케이스 (잘못된 입력)
3. 스킬 없이 각 시나리오를 시뮬레이션하여 baseline 기록한다.

### GREEN 단계: 최소 스킬 작성
1. `references/authoring-guide.md`의 구조를 따른다.
2. 디렉토리 생성: `~/.claude/skills/{skill-name}/`
3. SKILL.md 작성:
   - Frontmatter: name + description (1024자 이내)
   - Description: "Use when..." 패턴, 트리거 조건 중심
   - Body: 단계별 지시사항, 규칙, 완료 조건
4. 필요 시 references/ 폴더에 참고 자료 추가

### REFACTOR 단계: 보강
1. RED 단계의 시나리오로 재테스트한다.
2. 루프홀(빠져나갈 수 있는 경로)을 발견하면 보강한다.
3. 토큰 효율성 검토: 불필요한 설명 제거, "Point, Don't Dump" 원칙 적용
4. CSO(Claude Search Optimization) 검토: 키워드 커버리지, 한국어+영어 트리거

## --detect 모드: 패턴 감지 자동 생성

### 1단계: 세션 분석
1. 최근 git history 분석 (최근 7일 또는 50커밋):
   ```
   git log --oneline --since="7 days ago" -50
   ```
2. work-log 또는 CURRENT_STATE.md에서 작업 패턴 추출
3. 자주 사용된 명령어/파일 패턴 수집

### 2단계: 반복 패턴 감지
다음 기준으로 패턴을 감지한다:
- **같은 파일 3회+ 편집**: 해당 파일 관련 스킬 후보
- **같은 명령어 5회+ 실행**: 해당 명령어 자동화 스킬 후보
- **유사 시퀀스 3회+ 반복**: 워크플로우 스킬 후보

감지 결과를 테이블로 출력:
| # | 패턴 | 빈도 | 스킬 후보명 | 예상 절감 |
|---|------|------|------------|----------|

### 3단계: 기존 스킬 유사도 체크
`~/.claude/skills/` 내 기존 스킬과 비교:
- **80%+ 유사**: SKIP (이미 존재) 또는 UPDATE (기존 스킬 보강)
- **50-79% 유사**: MERGE 제안 (기존 스킬에 기능 추가)
- **50% 미만**: CREATE (새 스킬 생성)

### 4단계: 사용자 확인 후 생성
1. 감지된 패턴과 제안을 사용자에게 보여준다.
2. 사용자가 승인한 항목만 --create 모드의 GREEN 단계로 진행한다.
3. 한 번에 최대 3개까지 생성한다.

## 공통 규칙
- **사용자 확인 없이 스킬 생성 절대 금지**
- **기존 스킬 덮어쓰기 금지** (UPDATE는 Edit으로 수정, MERGE는 확인 후 진행)
- 스킬 이름은 kebab-case (예: `my-skill`)
- 모든 스킬에 완료 조건(Completion Status Protocol) 포함
- SKILL.md는 가능한 간결하게 (토큰 효율)
- references/에 긴 참고자료를 분리한다

## 사용 예시
- `/skill-craft --create` → "어떤 스킬을 만들까요?" 대화 시작
- `/skill-craft --detect` → 세션 분석 후 패턴 보고
- `/skill-craft --create deploy-helper` → 특정 이름으로 스킬 생성 시작

## 완료 조건
- --create: SKILL.md 작성 + RED/GREEN/REFACTOR 3단계 완료
- --detect: 패턴 분석 + 사용자 확인 + 승인된 스킬 생성

```
Status: DONE
Details: 스킬 생성/패턴 감지 완료
```
