---
name: build
description: >
  기능 개발, 새 모듈 구현을 단계별로 진행한다.
  TRIGGER: 사용자가 "만들어줘", "build", "구현해줘", "개발하자", "새 기능", "프로젝트 시작" 등을 요청할 때.
allowed_tools:
  - Bash
  - Read
  - Edit
  - Write
  - Glob
  - Grep
  - SendMessage
  - TaskCreate
  - TaskUpdate
---

# /build — Master Development Pipeline

> **설계 원칙**: 자동 SL처럼 의지력에 의존하지 않는 시스템.
> 질문 안 하면 계획 못 만들고, 계획 없으면 실행 못 하고, 실행 안 되면 검증이 안 열린다.
> 각 단계의 산출물이 다음 단계의 입력 → 스킵이 구조적으로 불가능.

**한국어로 진행한다.**

## 트리거

- `/build {아이디어}` — 새 파이프라인 시작 (Stage 1부터)
- `/build {slug}` — 기존 빌드 이어서 진행 (현재 Stage 자동 판별)
- `/build --status` — 진행 중인 빌드 목록 + 각각의 현재 Stage

## 진입점: 현재 Stage 판별

**파이프라인 파일 위치**: `~/.claude/plans/`

slug를 결정한 뒤, 아래 순서로 현재 Stage를 판별한다:

```
1. {slug}-discovery.md 없음                          → Stage 1: Discovery
2. {slug}-discovery.md 있고 {slug}-plan.md 없음       → Stage 2: Plan
3. {slug}-plan.md 있고 status=approved, 미완료 태스크 → Stage 3: Execute
4. {slug}-plan.md의 모든 태스크 done                  → Stage 4: Verify
5. {slug}-plan.md의 status=verified                  → Stage 5: Done
```

**slug 생성 규칙:**
- 영문 소문자, 하이픈만 사용, 30자 이내
- 사용자의 아이디어에서 핵심 키워드 추출
- 예: "Pre-TGE 토큰 대시보드" → `pre-tge-token-dashboard`

---

## Stage 1: Discovery (발견)

### 진입 조건
- `~/.claude/plans/{slug}-discovery.md` 파일이 **존재하지 않아야 함**

### 행동

사용자의 아이디어를 받아 **최소 5개 질문**으로 모호함을 제거한다:

```
1. [What] 뭘 만드는지 — 구체적인 산출물이 뭔가?
2. [Who] 누가 쓰는지 — 사용자가 누구? (나? 팀? 외부?)
3. [Done] 성공 기준 — 뭐가 되면 "완성"인가?
4. [Tech] 기술 제약 — VPS? 라이브러리? 기존 코드와 연결?
5. [Edge] 엣지 케이스 — 뭐가 잘못될 수 있는지?
```

상황에 따라 추가 질문을 한다 (최대 8개). 질문은 한 번에 모아서 던진다 (왕복 최소화).

### 산출물 생성

사용자 답변을 받으면 `~/.claude/plans/{slug}-discovery.md` 파일을 생성한다:

```markdown
---
title: "{프로젝트 제목}"
slug: "{slug}"
created: "{YYYY-MM-DD}"
status: pending_approval
pipeline: build
stage: discovery
---

# Discovery: {프로젝트 제목}

## 아이디어 원문
{사용자가 처음 말한 내용}

## Q&A

### What — 산출물
{답변 정리}

### Who — 사용자
{답변 정리}

### Done — 성공 기준
{답변 정리}

### Tech — 기술 제약
{답변 정리}

### Edge — 엣지 케이스
{답변 정리}

## 요약
{1-3문장으로 프로젝트 핵심 정리}
```

### 게이트 (HARD)

```
Discovery 문서를 생성했습니다: ~/.claude/plans/{slug}-discovery.md

내용을 확인하고 다음 중 하나로 답해주세요:
- "ㅇㅇ" / "LGTM" / "좋아" → Plan 단계로 진행
- 수정사항 → 반영 후 재확인
```

**사용자가 명시적으로 승인하기 전까지 Stage 2로 절대 진행하지 않는다.**
승인 시 discovery 파일의 `status`를 `approved`로 업데이트한다.

---

## Stage 2: Plan (계획)

### 진입 조건 (HARD GATE)

