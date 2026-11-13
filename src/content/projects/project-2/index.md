---
title: "시니어희망연구소 (DL-UP · phonescam) 실무 개발 및 운영"
description: "기존 서비스(dlup)에 Next.js 기반 보이스피싱 대응 평가(phonescam)를 통합하고 DB·평가 상태 머신·인프라 트러블슈팅을 해결한 실무 프로젝트"
date: "2026-10-30"
category: "main"
role: "서비스 연구개발팀"
stack: ["Spring Boot / Java", "Next.js", "PostgreSQL / MyBatis", "MediaPipe", "Nginx / rsync"]
demoURL: "https://dl-up.com/vp/demo"
---

## 1. 프로젝트 개요 (Overview)

- **진행 기간 / 소속:** `2026.09 ~ 2026.10` / 시니어희망연구소 (서비스 연구개발팀)
- **핵심 역할:** 기존 디지털 역량 플랫폼(`dlup`)에 `Next.js` 기반 보이스피싱 대응 평가 서비스(`phonescam`)를 통합 개발하고, DB 스키마 정비·백엔드 평가 로직·모바일 UX·운영 인프라 전반을 트러블슈팅하며 실서비스 배포를 운영했습니다.
- **주요 구현 범위:** 보이스피싱 대응 평가 통합 및 API 구축, `MediaPipe` 기반 표정·심박수(`rPPG`) 탐지 PoC 연동, ESG 대시보드, 로컬 `Gradle`(`9080`) / 운영(`9082`) 서버 및 `rsync` QR 데모 배포

---

## 2. 핵심 트러블슈팅 및 엔지니어링 해결 기록

### 2.1 DB 스키마 마이그레이션 및 도메인 데이터 격리
- **로컬·운영 DB 스키마 불일치 멱등 복구:** `CohortMapper` 가 참조하는 `cohorts.manager_id`, `room_no`, `courses.project_code`, `attendance_records` 등이 로컬 DB에 누락되던 문제를 운영 DB 스키마와 대조해 `migrate_multi_domain_v1.sql` 과 `SchemaInitializer` 에 멱등 DDL로 반영했습니다.
- **1기수 다과목 응시 `ON CONFLICT` 및 이중 집계 해결:** `test_results` 의 2컬럼 유니크(`enrollment_id`, `test_type`)로 인해 동일 수강생의 디지털·보이스피싱 복수 응시가 충돌하던 문제를 3컬럼 유니크(`enrollment_id`, `domain_code`, `test_type`)로 전환하고, `CohortMapper.xml` 집계를 `COUNT(DISTINCT tr.enrollment_id)` 기준으로 교정했습니다.
- **통계 뷰 격리 & 기동 락/권한(`42501`) 방어:** `mv_dashboard_kpi`, `mv_dong_stats`, 교육생 포털이 보이스피싱·강사 자가응시·동명이인 점수를 혼입하던 문제를 `v_test_results_student` (`DIGITAL + ROLE_STUDENT`) 및 `생년월일` 교차 검증으로 격리했습니다. 또한 기동 시 소유주 충돌로 `ALTER TABLE` 이 연쇄 실패하던 문제를 `columnExists`/`indexExists` 체크 + `lock_timeout = '5s'` 로 격리하고 레거시 `fn_refresh_stats_views()` 오류를 보완했습니다.

### 2.2 백엔드 평가 상태 머신·리포트·Spring Boot 4.0 호환성
- **사전/사후 평가 임의 `POST` 승격 버그 해결:** 과거 미완료 이력이 남았을 때 사전평가 선택이 강제로 `POST`(사후)로 계산되던 문제를 15문항 최종 완료 시점에만 저장하도록 바꾸고, `PRE_REQUIRED` / `PRE_ALREADY_COMPLETED` 상태 머신을 도입해 응시 순서를 강제했습니다.
- **출석부·리포트 조인 교정 및 맥락별 차등 채점:** `ReportService` 의 `organizations -> facilities` 조인과 활성 필터(`is_active = true`) 누락을 복구하고, `/admin/result` 도메인 필터 연동과 함께 단순 차단(`SAFE`)보다 공식 검증(`VERIFY`)·조기 종료·악성앱/원격제어 권한 차단을 세분화해 채점 왜곡을 바로잡았습니다.
- **Spring Boot 4.0.4 Jackson 3 마이그레이션:** Jackson 3 전환에 따른 `com.fasterxml.jackson.databind` 컴파일 오류를 `tools.jackson.databind.ObjectMapper` 경로로 교체해 해결했습니다.

### 2.3 프론트엔드(`Thymeleaf` · `Next.js`) 모바일 UX·보안 강화
- **iOS Safari viewport 및 말풍선 폭 흔들림 해결:** `100dvh` 기반 미세 스크롤과 iOS 모서리 곡률 가림 현상을 `visualViewport.height` 1:1 고정 및 하단 가상 네비게이션 바 제거로 해결하고, 연속 메시지 수신 시 말풍선 폭이 재계산되던 현상을 고정 폭 컨테이너로 안정화했습니다.
- **체험 플로우 정교화 및 폐쇄망 에셋 내장:** 메시지 점 세 개(`⋮`) 클릭 즉시 통과되던 버그를 바텀시트(`차단 및 신고하기`/`대화방 나가기`) 선택 필수화로 수정하고 `/vp/demo` 뱃지를 분리했습니다. 외부 CDN 장애에 대비해 벤더 JS/CSS와 Pretendard 폰트를 `static/vendor/` 에 내장했으며, `/sandbox` 초기 권한 가드(`ROLE_ADMIN`)와 `QrCodeService` ZXing 여백 정규화를 적용했습니다.

### 2.4 네트워크·인프라·빌드 환경 분리
- **포트·프록시·HTTPS 헤더 정비:** 공용 와이파이 AP 격리 환경 우회 및 `3002` 포트를 점유하던 좀비 `next-server` 프로세스를 정리했습니다. 또한 `.next/routes-manifest.json` 에 빌드 시점 API 포트가 고정되는 문제에 대응해 `build:prod`(`9082`) / `build:local`(`9080`) 스크립트를 분리하고, `application.yaml` 에 `forward-headers-strategy: native` 를 추가해 Nginx 뒤 Tomcat의 `request.isSecure()` 오판을 해결했습니다.
