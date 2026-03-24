# 서비스 경로 및 로그 스캔 가이드

Bugs 모드에서 사용하는 서비스별 로그 경로, VPS 경로, 스캔 스크립트.
**이 파일을 자신의 프로젝트에 맞게 수정하세요.**

---

## 로컬 서비스 로그 경로

| 서비스 | 로그 경로 |
|--------|-----------|
| App Server | `~/your-project/app.log` |
| Dashboard | `~/your-dashboard/dashboard.log` |
| Worker | `~/your-worker/worker.log` |
| Monitor | `~/your-monitor/logs/*.log` (디렉토리) |

---

## VPS 로그 경로

SSH 접속: `ssh -i ~/.ssh/your-key user@your-server`

| 서비스 | VPS 경로 |
|--------|----------|
| App | `~/your-app/app.log` |
| Supervisord | `/var/log/supervisor/supervisord.log` |
| 각 서비스 로그 | `/var/log/supervisor/*.log` |

---

## 로컬 에러 일괄 스캔 스크립트

```bash
# 로컬 에러 일괄 스캔 (최근 24시간)
for log in \
  ~/your-project/app.log \
  ~/your-dashboard/dashboard.log \
  ~/your-worker/worker.log; do
  if [ -f "$log" ]; then
    COUNT=$(grep -c -E "ERROR|CRITICAL|Traceback" "$log" 2>/dev/null || echo 0)
    echo "$log: $COUNT건"
  fi
done

# monitor 디렉토리 내 로그
for log in ~/your-monitor/logs/*.log; do
  if [ -f "$log" ]; then
    COUNT=$(grep -c -E "ERROR|CRITICAL|Traceback" "$log" 2>/dev/null || echo 0)
    echo "$log: $COUNT건"
  fi
done

# systemd journal (있으면)
journalctl --user -u 'your-service*' --since '24h ago' --no-pager 2>/dev/null | grep -i error
```

## VPS 에러 스캔 스크립트

```bash
VPS_SSH="ssh -i ~/.ssh/your-key user@your-server"

# App 에러
$VPS_SSH 'grep -E "ERROR|CRITICAL|Traceback" ~/your-app/app.log | tail -50'

# Supervisord 로그
$VPS_SSH 'tail -100 /var/log/supervisor/supervisord.log 2>/dev/null | grep -i error'

# 각 서비스 로그 건수
$VPS_SSH 'for f in /var/log/supervisor/*.log; do echo "=== $f ==="; grep -c -E "ERROR|CRITICAL" "$f" 2>/dev/null; done'
```

---

## 에러 분류 기준

| 등급 | 기준 | 예시 |
|------|------|------|
| **CRITICAL** | 앱 크래시, DB 연결 실패, 핵심 기능 실패 | ConnectionError, DatabaseError, OrderFailed |
| **WARNING** | API 타임아웃, 일시적 실패, 재시도 | TimeoutError, RateLimitError, RetryWarning |
| **INFO** | 재시도 성공, 경미한 이슈 | RetrySuccess, DeprecationWarning |

분류 우선순위:
1. CRITICAL -> 즉시 수정 또는 상세 원인 분석
2. WARNING -> 반복 패턴 여부 확인, 필요 시 수정
3. INFO -> 참고 기록, 누적 시 WARNING 승격 검토
