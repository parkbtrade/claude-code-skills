---
name: code-review
description: >
  코드 리뷰, 보안 점검, 버그 헌팅을 수행한다.
  TRIGGER: 사용자가 "리뷰해줘", "코드 점검", "보안 체크", "버그 찾아줘",
  "audit", "review", "코드 품질", "OWASP", "버그 헌팅" 등을 요청할 때.
  MODE: --audit(종합감사), --review(봇코드리뷰), --bugs(버그헌팅)
effort: high
allowed_tools:
  - Bash
  - Read
  - Edit
  - Grep
  - Glob
  - Agent
model: opus
---

# 코드 리뷰 (통합 스킬)

**한국어로 진행한다.**

## 모드 판별

사용자 입력에서 모드를 판별한다. 명시적 플래그 우선, 없으면 키워드로 추론.

| 플래그/키워드 | 모드 |
|---------------|------|
| `--audit`, "감사", "점검", "OWASP", "보안 체크", "코드 품질" | **Audit** |
| `--review`, "리뷰", "봇 리뷰", "트레이딩 리뷰" | **Review** |
| `--bugs`, "버그", "에러", "로그", "버그 헌팅", "버그 찾아줘" | **Bugs** |
| 판별 불가 | **Audit** (기본값) |

입력: 대상 프로젝트 경로 (기본: 현재 작업 디렉토리)

---

## Mode 1: Audit (종합 감사)

1. **테스트 점검** -- pytest 실행, 커버리지 확인, scripts/test.sh
2. **문법 검증** -- py_compile 전체, scripts/lint.sh
3. **보안 체크** -- `references/owasp-checklist.md` 참고하여 OWASP Top 10 + CWE Top 25 패턴 매칭
4. **코드 품질** -- 중복 코드, 미사용 import, TODO/FIXME, 타입힌트 사용률, 예외 처리 품질
5. **의존성 체크** -- pip audit, requirements.txt 버전 고정 여부
6. **3개 서브에이전트 병렬 실행** (한 번의 응답에서 동시 호출):
   - **보안 분석**: OWASP Top 10 기준 심층 분석 (API키, SQL인젝션, XSS, CSRF, 인증우회)
   - **성능 분석**: N+1 쿼리, 반복 API 호출, 메모리 누수, 동기 블로킹, 비효율 자료구조
   - **코드 품질**: 중복 코드, 타입힌트 누락, 부실 에러핸들링, 매직넘버, 긴 함수
7. **종합 리포트** -- 전체 발견 건수 + Critical/High 통합 목록 + 즉시 수정 Top 5

### Audit 출력 형식
```
코드 점검 결과
[!!] CRITICAL {N}건 | [!] HIGH {N}건 | [i] MEDIUM {N}건

[테스트] {passed}/{total} 통과 (커버리지: XX%)
[문법] {clean}/{total} 정상
[보안 - OWASP/CWE] {심각도별 발견사항}
[자동수정 제안] {Before/After 코드 블록}
[품질] TODO: {N}건, 미사용import: {N}건, bare except: {N}건
[의존성] 취약: {N}건, 미핀닝: {N}건
우선 수정 권장 Top 5: ...
```

---

## Mode 2: Review (트레이딩 봇 코드 리뷰)

1. **핵심 파일 확인** -- `references/bot-review-patterns.md` 참고
2. **5개 서브에이전트 병렬 실행** (한 번의 응답에서 동시 호출):
   - **Silent Failure**: 주문 실패 무시, 에러 삼킴, API 응답 미검증
   - **Race Condition**: 중복 포지션, SL/TP 동시 발생, 동시 실행 충돌
   - **Decimal Precision**: float 동등 비교, 정밀도 손실, 거래소 최소단위
   - **API Rate Limit**: enableRateLimit, 루프 내 과도한 호출, 재시도 로직
   - **Position Safety**: 포지션 크기 한도, 레버리지 최대값, 손절 누락, 잔고 초과
3. **종합 리포트 + 신뢰도 점수**

### Review 출력 형식
```
트레이딩 봇 코드 리뷰 결과
[1~5. 각 영역별 critical/major/minor 발견사항]
신뢰도 점수: XX/100
[즉시 수정 필요] (critical) ...
[개선 권장] (major + minor) ...
```

---

## Mode 3: Bugs (버그 헌팅)

1. **로컬 로그 스캔** -- `references/service-paths.md` 참고, 최근 24시간
2. **VPS 로그 스캔** -- SSH로 VPS 로그 확인
3. **에러 분류** -- CRITICAL / WARNING / INFO 등급 분류
4. **원인 분석** -- 스택트레이스, 소스코드, 패턴 분석, 인과관계 파악
5. **자동 수정** -- 가능한 건 Edit로 즉시 수정 + import 테스트
6. **3개 서브에이전트 병렬 실행** (한 번의 응답에서 동시 호출):
   - **로직 버그**: 거래 로직 오류, 엣지케이스, 상태머신, 조건문, 부동소수점
   - **에러 핸들링**: try/except 누락, silent failure, 리소스 정리, 로깅 누락
   - **데이터 무결성**: DB 불일치, 타입 불일치, 경계값, 날짜/시간, 동시성
7. **결과 보고**

### Bugs 출력 형식
```
버그 헌팅 결과
[로컬] 스캔: N개 로그 | CRITICAL: N건, WARNING: N건, INFO: N건
[VPS] 스캔: N개 로그 | CRITICAL: N건, WARNING: N건, INFO: N건
[수정] N건 자동 수정 | [미해결] N건 수동 조치 필요
--- 상세 내역 ---
{각 에러: 파일, 라인, 메시지, 원인, 조치/제안}
```

---

## 심각도 기준

| 심각도 | 기호 | 액션 |
|--------|------|------|
| **CRITICAL** | `[!!]` | 커밋 차단 권고 + 즉시 수정 필수 |
| **HIGH** | `[!]` | 경고 + 수정 제안 코드 포함 |
| **MEDIUM** | `[i]` | 정보성 안내 + 개선 권장 |
| **LOW** | `[-]` | 참고 정보 |

CRITICAL 1건 이상 시: 리포트 상단 경고 배너 + "해결 전 커밋/배포 비권장" 메시지.

## Gotchas (주의사항)

> 클로드가 반복적으로 실수하는 패턴. 실패할 때마다 여기에 추가.

- webhook secret 비교 시 `!=` 대신 `hmac.compare_digest()` 필수 (타이밍 공격 방지)
- 외부 데이터를 innerHTML로 삽입하면 XSS 취약 → textContent 또는 DOMPurify 사용
- APScheduler 동시 실행 가능 함수에 `asyncio.Lock()` 필수
- 시그널 N개 × fetch_ticker = N회 API 호출 → `fetch_tickers(symbols)` 배치 1회로 축소

## 완료 조건

```
Status: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
Details: {한 줄 설명}
```