```python
# 의사 코드 — 반드시 이 순서로 체크
discovery_file = f"~/.claude/plans/{slug}-discovery.md"
plan_file = f"~/.claude/plans/{slug}-plan.md"

assert exists(discovery_file), "STOP: Discovery부터 해라. `/build {아이디어}`로 시작."
assert not exists(plan_file), "Plan이 이미 존재함. Execute 단계 확인."
```

**discovery 파일이 없으면 이 메시지를 출력하고 즉시 중단:**
> "Discovery 산출물이 없습니다. `/build {아이디어}`로 Discovery부터 시작하세요."

### 행동

1. **Discovery 파일 읽기** — 프로젝트 맥락 파악
2. **리서치** — 기존 코드 탐색 (Glob, Grep, Read), 의존성 확인, 관련 파일 파악
3. **태스크 분해** — 각 태스크는 하나의 에이전트 컨텍스트 안에서 완결 가능한 크기
4. **검증 기준 포함** — 각 태스크에 "이걸 하면 뭐가 통과해야 하는지" 명시
5. **Wave 분류** — 의존성 기반으로 병렬 실행 가능한 그룹 분류

**Wave 분류 규칙:**
- 같은 파일을 수정하는 태스크 → 같은 Wave에 넣지 않는다
- 다른 태스크의 출력이 필요한 태스크 → 다음 Wave로
- 독립적인 태스크 → 가능한 빠른 Wave에 배치

### 산출물 생성

`~/.claude/plans/{slug}-plan.md` 파일을 생성한다:

```markdown
---
title: "{프로젝트 제목}"
slug: "{slug}"
created: "{YYYY-MM-DD}"
status: planned
pipeline: build
stage: plan
discovery_file: "{slug}-discovery.md"
tasks_count: {N}
waves_count: {M}
---

# Plan: {프로젝트 제목}

> 이 계획은 `/build` 파이프라인에 의해 생성되었습니다.
> Discovery: ~/.claude/plans/{slug}-discovery.md

## 목표
{discovery 기반 1-2문장}

## 아키텍처
{접근 방식 2-3문장}

## 기술 스택
{핵심 기술/라이브러리}

---

## Wave 1: {Wave 제목}

### Task 1: {태스크 이름}
- **status**: pending
- **wave**: 1
- **depends_on**: []
- **files**:
  - Create: `exact/path/to/file.py`
  - Modify: `exact/path/to/existing.py`
- **actions**:
  1. {구체적인 행동 1}
  2. {구체적인 행동 2}
- **verify**:
  - [ ] {검증 조건 1}
  - [ ] {검증 조건 2}

### Task 2: {태스크 이름}
- **status**: pending
- **wave**: 1
- **depends_on**: []
- **files**: ...
- **actions**: ...
- **verify**: ...

---

## Wave 2: {Wave 제목}

### Task 3: {태스크 이름}
- **status**: pending
- **wave**: 2
- **depends_on**: [Task 1, Task 2]
- **files**: ...
- **actions**: ...
- **verify**: ...

---

## Summary
- Total tasks: {N}
- Total waves: {M}
- Estimated complexity: {Low/Medium/High}
```

### 게이트 (HARD)

```
계획서를 생성했습니다: ~/.claude/plans/{slug}-plan.md

- Wave {M}개, Task {N}개
- [각 Wave 요약 1줄씩]

확인하고 답해주세요:
- "ㅇㅇ" / "실행" / "좋아" → Execute 단계로 진행
- 수정사항 → 반영 후 재확인
```

**사용자가 명시적으로 승인하기 전까지 Stage 3으로 절대 진행하지 않는다.**
승인 시 plan 파일의 `status`를 `approved`로 업데이트한다.

---

## Stage 3: Execute (실행)

### 진입 조건 (HARD GATE)

```python
plan_file = f"~/.claude/plans/{slug}-plan.md"

assert exists(plan_file), "STOP: Plan이 없습니다. Stage 2부터."
assert plan_status == "approved", "STOP: Plan이 승인되지 않았습니다. 사용자 승인 필요."
```

**plan 파일이 없거나 status가 approved가 아니면 즉시 중단.**

### 행동

1. **Plan 파일 읽기** — 전체 태스크 목록, Wave 구조, 의존성 파악
2. **Wave 순서대로 실행**:
   - 같은 Wave의 독립 태스크는 서브에이전트로 병렬 위임
   - 각 서브에이전트에는 **plan 파일 경로 + 태스크 번호 + 태스크 전문**만 전달 (채팅 히스토리 절대 전달 X)
   - Wave 내 모든 태스크 완료 후 중간 검증 (빌드, 린트, 충돌 체크)
