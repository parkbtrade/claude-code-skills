---
name: health
description: >
  시스템 상태 점검, 서버 헬스체크, 일일 점검을 수행한다.
  TRIGGER: 사용자가 "상태 확인", "헬스체크", "health", "서버 괜찮아?",
  "일일 점검", "daily", "시스템 체크", "VPS 상태" 등을 요청할 때.
  MODE: --quick(빠른점검), --full(종합점검+Bitget+시그널+텔레그램발송)
effort: low
allowed_tools:
  - Bash
  - Read
  - Grep
model: haiku
---

# 시스템 헬스체크 (통합)

**한국어로 진행한다.**

## 모드 판별

사용자 메시지에서 모드를 판별한다:
- `--full`, "종합", "전체", "일일 점검", "daily" → **Full 모드**
- 그 외 ("상태", "헬스체크", "health", "괜찮아?", `--quick`) → **Quick 모드** (기본값)

---

## Mode: Quick — 인프라 점검

`references/service-registry.md`를 읽고 아래 6개 항목을 순서대로 점검한다.

### 1. 로컬 서비스 상태
- `bash $PROJECT_DIR/scripts/health.sh`
- 포트별 HTTP 헬스체크 (service-registry.md의 포트/URL 테이블 참조)
- 프로세스별 CPU/메모리: `ps aux | grep -E 'signal|dashboard|pipeline|multicoin|social' | grep -v grep`

### 2. 시스템 리소스
- `bash $PROJECT_DIR/scripts/stats.sh`
- `df -h /` — 디스크 사용률 (WARNING: 90%+)
- `free -m` — 메모리 사용률 (WARNING: 90%+)
- `uptime` — 로드 평균

### 3. DB 상태
- `bash $PROJECT_DIR/scripts/check-db.sh`
- DB 파일 크기: `ls -lh $PROJECT_DIR/data/bot.db`
- DB 무결성: `sqlite3 $PROJECT_DIR/data/bot.db "PRAGMA integrity_check;"`

### 4. 에러 로그 (최근 1시간)
- `bash $PROJECT_DIR/scripts/logs.sh`
- `grep -c "ERROR\|CRITICAL" $PROJECT_DIR/bot.log` (최근 에러 건수)

### 5. VPS 점검
`references/vps-config.md`를 읽고 VPS 서비스/리소스/에러를 점검한다.
- supervisorctl status (4개 서비스 RUNNING 여부)
- 디스크/메모리/CPU
- 에러 로그 (최근 30줄)
- Dashboard 응답시간

### 6. 외부 API 점검
- 외부 API: `curl -s -o /dev/null -w "%{http_code} %{time_total}s" https://your-api-endpoint/health`
- 메시징 API: `curl -s -o /dev/null -w "%{http_code} %{time_total}s" https://your-messaging-api/status`

---

## Mode: Full — Quick + 추가 점검

Quick 모드의 1~6번을 모두 수행한 뒤, 아래 항목을 추가 수행한다.

### 7. Bitget 잔고/포지션/미실현PnL
- analytics/engine.py 또는 trading/executor.py의 잔고 조회
- 오픈 포지션 목록 + 미실현 PnL + 마진 비율 확인 (위험 시 경고)

### 8. 전일 시그널 성과
- `cd $PROJECT_DIR && python -c "from analytics.engine import AnalyticsEngine; e=AnalyticsEngine(); print(e.by_period(1))"`
- 승률, PnL, 시그널 수

### 9. 크론잡 확인
- `crontab -l` — 로컬 스케줄 작업

### 10. TODO 확인
- `cat ~/TODO.md` — 오늘 할 일 목록

### 11. 텔레그램 결과 발송
- `bash $PROJECT_DIR/scripts/notify.sh`

---

## 출력 형식

```
시스템 점검 결과 (YYYY-MM-DD HH:MM) [Quick/Full]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[로컬 서비스]
  Signal Bot    : OK/DOWN (PID, CPU%, MEM%)
  Dashboard     : OK/DOWN (:8080, 응답 Xms)
  Pipeline      : OK/DOWN (:8003, 응답 Xms)
  Social Bot    : OK/DOWN (:8002)
  Multicoin Bot : OK/DOWN

[VPS 서비스]
  futures_trader : RUNNING/STOPPED
  auto_monitor   : RUNNING/STOPPED
  dashboard      : RUNNING/STOPPED (:8888)
  data_fetcher   : RUNNING/STOPPED

[리소스]
  로컬 — CPU: X% | 메모리: X/XGB (X%) | 디스크: X%
  VPS  — CPU: X% | 메모리: X/XGB (X%) | 디스크: X%

[DB] 크기: XMB | 무결성: OK
[에러] 로컬 N건 | VPS N건 (최근 1시간)
[API] Bitget: Xms | Telegram: Xms

--- Full 모드 추가 ---
[잔고] USDT: $X | 포지션: N개 | 미실현PnL: $X
[성과] 시그널 N건 | 승률 X% | PnL: $X
[크론] N개 작업 등록됨
[TODO] N건 대기
```

## 완료 조건

- Quick: 6개 항목 모두 점검 완료, WARNING/CRITICAL 항목 별도 강조
- Full: 11개 항목 모두 점검 완료, 텔레그램 발송 확인
- 이상 항목이 있으면 맨 아래에 **[조치 필요]** 섹션으로 요약
