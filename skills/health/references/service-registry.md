# 서비스 레지스트리

**이 파일을 자신의 프로젝트에 맞게 수정하세요.**

## 서비스 목록

| 서비스 | 포트 | 헬스체크 URL | 프로세스 키워드 |
|--------|------|-------------|----------------|
| App Server | - | 프로세스 존재 여부 | `app` |
| Dashboard | 8080 | `http://localhost:8080/api/health` | `dashboard` |
| API Server | 8003 | `http://localhost:8003/health` | `api` |
| Worker | - | 프로세스 존재 여부 | `worker` |

## 헬스체크 스크립트

| 스크립트 | 경로 | 용도 |
|----------|------|------|
| health.sh | `~/your-project/scripts/health.sh` | 서비스 프로세스 상태 |
| stats.sh | `~/your-project/scripts/stats.sh` | CPU, 메모리, 디스크 리소스 |
| check-db.sh | `~/your-project/scripts/check-db.sh` | DB 상태 점검 |
| logs.sh | `~/your-project/scripts/logs.sh` | 에러 로그 스캔 |
| notify.sh | `~/your-project/scripts/notify.sh` | 알림 발송 |

추가 모니터링 스크립트:
- `~/your-monitor/watchdog.sh`
- `~/your-monitor/performance.sh`
- `~/your-monitor/status.sh`

## 프로세스 체크 명령어

```bash
# 전체 서비스 프로세스 확인
ps aux | grep -E 'app|dashboard|api|worker' | grep -v grep

# 포트별 HTTP 헬스체크
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/api/health  # Dashboard
curl -s -o /dev/null -w "%{http_code}" http://localhost:8003/health      # API

# 포트 리스닝 확인
ss -tlnp | grep -E '8080|8003'
```

## WARNING/CRITICAL 기준값

| 항목 | WARNING | CRITICAL |
|------|---------|----------|
| 디스크 사용률 | 90%+ | 95%+ |
| 메모리 사용률 | 90%+ | 95%+ |
| DB 무결성 | - | integrity_check != "ok" |
| 에러 로그 (1시간) | 10건+ | 50건+ |
| API 응답시간 | 3초+ | 10초+ |
| 서비스 다운 | 1개 | 2개+ |

## 로그 파일 경로

| 로그 | 경로 |
|------|------|
| App Server | `~/your-project/app.log` |
| API Server | `~/your-api/api.log` |
| Worker | `~/your-worker/worker.log` |

## DB 점검

- DB 파일: `~/your-project/data/app.db`
- 무결성: `sqlite3 ~/your-project/data/app.db "PRAGMA integrity_check;"`
- 파일 크기: `ls -lh ~/your-project/data/app.db`
