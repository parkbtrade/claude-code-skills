---
name: session-learner
description: >
  세션 학습을 수행한다.
  TRIGGER: 사용자가 "세션 정리", "오늘 뭐했지", "session learn", "학습 정리" 등을 요청할 때.
---

# 세션 학습 캡처 (Session-Wrap Level)

## 개요
세션 종료 시 컨텍스트를 수집하고, 4개 병렬 서브에이전트로 분석한 뒤, 종합 보고서를 생성하여 사용자 선택에 따라 메모리/문서/TODO를 업데이트한다.

## 참조 경로
- 메모리 인덱스: `~/.claude/memory/MEMORY.md`
- 메모리 파일: `~/.claude/memory/` 디렉토리
- TODO 파일: `~/.claude/memory/project_todo.md`
- 학습 파일: `~/.claude/memory/feedback_session_learnings.md`
- 프로젝트 디렉토리: 사용자의 프로젝트 디렉토리 목록 (환경에 맞게 설정)

## 옵션
- `--dry-run`: 분석만 수행하고 파일 수정 없이 보고서만 출력

---

## Phase 0: 컨텍스트 수집

3개의 정보를 **병렬로** 수집한다.

### 0-1. Git 변경사항 수집
각 프로젝트 디렉토리에서 Bash로 실행:
```bash
for dir in ~/your-project ~/your-project-2 ~/your-project-3; do  # 사용자 프로젝트 디렉토리에 맞게 수정
  if [ -d "$dir/.git" ]; then
    echo "=== $(basename $dir) ==="
    cd "$dir"
    git log --since="today 00:00" --oneline 2>/dev/null
    git diff --stat 2>/dev/null
    git diff --cached --stat 2>/dev/null
    echo ""
  fi
done
```

### 0-2. 현재 TODO 상태
Read로 `~/.claude/memory/project_todo.md` 확인

### 0-3. 기존 메모리 파일 확인
```bash
ls ~/.claude/memory/
```

위 3개를 **동시에 실행**하여 컨텍스트를 확보한다.

---

## Phase 1: 4개 병렬 서브에이전트 실행

Phase 0에서 수집한 컨텍스트를 입력으로, **TaskCreate를 4개 동시에** 호출한다.
각 태스크는 `model: "haiku"` (빠르고 저렴)를 사용한다.

### Agent 1: doc-updater
```
TaskCreate:
  description: |
    [doc-updater] 아래 세션 변경사항을 보고, CLAUDE.md와 MEMORY.md에 업데이트가 필요한 항목을 분석하라.

    ## 변경사항
    {Phase 0에서 수집한 git diff --stat 결과}

    ## 현재 MEMORY.md 인덱스
    {MEMORY.md 내용}

    ## 분석 기준
    1. 새 프로젝트가 생겼으면 → MEMORY.md에 인덱스 항목 추가 필요
    2. 기존 프로젝트 구조가 변경됐으면 → 해당 project_*.md 업데이트 필요
    3. 새 인프라 설정(supervisor, cron, nginx 등)이 추가됐으면 → reference_*.md 업데이트 필요
    4. CLAUDE.md의 프로젝트 구조/컨벤션이 바뀌었으면 → CLAUDE.md 업데이트 필요

    ## 출력 형식
    ### 업데이트 필요 항목
    - [ ] {파일경로}: {무엇을 추가/수정해야 하는지}

    ### 업데이트 불필요 시
    "업데이트 필요 없음"
```

### Agent 2: automation-scout
```
TaskCreate:
  description: |
    [automation-scout] 아래 세션 작업 내용에서 반복 패턴을 감지하고 자동화 기회를 제안하라.

    ## 변경사항
    {Phase 0에서 수집한 git diff --stat 결과}

    ## 분석 기준
    1. 수동으로 반복 실행하는 명령어 → 스킬 또는 훅으로 자동화
    2. 매번 같은 패턴의 코드 작성 → 템플릿/보일러플레이트 생성
    3. 주기적으로 해야 하는 작업 → cron 또는 supervisor 등록
    4. 에러 패턴이 반복 → pre-commit 훅 또는 린트 규칙 추가
    5. 배포 과정의 수동 단계 → 자동화 스크립트

    ## 출력 형식
    각 제안마다:
    - **패턴**: {감지된 반복 패턴}
    - **제안**: {자동화 방법}
    - **구현 난이도**: 낮음/중간/높음
    - **효과**: {시간 절약 추정}

    제안이 없으면 "자동화 기회 없음"
```

### Agent 3: learning-extractor
```
TaskCreate:
  description: |
    [learning-extractor] 아래 세션 작업 내용에서 학습사항을 추출하라.

    ## 변경사항
    {Phase 0에서 수집한 git diff --stat 결과 + 주요 diff 내용}

    ## 추출 카테고리

    ### 코드 패턴
    - 새로 발견한 API 사용법 (ccxt, telegram-bot, SQLAlchemy 등)
    - 라이브러리 팁 (버전 호환, 숨은 기능, 주의사항)
    - 디자인 패턴 적용
    - 디버깅 테크닉

    ### 시스템 인사이트
    - 아키텍처 결정과 이유
    - 성능 병목 발견 및 해결
    - 인프라 설정 (supervisord, nginx, cron)
    - 서비스 간 연동 포인트

    ### 트레이딩 인사이트
    - 전략 관련 발견
    - 리스크 관리 개선
    - 거래소 API 특이사항
    - 백테스트 결과 해석

    ### 실수에서 배운 것
    - 에러 원인과 해결 방법
    - 다음에 주의할 점

    ## 출력 형식
    각 카테고리별로:
    - **{학습사항 제목}**: {구체적 설명 1-2문장}
```

