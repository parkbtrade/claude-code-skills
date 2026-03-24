# Claude Code Skills Pack

> **Claude Code를 프로덕션 레벨로 쓰는 법** — 실전에서 검증된 스킬 시스템

[English](#english) | [한국어](#한국어)

---

## 한국어

### 이게 뭔가요?

Claude Code의 **스킬(Skills)**은 `/command` 형태로 호출하는 자동화된 워크플로우입니다.
반복되는 작업 패턴을 구조화된 SOP(Standard Operating Procedure)로 만들어,
Claude가 일관되고 높은 품질로 작업을 수행하게 합니다.

**스킬 없는 Claude Code:**
- 매번 같은 지시를 반복
- 결과 품질이 들쭉날쭉
- 복잡한 작업에서 단계를 빠뜨림

**스킬 있는 Claude Code:**
- `/build 로그인 기능` 한 줄로 5단계 파이프라인 실행
- `/code-review --audit` 으로 OWASP 기반 보안 감사
- `/health` 로 서버 상태 자동 점검

### 포함된 스킬 (10개 무료)

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| **Build** | `/build` | 5단계 개발 파이프라인 (질문→계획→실행→검증→완료) |
| **Code Review** | `/code-review` | 3모드 통합 리뷰 (감사/리뷰/버그헌팅) |
| **Health** | `/health` | 시스템 헬스체크 (Quick/Full 모드) |
| **Checkpoint** | `/checkpoint` | 작업 상태 저장/복원/비교 |
| **Decide** | `/decide` | 구조화된 의사결정 (장단점 매트릭스 + 과거결정 참조) |
| **Skill Craft** | `/skill-craft` | 새 스킬 생성 + 반복패턴 자동감지 |
| **Wrap Up** | `/wrap-up` | 세션 피드백을 스킬에 자동 반영 |
| **Work Prep** | `/work-prep` | 세션 시작 시 컨텍스트 자동 수집 |
| **Session Learner** | `/session-learner` | 세션 종료 시 학습 캡처 + 메모리 업데이트 |
| **Agent Router** | `/agent-router` | 요청을 최적 에이전트/스킬에 자동 라우팅 |

### 설치 방법

```bash
# 1. 리포 클론
git clone https://github.com/parkbtrade/claude-code-skills.git

# 2. 스킬 폴더 복사
cp -r claude-code-skills/skills/* ~/.claude/skills/

# 3. 끝! Claude Code에서 바로 사용
# /build 새 기능 만들어줘
# /code-review --audit
# /health --quick
```

### 스킬 구조

각 스킬은 아래 구조를 따릅니다:

```
~/.claude/skills/
├── build/
│   └── SKILL.md          # 스킬 정의 (트리거, 단계, 출력 형식)
├── code-review/
│   ├── SKILL.md
│   └── references/       # 참조 문서 (체크리스트, 템플릿 등)
└── ...
```

`SKILL.md`의 frontmatter에서 트리거 키워드, 허용 도구, 모델 등을 정의합니다.

### Pro Pack (풀 팩)

무료 10개가 마음에 드셨다면, **Pro Pack**에는 더 많은 것이 있습니다:

| | 무료 | Pro Pack |
|---|---|---|
| 스킬 | 10개 | **49개** |
| 에이전트 | - | **14개** |
| 훅 | - | **14개** |
| 설치 가이드 | 기본 | **상세 가이드 + 추천 조합** |
| 가격 | 무료 | **$49 (일회성)** |

**포함된 추가 스킬 예시:**
- `brainstorming` — 구현 전 창의적 탐색
- `systematic-debugging` — 체계적 디버깅 프레임워크
- `test-driven-development` — TDD 자동 파이프라인
- `verification-engine` — 작업 완료 전 자동 검증
- `context-architect` — AI 맥락 설계
- 그 외 30+ 개...

**포함된 에이전트 (14개):**
- `architect` — 소프트웨어 아키텍처 분석
- `code-reviewer` — 보안/성능/품질 분석
- `tester` — 테스트 자동 작성/실행
- `security-reviewer` — 보안 취약점 탐지
- 그 외 10개...

**포함된 훅 (14개):**
- `auto-pycompile` — Python 파일 저장 시 자동 컴파일 체크
- `security-edit-detect` — 보안 관련 파일 수정 감지
- `output-secret-filter` — 시크릿 출력 자동 필터링
- 그 외 11개...

👉 **[Pro Pack 구매하기 (Gumroad)](https://gumroad.com/l/claude-code-pro-skills)**

---

## English

### What is this?

Claude Code **Skills** are automated workflows invoked via `/command`.
They turn repeating work patterns into structured SOPs (Standard Operating Procedures),
so Claude performs tasks consistently and at high quality.

**Without Skills:**
- Repeat the same instructions every time
- Inconsistent output quality
- Miss steps in complex tasks

**With Skills:**
- `/build login feature` — runs a 5-stage pipeline
- `/code-review --audit` — OWASP-based security audit
- `/health` — automated server health check

### Included Skills (10 Free)

| Skill | Command | Description |
|-------|---------|-------------|
| **Build** | `/build` | 5-stage dev pipeline (ask→plan→execute→verify→done) |
| **Code Review** | `/code-review` | 3-mode review (audit/review/bug-hunt) |
| **Health** | `/health` | System health check (Quick/Full mode) |
| **Checkpoint** | `/checkpoint` | Save/restore/diff work state |
| **Decide** | `/decide` | Structured decision-making with pros/cons matrix |
| **Skill Craft** | `/skill-craft` | Create new skills + auto-detect patterns |
| **Wrap Up** | `/wrap-up` | Auto-apply session feedback to skills |
| **Work Prep** | `/work-prep` | Auto-collect context at session start |
| **Session Learner** | `/session-learner` | Capture learnings at session end |
| **Agent Router** | `/agent-router` | Auto-route requests to optimal agent/skill |

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/parkbtrade/claude-code-skills.git

# 2. Copy skills to Claude Code
cp -r claude-code-skills/skills/* ~/.claude/skills/

# 3. Done! Use in Claude Code immediately
# /build create a new feature
# /code-review --audit
# /health --quick
```

### Pro Pack (Full Pack)

If you like the free 10, the **Pro Pack** has much more:

| | Free | Pro Pack |
|---|---|---|
| Skills | 10 | **49** |
| Agents | - | **14** |
| Hooks | - | **14** |
| Setup Guide | Basic | **Detailed + recommended combos** |
| Price | Free | **$49 (one-time)** |

👉 **[Buy Pro Pack on Gumroad](https://gumroad.com/l/claude-code-pro-skills)**

---

## Contributing

Issues and PRs welcome! If you've built a useful skill, share it.

## License

MIT — see [LICENSE](LICENSE)