3. **태스크 완료 시 plan 파일 업데이트**: 해당 태스크의 `status`를 `done`으로 변경
4. **Wave 완료 후 진행 보고**:
   ```
   Wave {N} 완료: Task {X}, {Y} done
   다음 Wave {N+1} 시작합니다...
   ```
5. plan 파일의 `stage`를 `execute`로, `status`를 `in-progress`로 업데이트

### 서브에이전트 위임 형식

서브에이전트에게 전달하는 프롬프트:

```
당신은 /build 파이프라인의 실행 에이전트입니다.

## 태스크
{태스크 전문 — name, files, actions, verify 전부 포함}

## 규칙
- 위 actions를 순서대로 실행하세요
- verify 조건을 모두 통과시키세요
- 완료 후 결과를 보고하세요
- 범위 밖의 코드는 절대 수정하지 마세요

## 컨텍스트
- Plan 파일: {plan_file_path}
- Discovery 파일: {discovery_file_path}
- 프로젝트 목표: {1줄 요약}
```

### Wave 간 검증 체크리스트

각 Wave 완료 후:
- [ ] 모든 태스크 status=done?
- [ ] 파일 충돌 없음?
- [ ] 기본 동작 확인 (import, syntax 등)?
- [ ] 다음 Wave 진행 가능?

실패 시: 해당 태스크만 재실행하거나, 사용자에게 에스컬레이션

### 게이트

**모든 태스크가 done이어야 Stage 4로 진행한다.**
하나라도 pending/in-progress면 Stage 4 진입 불가.

---

## Stage 4: Verify (검증)

### 진입 조건 (HARD GATE)

```python
plan_file = f"~/.claude/plans/{slug}-plan.md"

assert exists(plan_file), "STOP: Plan 파일 없음."
assert all(task.status == "done" for task in tasks), "STOP: 미완료 태스크 있음. Execute로 돌아가라."
```

**태스크가 하나라도 done이 아니면 즉시 중단하고 Execute로 돌아간다.**

### 행동

1. **각 태스크의 verify 조건 실행**
   - plan 파일에서 각 태스크의 `verify` 항목을 추출
   - 하나씩 실행하고 통과/실패 기록

2. **자동 검증 실행**
   - 빌드 확인: `python -c "import ..."` 또는 관련 빌드 명령
   - 린트: 해당 프로젝트의 린트 설정 사용
   - 테스트: 해당 프로젝트의 테스트 명령 실행
   - 타입 체크: 있으면 실행

3. **결과 보고**
   ```
   ## 검증 결과

   ### 태스크별 verify
   - Task 1: ✓ 통과 (2/2 조건)
   - Task 2: ✓ 통과 (3/3 조건)
   - Task 3: ✗ 실패 (1/2 조건 — {실패 내용})

   ### 자동 검증
   - 빌드: ✓
   - 린트: ✓
   - 테스트: ✗ (2 failed)
   ```

4. **실패 시 Fix 루프**
   - 실패한 태스크를 식별
   - 해당 태스크의 status를 `fix-needed`로 변경
   - **Stage 3(Execute)로 돌아가 해당 태스크만 재실행**
   - 재실행 후 다시 Stage 4로 진입
   - Fix 루프는 최대 3회. 3회 초과 시 사용자에게 에스컬레이션

5. **수동 확인 요청** (필요한 경우)
   ```
   자동 검증은 모두 통과했습니다.
   다음 항목을 수동으로 확인해주세요:
   - [ ] localhost:8080에서 대시보드 확인
   - [ ] 텔레그램 봇 응답 확인

   확인 완료되면 "확인" 또는 문제점을 알려주세요.
   ```

### 게이트

**모든 verify 조건 통과 + 자동 검증 통과 + (필요 시) 사용자 수동 확인 완료.**

통과 시:
- plan 파일의 `status`를 `verified`로 업데이트
- plan 파일의 `stage`를 `verify`로 업데이트

**Verify를 통과하지 않고 Done 선언하는 것은 절대 불가능하다.**

---

## Stage 5: Done (완료)

### 진입 조건 (HARD GATE)

```python
plan_file = f"~/.claude/plans/{slug}-plan.md"

assert exists(plan_file), "STOP: Plan 파일 없음."
assert plan_status == "verified", "STOP: Verify를 통과하지 않았습니다."
```

### 행동

