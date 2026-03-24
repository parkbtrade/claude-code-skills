# VPS 설정 및 점검 가이드

**이 파일을 자신의 프로젝트에 맞게 수정하세요.**

## SSH 접속

```bash
VPS_SSH="ssh -i ~/.ssh/your-key -o ConnectTimeout=10 -o StrictHostKeyChecking=no user@your-server"
```

## supervisord 서비스 목록

| 서비스 | 설명 | 포트 |
|--------|------|------|
| app | 메인 애플리케이션 | - |
| monitor | 모니터링 서비스 | - |
| dashboard | 대시보드 | 8888 |
| worker | 백그라운드 워커 | - |

상태 확인: `$VPS_SSH 'supervisorctl status'`
- 모든 서비스가 **RUNNING** 상태여야 정상

## VPS 로그 경로

| 로그 | 경로 |
|------|------|
| App | `~/your-app/app.log` |
| supervisord | `/var/log/supervisor/` |

## VPS 리소스 체크 명령어

```bash
# 디스크 + 메모리 + 로드
$VPS_SSH 'df -h / && free -m && uptime'

# 에러 로그 (최근 30줄)
$VPS_SSH 'tail -30 ~/your-app/app.log | grep -i error'

# 에러 로그 (최근 10줄, 간략)
$VPS_SSH 'grep -i error ~/your-app/app.log | tail -10'
```

## API 응답시간 체크

```bash
# Dashboard 응답시간
$VPS_SSH 'curl -s -o /dev/null -w "%{time_total}" http://localhost:8888/'
```

## WARNING/CRITICAL 기준값 (VPS)

| 항목 | WARNING | CRITICAL |
|------|---------|----------|
| 디스크 사용률 | 90%+ | 95%+ |
| 메모리 사용률 | 90%+ | 95%+ |
| 서비스 STOPPED | 1개 | 2개+ |
| Dashboard 응답 | 3초+ | 10초+ |
