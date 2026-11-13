---
title: "Log-Like: AST 기반 AI 디버깅 기록 IDE 익스텐션"
description: "개발 중 발생하는 에러와 디버깅 맥락을 AST(추상 구문 트리) 기반 코드 분석과 로컬 LLM(Ollama)으로 자산화하는 VS Code 확장 툴"
date: "2026-11-05"
category: "main"
role: "팀 리드 · 백엔드 담당"
stack: ["AST", "FastAPI / Python", "Ollama (Local LLM)", "SQLite / WAL", "Docker · VS Code Extension"]
repoURL: "https://github.com/KNU-CapstoneDesignOrg/Log_Like"
demoURL: "https://marketplace.visualstudio.com/items?itemName=knu-loglike.loglike-vscode-extension"
---

## 1. 문제 정의 및 핵심 설계 (Overview & Architecture)

- **진행 기간 / 역할:** `2026.03 ~ 2026.11` (캡스톤디자인 졸업작품) / **팀 리드 · 백엔드 담당**
- **해결하려던 문제:** 개발 중 발생하는 에러와 해결 맥락은 휘발되기 쉬우며, 단순 문자열 검색만으로는 변수명이나 구조가 다른 유사 디버깅 사례를 찾기 어렵습니다.
- **담당 설계:** 백엔드 API 아키텍처 설계, 단순 텍스트 비교를 넘어선 AST(추상 구문 트리) 기반 코드 구조 분석 및 유사 사례 검색 로직, 로컬 AI 연동용 `Docker` 환경 세팅 및 UI/UX

---

## 2. 핵심 트러블슈팅 기록 (Git 커밋 & 디버깅 로그 기반)

### 2.1 백엔드 & 로컬 LLM(`Ollama`) 통신 안정화
1. **Ollama HTTP 500 `unexpected EOF` (메모리 OOM) 해결 (`backend/routers/ai.py`):**
   - **원인:** VS Code 터미널 출력의 ANSI 제어 문자와 긴 소스코드·과거 사례가 동시에 프롬프트에 주입되어 로컬 LLM(`qwen2.5-coder:1.5b`)의 가용 메모리를 초과하고 `format: 'json'` 문법 제약 샘플러가 충돌했습니다.
   - **해결:** `clean_terminal_noise()` 정규식 파서로 OSC/CSI ANSI 이스케이프 시퀀스를 사전 제거하고, 컨텍스트 길이 상한(에러 로그 800자, 코드 800자, 사례 2건) 및 `num_ctx` (`1024` → 실패 시 `768` 재시도)를 경량화한 뒤 최종 정규식 폴백 파서를 구현했습니다.
2. **멀티 컨테이너 간 Ollama 연결 실패(`connection refused`) 해결:**
   - **원인:** Docker Compose DevContainer(`workspace`)와 백엔드 컨테이너(`api-server`), 사용자 로컬 배포 환경마다 Ollama 호스트 경로가 달랐습니다.
   - **해결:** `workspace:11434` → `OLLAMA_BASE_URL` → `host.docker.internal:11434` → `127.0.0.1` 순으로 1.5초 핑(`/api/tags`)을 수행해 살아있는 엔드포인트를 자동 탐색·캐싱하는 `get_ollama_base_url` 브릿지를 구현했습니다.

### 2.2 데이터베이스 & 대용량 성능 최적화
3. **1,300+ 세션 대시보드 N+1 쿼리 프리징 해소 (`sessions.py`, `Dashboard.jsx`):**
   - **원인:** 프론트엔드가 세션 목록 조회 후 세션 ID마다 `GET /api/v1/sessions/{id}/nodes` 를 반복 호출해 1,300건 이상 누적 시 화면 프리징과 종료 지연이 발생했습니다.
   - **해결:** 백엔드 SQL을 `LEFT JOIN nodes` + `COUNT(n.id) AS node_count` 단일 쿼리 집계로 전환하고, 프론트엔드에 언마운트 시 진행 중인 비동기 요청을 즉시 중단하는 `cancelCountsRef` 취소 플래그를 도입했습니다.
4. **SQLite 동시 쓰기 충돌(`database is locked`) 해결 (`database.py`, `migrations.py`):**
   - **해결:** 기본 `DELETE` 저널 모드에서 연속 터미널 이벤트·노드 CRUD 경합이 나던 문제를 모든 SQLite 커넥션에 `PRAGMA journal_mode = WAL`, `busy_timeout = 30000`, `synchronous = NORMAL` 및 `try...finally: conn.close()` 패턴을 강제해 동시성을 확보했습니다.

### 2.3 VS Code Extension & DevContainer 실행 격리
5. **익스텐션 활성화 실패(`loglike.openGraph not found`) & 포트 충돌 방어:**
   - **해결:** `activate()` 초반 백엔드 헬스체크 실패 시 커맨드 등록까지 도달하지 못하던 문제를 해결하기 위해 `openGraph` 등 핵심 명령어 등록을 `activate()` 최상단으로 이동하고, 헬스체크·터미널 리스너를 `try-catch` 로 격리하며 `.devcontainer` 의 중복 `8000` 포트 포워딩을 제거했습니다.
6. **Pylance 언어 서버 `write EPIPE` 크래시 해결:**
   - **해결:** `backend/chroma_db` 내 수천 개 벡터 파일과 `node_modules` 인덱싱으로 인한 메모리 고갈을 막기 위해 `pyrightconfig.json` 과 `.devcontainer` 에서 `diagnosticMode: "openFilesOnly"` 및 제외 경로를 지정했습니다.
7. **F5 디버깅 및 터미널 에러 감지 순서 재설계:**
   - **해결:** `.vscode/launch.json` 의 `--profile-temp` 옵션을 제거하고, 터미널 실패 핸들러가 *기존 활성 세션 존재 여부*에 묶여 첫 에러를 놓치던 구조를 개선해 즉시 사용자 알림 팝업을 띄운 뒤 `[시작]` 클릭 시 세션을 생성/조회하도록 바꿨습니다.

### 2.4 Webview 라우팅 & 멀티 아키텍처 CI/CD
8. **VS Code Webview `BrowserRouter` 깨짐 & Apple Silicon Docker 호환:**
   - **해결:** `vscode-webview://` 커스텀 스킴에서 작동하지 않던 `BrowserRouter` 를 `isVsCodeWebview()` 런타임 분기 기반 `MemoryRouter` 로 전환하고, GitHub Actions 워크플로우(`.github/workflows/docker-backend.yml`)에 `linux/arm64` 멀티 아키텍처 도커 빌드를 추가해 macOS M1/M2 환경 호환성을 확보했습니다.

---

## 3. 배포 및 산출물 (Outcome)

- `VS Code Marketplace` 정식 익스텐션 배포 완료
- 로컬 LLM + AST 분석 + SQLite WAL + 멀티 아키텍처 Docker 환경까지 재현 가능한 올인원 디버깅 자산화 툴 완결
