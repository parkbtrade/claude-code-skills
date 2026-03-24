---
name: checkpoint
description: >
  작업 상태 저장/복원 및 컨텍스트 리셋을 수행한다.
  TRIGGER: 사용자가 "체크포인트", "저장", "복원", "checkpoint",
  "컨텍스트 리셋", "context reset", "상태 저장", "세션 정리" 등을 요청할 때.
  MODE: save/list/restore/diff/delete(체크포인트), --reset(컨텍스트리셋)
---

# checkpoint 스킬

한국어로 진행한다.

## 명령어 판별

- `--reset` 또는 "컨텍스트 리셋", "context reset", "세션 정리" → **리셋 모드**
- `save [태그]` → 체크포인트 저장
- `list` → 목록 조회
- `restore [태그]` → 복원
- `diff [태그]` → 비교
- `delete [태그]` → 삭제
- 명령어 없이 호출 → `list` 기본 실행

## 체크포인트 모드

### save [태그]
1. 현재 git 상태 수집: branch, commit hash, `git diff` (staged + unstaged)
2. 변경된 파일 목록 수집
3. `.env`, 시크릿 파일이 포함되면 경고 후 해당 파일 diff 제외
4. JSON 생성 후 `~/.claude/checkpoints/{timestamp}-{tag}.json` 저장
5. 저장 완료 메시지 출력

JSON 구조:
```json
{
  "tag": "feature-x",
  "timestamp": "2026-03-24T14:30:00",
  "branch": "main",
  "commit": "abc1234",
  "changed_files": ["file1.py", "file2.py"],
  "diff": "...(git diff 전체)...",
  "message": "사용자 메모 (선택)"
}
```

### list
1. `~/.claude/checkpoints/` 디렉토리 스캔
2. 태그, 시간, 브랜치, 변경 파일 수를 테이블로 출력
3. 체크포인트가 없으면 "저장된 체크포인트가 없습니다" 출력

### restore [태그]
1. **경고 출력**: "현재 작업 상태가 덮어씌워집니다. 계속하시겠습니까?"
2. 사용자 확인 대기
3. 현재 상태를 자동 백업 (`auto-backup-before-restore` 태그로 save 실행)
4. `git checkout -- .` 으로 현재 변경 초기화
5. `git apply` 로 체크포인트 diff 적용
6. 복원 완료 메시지 + 변경 파일 목록 출력

### diff [태그]
1. 체크포인트의 diff와 현재 `git diff` 비교
2. 추가/삭제/수정된 파일 차이를 요약
3. 상세 diff는 요청 시에만 출력

### delete [태그]
1. 해당 체크포인트 파일 삭제
2. 삭제 확인 메시지 출력

## --reset 모드: 컨텍스트 리셋

### 1단계: 현재 상태 수집
- 진행 중인 작업 목록
- 이번 세션에서 내린 결정들
- 미해결 이슈/블로커
- 변경된 파일 목록 (`git diff --name-only`)

### 2단계: CURRENT_STATE.md 갱신
- `~/.claude/CURRENT_STATE.md`를 읽는다.
- 수집한 정보를 **병합**한다 (기존 내용 삭제 금지, 추가/업데이트만).
- 섹션: Current Work, Decisions, Issues, Next Steps

### 3단계: 세션 브리프 출력
다음 형식으로 요약 출력:
```
=== 세션 브리프 ===
완료: {완료 항목}
진행 중: {미완료 항목}
블로커: {있으면 표시}
다음 세션 추천: {다음에 할 것}
===================
```

### 4단계: 새 컨텍스트 선언
- "컨텍스트가 리셋되었습니다. CURRENT_STATE.md를 참조하세요." 출력

## 규칙
- 체크포인트 최대 20개 유지. 초과 시 가장 오래된 것부터 삭제 제안.
- restore 시 반드시 경고 + 자동 백업 선행.
- `.env`, API 키, 시크릿 파일은 diff에서 제외.
- 체크포인트 디렉토리: `~/.claude/checkpoints/`

## 사용 예시
- `/checkpoint save before-refactor` → 체크포인트 저장
- `/checkpoint list` → 목록 조회
- `/checkpoint restore before-refactor` → 복원
- `/checkpoint diff before-refactor` → 현재와 비교
- `/checkpoint --reset` → 컨텍스트 리셋

## 완료 조건
- 체크포인트: 요청한 동작 수행 + 결과 확인 메시지 출력
- 리셋: CURRENT_STATE.md 갱신 + 세션 브리프 출력

```
Status: DONE
Details: 체크포인트/컨텍스트 리셋 완료
```
