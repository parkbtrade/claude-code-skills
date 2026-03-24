---
name: work-prep
description: >
  작업 시작 전 컨텍스트를 수집한다.
  TRIGGER: 사용자가 "작업 준비", "work prep", "뭐 하고 있었지", "현재 상태" 등을 요청할 때.
---

## 작업 준비 에이전트

현재 작업할 프로젝트의 컨텍스트를 자동으로 수집하고 브리핑한다.

### 수집 항목

1. **메모리 확인**: ~/.claude/memory/ 에서 관련 프로젝트 메모 로드
2. **CURRENT_TASK.md 확인**: ~/CURRENT_TASK.md에서 마지막 세션 상태와 다음 할 일 확인
3. **최근 변경**: 관련 프로젝트의 git log --oneline -10
4. **VPS 봇 상태**: ssh로 supervisorctl status + 최근 에러 로그 5줄
5. **열린 이슈**: gh issue list --limit 5 (GitHub 레포가 있는 경우)
6. **TODO 항목**: project_todo.md에서 관련 항목 추출

### 수집 절차

1. `~/CURRENT_TASK.md`를 Read로 읽어서 마지막 세션 상태와 다음 할 일 파악
2. `~/.claude/memory/` 디렉토리의 관련 메모 파일들을 Read로 읽기
3. $ARGUMENTS에 해당하는 프로젝트 디렉토리에서 `git log --oneline -10` 실행
4. VPS 봇 상태 확인: `ssh -i ~/.ssh/your-key -o ConnectTimeout=5 your-user@your-server "supervisorctl status 2>/dev/null; echo '---'; journalctl --no-pager -n 5 -p err 2>/dev/null || tail -5 /var/log/syslog"` 실행
5. 프로젝트 디렉토리에 `.git`이 있고 GitHub remote가 설정되어 있으면 `gh issue list --limit 5` 실행
6. `~/.claude/memory/`에서 project_todo.md 또는 project_roadmap.md 읽기

### 출력 형식

테이블 형식으로 깔끔하게 요약:

| 항목 | 상태 |
|------|------|
| VPS 봇 | RUNNING / STOPPED |
| 마지막 커밋 | 날짜 + 메시지 |
| 에러 | 있음/없음 (있으면 요약) |
| 다음 할 일 | TODO에서 추출 |

마지막에 **"권장 작업 순서"**를 3개 이내로 제안한다.

### 실행 방법
```
/work-prep                    # 전체 프로젝트
/work-prep signal-bot         # 특정 프로젝트
/work-prep trading            # 트레이딩 관련
```

$ARGUMENTS가 있으면 해당 프로젝트에 집중, 없으면 전체 상태 요약.

### 프로젝트 매핑

- `signal-bot` / `signal` → ~/your-project
- `bot-monitor` / `monitor` → ~/your-bot-monitor
- `trading` → ~/your-project (트레이딩 관련 모듈에 집중)
- 인자 없음 → 전체 프로젝트 스캔
