# OWASP Top 10 + CWE Top 25 체크리스트

Audit 모드에서 Step 3(보안 체크)에 사용하는 상세 패턴 및 수정 가이드.

---

## OWASP Top 10

### A01: 접근 제어 취약점
- 인증 없는 API 엔드포인트 검색
- 관리자 기능 접근 제어 확인
- grep 패턴:
  ```
  @app\.route.*methods.*POST
  @app\.route.*admin
  ```

### A03: 인젝션
- **SQL 인젝션**: raw SQL 문자열 포맷팅 (f-string, .format(), %)
  ```bash
  grep -rnE '(f".*SELECT|f".*INSERT|f".*UPDATE|f".*DELETE|\.format\(.*SELECT)' --include="*.py" --exclude-dir=venv
  ```
- **명령 인젝션**: os.system(), subprocess with shell=True
  ```bash
  grep -rnE '(os\.system\(|subprocess\.(call|run|Popen)\(.*shell\s*=\s*True)' --include="*.py" --exclude-dir=venv
  ```
- **템플릿 인젝션**: 사용자 입력의 직접 렌더링

### A05: 보안 설정 오류
- .env 파일 gitignore 여부
- DEBUG=True 프로덕션 노출
- CORS 설정: `allow_origins=["*"]`
- grep 패턴:
  ```bash
  grep -rnE '(DEBUG\s*=\s*True|allow_origins.*\*|CORS\(.*origins)' --include="*.py" --exclude-dir=venv
  ```

### A07: API 키 / 시크릿 노출
- 하드코딩된 API 키 패턴:
  ```bash
  grep -rnE "(api_key\s*=\s*['\"][^'\"]{3,}|secret\s*=\s*['\"][^'\"]{3,}|password\s*=\s*['\"][^'\"]+|token\s*=\s*['\"][A-Za-z0-9]{10,})" --include="*.py" --exclude-dir=venv
  ```
- .env git 추적 여부: `git ls-files | grep -i env`
- 커밋 히스토리 시크릿: `git log -p --all -S "api_key" -- "*.py" | head -50`

### A08: 소프트웨어/데이터 무결성
- 의존성 취약점: `pip audit`
- requirements.txt 버전 고정 여부 (== vs >= vs ~)

### A09: 로깅/모니터링 부족
- 중요 작업(거래, 인증)의 로깅 여부
- 에러 핸들링 누락: bare except, pass
  ```bash
  grep -rnE '(except\s*:|except\s+Exception.*:\s*$)' --include="*.py" --exclude-dir=venv
  ```

---

## CWE Top 25 패턴

### CWE-79: XSS (Cross-Site Scripting)
- **심각도**: HIGH
- grep 패턴:
  ```bash
  grep -rnE '(innerHTML|dangerouslySetInnerHTML|\.html\(|render_template_string)' --include="*.py" --include="*.js" --include="*.ts" --exclude-dir=venv --exclude-dir=node_modules
  ```
- 사용자 입력을 escape 없이 HTML에 삽입하는 패턴
- **자동수정**: `markupsafe.escape()` 또는 `html.escape()` 래핑

### CWE-89: SQL Injection
- **심각도**: CRITICAL
- grep 패턴:
  ```bash
  grep -rnE '(f".*SELECT|f".*INSERT|f".*UPDATE|f".*DELETE|\.format\(.*SELECT|".*SELECT.*"\s*\+)' --include="*.py" --exclude-dir=venv
  ```
- f-string, .format(), + 연산자를 사용한 SQL 문 조합
- **자동수정**:
  - Before: `cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")`
  - After: `cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))`
  - SQLAlchemy: `session.execute(text("SELECT ... WHERE id = :id"), {"id": user_id})`

### CWE-798: 하드코딩된 자격증명
- **심각도**: CRITICAL
- grep 패턴:
  ```bash
  grep -rnE '(password\s*=\s*["\x27][^"\x27]{3,}|secret\s*=\s*["\x27][^"\x27]{3,}|api_key\s*=\s*["\x27][^"\x27]{3,}|token\s*=\s*["\x27][A-Za-z0-9]{10,})' --include="*.py" --exclude-dir=venv
  ```
- **자동수정**:
  - Before: `api_key = "sk-abc123..."`
  - After: `api_key = os.environ.get("API_KEY")`
  - .env에 `API_KEY=sk-abc123...` 추가 권장

### CWE-22: Path Traversal
- **심각도**: HIGH
- grep 패턴:
  ```bash
  grep -rnE '(os\.path\.join\(.*request|os\.path\.join\(.*user_input|open\(.*request|Path\(.*request)' --include="*.py" --exclude-dir=venv
  ```
- 사용자 입력을 직접 파일 경로에 사용하는 패턴
- **자동수정**: `os.path.realpath()` + 기본 경로 검증
  - Before: `open(os.path.join(base_dir, user_input))`
  - After: `safe_path = os.path.realpath(os.path.join(base_dir, user_input)); assert safe_path.startswith(os.path.realpath(base_dir))`

### CWE-502: 안전하지 않은 역직렬화
- **심각도**: HIGH
- grep 패턴:
  ```bash
  grep -rnE '(pickle\.loads|pickle\.load\(|yaml\.load\((?!.*SafeLoader)|marshal\.loads|shelve\.open)' --include="*.py" --exclude-dir=venv
  ```
- pickle, yaml.load (SafeLoader 없이), marshal 등
- **자동수정**:
  - `pickle.loads()` -> `json.loads()` (가능한 경우)
  - `yaml.load(f)` -> `yaml.safe_load(f)`

---

## 심각도 게이트 테이블

| 심각도 | 액션 | 기호 | 자동수정 |
|--------|------|------|----------|
| **CRITICAL** | 커밋 차단 권고 + 즉시 수정 필수 | `[!!]` | 강력 권고, 수정 코드 제공 |
| **HIGH** | 경고 + 수정 제안 코드 포함 | `[!]` | 구체적 수정 코드 제안 |
| **MEDIUM** | 정보성 안내 + 개선 권장 | `[i]` | 개선 방향 안내 |
| **LOW** | 참고 정보 | `[-]` | 선택적 |

CRITICAL 1건 이상 시:
- 최종 리포트 상단 경고 배너
- "CRITICAL 이슈 해결 전 커밋/배포를 권장하지 않습니다"
- 각 CRITICAL 이슈에 구체적 수정 코드 블록

---

## 자동수정 규칙 엔진

1. **발견 -> 분류**: CWE 번호 + 심각도 태깅
2. **수정안 생성**: 패턴별 사전 정의된 수정 템플릿 적용
3. **diff 출력**: 수정 전후 코드를 diff 형태로 표시
4. **적용 확인**: 사용자에게 수정 적용 여부 확인 (CRITICAL은 강력 권고)

자동수정 우선순위:
- CRITICAL (CWE-89, CWE-798) -> 즉시 수정 강력 권고, 커밋 차단 권고
- HIGH (CWE-79, CWE-22, CWE-502) -> 경고 + 구체적 수정 코드 제안
- MEDIUM -> 정보성 안내 (개선 권장)
