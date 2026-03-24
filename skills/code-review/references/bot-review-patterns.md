# 트레이딩 봇 리뷰 패턴

Review 모드에서 사용하는 핵심 파일, 검색 패턴, 심각도 기준.

---

## 핵심 참조 파일

| 파일 | 역할 |
|------|------|
| `signals/exchange.py` | ExchangeClient (ccxt Binance Futures, 재시도 로직) |
| `trading/executor.py` | TradeExecutor (주문 실행, SL/TP, 포지션 관리) |
| `trading/risk_manager.py` | RiskManager (잔고/포지션/손실 한도 체크) |
| `config/settings.py` | 리스크 관련 설정값 |
| `main.py` | 스캔 간격, 동기화 간격, 스케줄링 |

---

## 5개 분석 영역 상세 패턴

### 1. Silent Failure

주문 실패를 무시하거나 에러를 삼키는 코드.

**검색 패턴:**
```python
# try/except에서 에러를 무시하는 패턴
except.*:[\s]*pass
except Exception.*:[\s]*pass

# API 응답 체크 없이 진행
# - fetch_balance(), fetch_positions() 반환값 검증 누락
# - create_market_order() 응답의 'id', 'filled', 'status' 미확인

# 빈 응답 / None 체크 누락
# - .get() 후 None 체크 없이 float() 변환
# - 빈 리스트/딕셔너리 반환 시 호출부 체크 누락
```

**핵심 위치:**
- `trading/executor.py` -- close_position()의 `except: pass` (SL/TP 취소 실패 무시)
- `trading/executor.py` -- calculate_position_size()의 정밀도 폴백 무시
- 모든 `.py` 파일의 bare except 패턴

### 2. Race Condition

비동기 주문 처리에서 경쟁 조건과 중복 주문 가능성.

**검색 패턴:**
```python
# 동시 시그널 처리 시 중복 포지션
# - execute_signal() 호출 사이 포지션 체크 갭
# - check_can_trade()와 execute_signal() 사이 상태 변경

# SL/TP 주문과 수동 청산 동시 발생
# - close_position()에서 cancel_all_orders() 실패 시 잔존 주문

# sync_trade_positions()와 execute_signal() 동시 실행
# - 포지션 상태 읽기/쓰기 충돌
```

**핵심 위치:**
- `trading/executor.py` -- execute_signal(), close_position()
- `trading/risk_manager.py` -- check_can_trade() (포지션 체크 -> 주문 사이 갭)
- `main.py` -- scheduled_scan(), sync_trade_positions() 스케줄링

### 3. Decimal Precision

부동소수점 비교와 정밀도 손실 가능성.

**검색 패턴:**
```python
# float 동등 비교 (==, !=)
# - price_risk == 0
# - filled == 0

# 정밀도 손실 가능 연산
# - float() 변환 시 정밀도 손실
# - round() 사용 시 거래소 최소단위와 불일치

# 거래소 최소단위 미준수
# - amount_to_precision() 미사용 경로
# - price_to_precision() 미적용
```

**핵심 위치:**
- `trading/executor.py` -- calculate_position_size(), execute_signal()
- `signals/exchange.py` -- fetch_ticker() 가격 처리
- `analytics/` -- PnL 계산 정밀도

### 4. API Rate Limit

API 호출 빈도와 재시도 로직의 적정성.

**검색 패턴:**
```python
# ccxt enableRateLimit 설정 확인
# - exchange.py: enableRateLimit=True
# - executor.py: enableRateLimit=True

# 루프 내 과도한 API 호출
# - fetch_top_volume_coins(): load_markets() + fetch_tickers()
# - scheduled_scan()에서 코인별 반복 호출

# 재시도 로직 적정성
# - exchange.py: _retry() -- 지수 백오프 (1, 2, 4초)
# - executor.py: 재시도 로직 없음 (ccxt 의존)
# - 429 에러 대응 미비

# 동시 인스턴스 API 키 공유
# - ExchangeClient와 TradeExecutor가 별도 ccxt 인스턴스
# - 각각의 rate limit 독립 카운팅 -> 합산 초과 가능
```

**핵심 위치:**
- `signals/exchange.py` -- _retry(), fetch_top_volume_coins()
- `trading/executor.py` -- ccxt 설정
- `main.py` -- 스캔 간격, 동기화 간격

### 5. Position Safety

포지션 크기, 레버리지, 손절 설정의 안전성.

**검색 패턴:**
```python
# 포지션 크기 한도
# - calculate_position_size(): RISK_PER_TRADE_PCT 기반이지만 절대 한도 없음
# - 잔고 대비 최대 비율 체크 누락

# 레버리지 최대값
# - set_leverage() 실패 시 warning만 -> 이전 설정값 유지 위험
# - DEFAULT_LEVERAGE 상한 검증 없음

# 손절 설정 누락
# - SL 주문 실패 시 포지션만 열린 상태
# - TP 주문 실패 시에도 SL만 있는 상태 허용

# 잔고 초과 주문
# - free_balance 기반이지만 주문 시점 간 잔고 변동 미고려
# - 여러 시그널 동시 처리 시 잔고 중복 사용
```

**핵심 위치:**
- `trading/executor.py` -- calculate_position_size(), execute_signal()
- `trading/risk_manager.py` -- check_can_trade()
- `config/settings.py` -- 리스크 관련 설정값

---

## 심각도 기준

| 심각도 | 기준 | 예시 |
|--------|------|------|
| **critical** | 자금 손실 또는 포지션 통제 불능 위험 | naked position, 이중 주문, 무한 레버리지 |
| **major** | 운영 장애 또는 잠재적 자금 손실 | 에러 무시, 정밀도 오류, rate limit 초과 |
| **minor** | 코드 품질 또는 유지보수 문제 | 로깅 부족, 하드코딩 값, 미사용 변수 |

---

## 신뢰도 점수 산정

100점 기준 감점:
- critical 발견: **-15점/건**
- major 발견: **-5점/건**
- minor 발견: **-1점/건**
- 최소 0점
