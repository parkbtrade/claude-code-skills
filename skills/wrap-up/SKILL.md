---
name: wrap-up
description: >
  세션 피드백을 스킬에 반영한다.
  TRIGGER: 사용자가 "랩업", "wrap-up", "피드백 반영", "학습 반영",
  "스킬 업데이트", "세션 마무리" 등을 요청할 때.
allowed_tools:
  - Read
  - Edit
  - Grep
  - Glob
---

# wrap-up 스킬

세션에서 축적된 피드백을 각 스킬의 SKILL.md에 반영하는 스킬이다.
한국어로 진행한다.

## 절차

### 1단계: 피드백 수집
- `~/.claude/memory/feedback_session_learnings.md`를 읽는다.
- `[ ]` (미반영) 항목만 추출한다.
- 미반영 항목이 없으면 "반영할 피드백이 없습니다"를 출력하고 종료한다.

### 2단계: 스킬별 분류
- 각 항목이 속한 섹션 헤더(## 스킬명)로 대상 스킬을 식별한다.
- 섹션 헤더 매핑:
  - `## 공통 (모든 스킬)` → CLAUDE.md에 반영 제안
  - `## code-review` → `~/.claude/skills/code-review/SKILL.md`
  - `## strategy-architect` → `~/.claude/skills/strategy-architect/SKILL.md`
  - `## deploy-pipeline` → `~/.claude/skills/deploy-pipeline/SKILL.md`
  - `## 기타` → 사용자에게 분류 제안 후 결정
  - 그 외 헤더 → `~/.claude/skills/{헤더명}/SKILL.md`

### 3단계: 변경 목록 제시
- 아래 형식으로 변경 목록을 사용자에게 보여준다.
- **사용자 확인 없이 SKILL.md 수정 금지** → 승인 받은 후에만 수정한다.

```
랩업 결과
━━━━━━━━━
미반영 피드백: N건
반영 대상:
  - strategy-architect: "백테스트 시 수수료 반영" → SKILL.md에 추가
  - code-review: "CWE-89 템플릿 보강" → SKILL.md에 추가
  - 공통: "datetime.utcnow deprecated" → CLAUDE.md에 반영 제안

반영하시겠습니까? (y/n)
```

### 4단계: 반영 실행 (승인 후)
- 대상 스킬의 `SKILL.md`를 읽는다.
- 하단에 `## 학습된 규칙` 섹션이 없으면 새로 생성한다.
- 있으면 기존 섹션에 추가한다.
- 피드백 내용을 한 줄 규칙으로 변환하여 추가한다.
  - 형식: `- {규칙 요약} — {근거 또는 배경}`

### 5단계: 마킹 및 보고
- `feedback_session_learnings.md`에서 반영된 항목을 `[x]`로 마킹한다.
- 최종 결과를 보고한다.

## 규칙

1. **사용자 확인 필수** — 변경 목록을 먼저 보여주고 승인 받은 후에만 수정한다.
2. **공통 피드백은 CLAUDE.md** — "공통" 섹션의 피드백은 SKILL.md가 아닌 CLAUDE.md에 반영을 제안한다.
3. **한 번에 최대 10개** — 과부하 방지를 위해 미반영 항목이 10개 초과 시 상위 10개만 처리한다.
4. **기존 규칙 중복 체크** — SKILL.md에 이미 동일한 내용이 있으면 건너뛴다.
5. **"기타" 섹션은 자동 반영 불가** — 사용자에게 어느 스킬에 반영할지 질문한다.
6. **원본 보존** — feedback_session_learnings.md의 항목 텍스트는 수정하지 않고 체크 표시만 변경한다.

## 완료 조건

작업 완료 시 반드시 아래 상태 중 하나를 선언한다:
- `Status: DONE` — 모든 미반영 피드백 처리 완료
- `Status: DONE_WITH_CONCERNS` — 처리했지만 주의사항 있음
- `Status: BLOCKED` — 대상 스킬 SKILL.md가 없거나 접근 불가
- `Status: NEEDS_CONTEXT` — 피드백 분류가 모호하여 사용자 입력 필요
