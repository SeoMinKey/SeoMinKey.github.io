---
title: "아두이노 지문인식 토르 망치 (Thor's Hammer) — 생체인식 전자석 제어"
description: "지문 인식 센서와 릴레이 모듈·LED 스트립·리미트 스위치를 결합해 등록된 지문으로만 잠금을 해제하는 아두이노 기반 하드웨어 인터랙션 프로젝트"
date: "2022-07-01"
category: "side"
role: "하드웨어 · 임베디드 개발 · 시연 (트레셋)"
stack: ["Arduino", "Fingerprint Sensor", "Relay Module", "LED Strip", "Limit Switch"]
repoURL: "https://github.com/microschool-kr/Arduino-ThorHammer"
demoURL: "https://youtu.be/RFr6hpAK1lU"
---

## 1. 프로젝트 개요

- **목표:** 영화 속 '묠니르(토르의 망치)'처럼 지정된 사용자(등록된 지문)만 잠금을 해제해 들어 올릴 수 있는 체험형 하드웨어 소품 및 교육 키트 구현
- **시연 영상:** [YouTube 시연 영상 보기](https://youtu.be/RFr6hpAK1lU)
- **GitHub Repository:** [microschool-kr/Arduino-ThorHammer](https://github.com/microschool-kr/Arduino-ThorHammer)

---

## 2. 하드웨어 핀맵 & 구성

| 핀 번호 | 연결 모듈 | 역할 |
| :--- | :--- | :--- |
| `Digital 2, 3` | 지문 인식 모듈 (SoftwareSerial) | 사용자 지문 스캔 및 ID 매칭 |
| `Digital 4` | 리미트 스위치 (`Limit Switch`) | 망치 거치/들어올림 물리 상태 감지 |
| `Digital 5` | LED 스트립 (`LED Strip`) | 인증 대기·성공·거부 상태 시각 피드백 |
| `Digital 9` | 릴레이 모듈 (`Relay Module`) | 고전류 잠금 장치(전자석/구동부) 전원 스위칭 |

---

## 3. 구현 워크플로우

1. **지문 등록 펌웨어 (`enroll`):** 시리얼 모니터를 통해 관리자/사용자 지문 ID를 센서 내부 메모리에 사전 등록.
2. **메인 제어 펌웨어 (`fingerprint_thor_hammer`):** 리미트 스위치 입력과 지문 매칭 결과를 조합해, 등록된 지문이 인증되었을 때만 릴레이를 차단/해제하고 LED 스트립 점등 시퀀스 실행.
