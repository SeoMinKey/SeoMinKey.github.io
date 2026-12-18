---
title: "아두이노 서보모터 7-세그먼트 디지털 시계 (Servo Clock)"
description: "RTC 실시간 시계 모듈과 다수의 서보모터·3D 프린팅 파츠를 결합해 기계식 7-세그먼트 숫자로 시간을 표시하는 키네틱 IoT 시계 프로젝트"
date: "2022-08-03"
category: "side"
role: "하드웨어 · 기구 조립 · 임베디드 개발 (트레셋)"
stack: ["Arduino", "Servo Motor", "RTC Module", "3D Printing", "Circuit Design"]
repoURL: "https://github.com/microschool-kr/Arduino-ServoClock"
demoURL: "https://youtu.be/I7pgPdZ11HE"
---

## 1. 프로젝트 개요

- **목표:** 전자식 FND 디스플레이 대신, **3D 프린팅으로 제작한 물리적 세그먼트 날개**를 서보모터로 회전시켜 디지털 숫자를 표현하는 기계식 시계 제작
- **시연 영상:** [YouTube 시연 영상 보기](https://youtu.be/I7pgPdZ11HE)
- **GitHub Repository:** [microschool-kr/Arduino-ServoClock](https://github.com/microschool-kr/Arduino-ServoClock)

---

## 2. 시스템 구성 및 구현 내용

- **실시간 시간 동기화 (`RTC Module`):** 전원이 꺼져도 시간을 유지하는 RTC(Real-Time Clock) 모듈을 아두이노와 연동해 현재 시·분 데이터를 정확히 읽어옵니다.
- **기계식 7-세그먼트 제어 (`Servo Motor`):** 각 숫자(`0~9`)에 대응하는 7개 세그먼트의 ON/OFF 각도를 매핑하고, 분 단위 변화 시 해당 서보모터를 순차 회전시켜 숫자를 전환합니다.
- **하드웨어·기구 통합:** 레포지토리 내 `3D Print Files`, `회로도.png`, `재단표.jpg` 등 기구 출력물부터 배선·펌웨어까지 재현 가능한 교육 키트 형태로 패키지화했습니다.