### Agent 4: followup-suggester
```
TaskCreate:
  description: |
    [followup-suggester] 아래 세션 작업과 TODO 상태를 보고, 다음 세션에서 할 일을 정리하라.

    ## 변경사항
    {Phase 0에서 수집한 git diff --stat 결과}

    ## 현재 TODO
    {project_todo.md 내용}

    ## 분석 기준
    1. 이번 세션에서 완료된 TODO 항목 → 체크 표시
    2. 코드에서 TODO/FIXME/HACK 주석 발견 → 항목 추가
    3. 반쯤 구현된 기능 → 완료 필요 항목
    4. 테스트 없는 새 코드 → 테스트 작성 필요
    5. 성능/보안 개선 기회 → 개선 항목
    6. 사용자가 언급한 향후 계획 → 계획 항목

    ## 출력 형식
    ### 완료된 항목 (체크 처리)
    - [x] {완료된 TODO}

    ### 새로 추가할 항목
    - [ ] {할 일} — {배경/이유} [우선순위: P0/P1/P2]

    ### 다음 세션 추천 작업 (상위 3개)
    1. {작업}: {이유}
    2. {작업}: {이유}
    3. {작업}: {이유}
```

---

## Phase 2: 결과 종합

4개 서브에이전트 결과가 모두 돌아오면 (TaskGet으로 확인), 아래 형식의 보고서를 생성한다.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  세션 정리 보고서 ({YYYY-MM-DD})
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### 변경 요약
프로젝트: {변경된 프로젝트 목록}
변경 파일: {N}개
커밋: {N}건

{git diff --stat 요약}

### 학습 사항 (learning-extractor)
코드 패턴: {N}건
- {패턴}: {설명}

시스템 인사이트: {N}건
- {인사이트}: {설명}

트레이딩 인사이트: {N}건
- {인사이트}: {설명}

실수에서 배운 것: {N}건
- {교훈}: {설명}

### 문서 업데이트 (doc-updater)
{업데이트 필요 항목 목록 또는 "업데이트 불필요"}

### 자동화 기회 (automation-scout)
{자동화 제안 목록 또는 "자동화 기회 없음"}

### 다음 할 일 (followup-suggester)
완료 체크: {N}건
신규 추가: {N}건

다음 세션 추천:
1. {작업}
2. {작업}
3. {작업}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

`--dry-run` 옵션인 경우 여기서 종료한다.

---

## Phase 3: 사용자 선택 및 실행

보고서 출력 후 사용자에게 선택지를 제공한다:

```
실행할 항목을 선택하세요:
[1] 메모리에 학습사항 저장 (project_session_{YYYYMMDD}.md + feedback_session_learnings.md)
[2] 문서 업데이트 실행 (CLAUDE.md, MEMORY.md 등)
[3] TODO에 후속작업 추가 (project_todo.md)
[4] 전부 실행 (1+2+3)
[5] 건너뛰기
```

### [1] 메모리에 학습사항 저장

#### 세션 메모리 파일 생성
파일명: `~/.claude/memory/project_session_{YYYYMMDD}.md`

```markdown
# {YYYY-MM-DD} 세션

## 작업 요약
- {변경 파일 수}개 파일 수정
- {주요 작업 1}
- {주요 작업 2}

## 해결한 이슈
- {버그/이슈}: {원인} -> {해결}

## 학습사항
### 코드 패턴
- {패턴}: {설명}

### 시스템 인사이트
- {인사이트}: {설명}

### 트레이딩 인사이트
- {인사이트}: {설명}

### 실수에서 배운 것
- {교훈}: {설명}

## 자동화 기회
- {제안}: {설명}

## 미해결 이슈
- {이슈}: {상태, 다음 액션}
```

#### feedback_session_learnings.md 업데이트
기존 파일에 새 학습사항 누적 추가 (날짜별)

#### MEMORY.md 인덱스 업데이트
```markdown
- [project_session_{YYYYMMDD}.md](project_session_{YYYYMMDD}.md) - {YYYY-MM-DD} 세션: {한줄 요약}
```

### [2] 문서 업데이트 실행
doc-updater 에이전트가 제안한 항목을 실행:
- CLAUDE.md 프로젝트 구조 업데이트
- MEMORY.md 인덱스 추가
- reference_*.md / project_*.md 업데이트

### [3] TODO에 후속작업 추가
followup-suggester 에이전트가 제안한 항목을:
- 완료된 항목 `[x]` 체크
- 신규 항목 `project_todo.md`에 추가

---

## 규칙

1. **한국어로 진행** — 보고서, 메모리 파일, 사용자 안내 모두 한국어
2. **서브에이전트는 haiku 모델** — TaskCreate 시 반드시 빠르고 저렴한 모델 사용
3. **기존 메모리 저장 로직 유지** — 세션 파일 형식, MEMORY.md 인덱스 규칙, 학습 카테고리 분류 모두 기존과 동일
4. **병렬 실행 필수** — Phase 0의 3개 수집, Phase 1의 4개 에이전트는 반드시 동시 실행
5. **사용자 확인 후 실행** — Phase 3에서 사용자가 선택할 때까지 파일 수정하지 않음
6. **--dry-run 지원** — 실행 없이 분석 결과만 보여주는 모드
7. **.env/API키 절대 포함 금지** — 메모리 파일에 민감 정보 저장하지 않음
8. **같은 날짜 세션 파일 존재 시** — 기존 파일에 세션 구분자(`---`)로 추가 (덮어쓰기 금지)