1. **CURRENT_STATE.md 업데이트**
   - `~/.claude/CURRENT_STATE.md`의 Completed 섹션에 추가:
   ```
   - {프로젝트 제목}: /build 파이프라인 완료 ({YYYY-MM-DD})
     - Plan: ~/.claude/plans/{slug}-plan.md
     - Tasks: {N}개 완료, Waves: {M}개
   ```

2. **Plan 파일 최종 업데이트**
   - `status`를 `completed`로
   - `stage`를 `done`으로
   - `completed_date`를 현재 날짜로

3. **변경 파일 목록 정리 + 최종 보고**

   ```
   ## /build 완료: {프로젝트 제목}

   ### 변경된 파일
   - {파일 목록}

   ### 실행 요약
   - Discovery → Plan → Execute → Verify → Done
   - Tasks: {N}개, Waves: {M}개
   - 소요 시간: 약 {T}분

   ### 다음 단계 (선택)
   - /deploy-pipeline으로 배포
   - /code-audit으로 코드 품질 점검
   - /health-check으로 서비스 상태 확인
   ```

---

## `/build --status` 처리

```bash
ls ~/.claude/plans/*-discovery.md ~/.claude/plans/*-plan.md 2>/dev/null
```

결과를 파싱해서 각 빌드의 현재 Stage를 표시:

```
## 진행 중인 빌드

| slug | 프로젝트 | Stage | 진행률 |
|------|---------|-------|--------|
| pre-tge-dashboard | Pre-TGE 대시보드 | Execute (Wave 2/3) | 4/7 tasks done |
| signal-v2 | 시그널 v2 | Discovery (승인 대기) | — |
```

---

## 절대 규칙 (HARD RULES)

### 1. 스킵 불가
각 Stage에서 이전 Stage의 산출물 파일 존재를 **반드시** 체크한다.
파일이 없으면 **절대** 진행하지 않고, 어떤 Stage부터 시작해야 하는지 안내한다.

### 2. 게이트
Stage 1(Discovery), Stage 2(Plan) 끝에 **사용자 승인 필수**.
"알아서 진행하겠습니다"는 불가능. 사용자가 "ㅇㅇ", "LGTM", "좋아", "실행" 등 명시적으로 승인해야 다음으로 넘어간다.

### 3. 원자적 실행
Execute에서 서브에이전트는 **plan 파일의 태스크 전문만** 받는다.
채팅 히스토리, 세션 컨텍스트 절대 전달하지 않는다.

### 4. Fix 루프
Verify에서 실패 시 Execute로 돌아간다.
Verify를 통과하지 않고 Done 선언하는 것은 **절대 불가능**.

### 5. 산출물 체인
```
사용자 아이디어 → discovery.md → plan.md → 코드 변경 + plan status=done → plan status=verified → plan status=completed
```
이 체인에서 어떤 단계도 건너뛸 수 없다. 각 단계의 산출물이 다음 단계의 입력이다.

### 6. 안전
- .env, API 키, 시크릿은 절대 파일에 포함하지 않는다
- plan 파일에 민감 정보 없이 경로/변수명만 참조한다

---

## 에러 처리

| 상황 | 대응 |
|------|------|
| discovery 파일 없이 Plan 요청 | "Discovery부터 시작하세요" 출력, 중단 |
| plan 파일 없이 Execute 요청 | "Plan부터 시작하세요" 출력, 중단 |
| plan 미승인 상태로 Execute 요청 | "Plan 승인이 필요합니다" 출력, 중단 |
| 미완료 태스크 있는데 Verify 요청 | "미완료 태스크: {목록}" 출력, Execute로 복귀 |
| Verify 미통과인데 Done 요청 | "Verify 통과 필수" 출력, Verify로 복귀 |
| 서브에이전트 실패 | 해당 태스크만 재실행 (최대 3회), 이후 에스컬레이션 |
| Fix 루프 3회 초과 | 사용자에게 상황 보고, 수동 개입 요청 |

---

## 관련 스킬 연동

| 상황 | 추천 스킬 |
|------|----------|
| Discovery에서 깊은 분석 필요 | /problem-definer, /needs-analyzer |
| Plan에서 코드 구조 분석 | /code-review --audit, /context-architect |
| Execute에서 서브에이전트 병렬 | dispatching-parallel-agents 패턴 활용 |
| Verify에서 코드 품질 | /code-review --audit |
| Done 후 배포 | /deploy-pipeline |
| Done 후 모니터링 | /health |
