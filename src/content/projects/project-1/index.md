---
title: "ODROID-H3 기반 홈 IoT 테스트베드 & 엣지 비전 AI"
description: "SmartThings 클라우드 의존성을 제거한 Home Assistant 로컬 1-Tier 인프라 및 OpenVINO YOLO11n 어항 엣지 비전 AI 통합 테스트베드"
date: "2026-12-18"
category: "main"
role: "System & IoT Architect"
stack: ["ODROID-H3", "Ubuntu / Docker", "Home Assistant / Z2M", "OpenCV / OpenVINO YOLO11n", "FastAPI"]
repoURL: "https://github.com/SeoMinKey/fish-vision"
---

## 1. 문제 정의 (Problem)

- 상용 스마트홈 플랫폼(`SmartThings` 등)의 클라우드 종속성과 폐쇄적인 자동화 제약을 벗어나, 직접 통제 가능한 리눅스 엣지 서버 기반의 로컬 관제 환경을 구축하고자 했습니다.
- `Zigbee`, `Matter`, `Wi-Fi`, `IR` 등 서로 다른 프로토콜을 사용하는 가정 내 모든 기기를 단일 체계로 통합하고, `Python` 스크립트와 홈 자동화로 확장 가능한 테스트베드를 설계했습니다.

---

## 2. 시스템 아키텍처 (HW · Bridge · Infra)

- **Hardware:** `ODROID-H3` (Intel Celeron N5105 / x86_64 무소음 팬리스 세팅), NVMe 128GB SSD, `Sonoff Dongle-E` (Zigbee 코디네이터), 지그비 온습도·조명·IR 송신기(`TS1201`), Matter 스마트 전구
- **Bridge & IoT:** `Docker` 기반 `Home Assistant`, `Zigbee2MQTT`, `Mosquitto MQTT`, `python-matter-server`, `SmartIR` 커스텀 컴포넌트, `Apple HomeKit Bridge`
- **System Infra & Security:** `Ubuntu Server 24.04 LTS`, `Portainer`, `Cockpit`, `Nginx Proxy Manager` (외부 `28443` HTTPS 단일 포트포워딩 및 `DuckDNS` DNS Challenge SSL, `80`/`81`/`9090` 외부 차단)

---

## 3. 핵심 트러블슈팅 & 의사결정

### 3.1 `Netplan / NetworkManager` 충돌 및 오프라인 오류 격리
- **증상:** Cockpit 웹 콘솔에서 패키지 갱신 시 `Cannot refresh cache whilst offline` 오류가 발생하며 `nmcli` 상태가 `disconnected` 로 고정되었습니다.
- **원인:** 우분투 서버 기본 렌더러인 `systemd-networkd` 가 물리 NIC(`enp1s0`)를 점유하면서 `NetworkManager` 가 `unmanaged` 로 인식했고, 백엔드 `PackageKit` 이 오프라인으로 오판했습니다.
- **해결:** `/etc/netplan/50-cloud-init.yaml` 렌더러를 `NetworkManager` 로 전환하고 `10-globally-managed-devices.conf` 를 구성해 네트워크 상태를 `connected / full` 로 복구했습니다.

### 3.2 `Reverse Proxy` + `Home Assistant` `400: Bad Request` 재부팅 재발 해결
- **증상:** 외부 HTTPS(`DuckDNS`) 도메인 연결 시 `400: Bad Request` 가 발생하고, 단일 컨테이너 IP를 등록해도 서버 재부팅이나 신규 컨테이너 배포 후 동일 에러가 재발했습니다.
- **원인:** 최신 Home Assistant에서는 `http:` 프록시 설정이 YAML에서 웹 UI로 마이그레이션되어 YAML 수정이 무시되었으며, Docker 재시작마다 Nginx Proxy Manager의 브리지 내부 IP(`172.xx.0.x`)가 바뀌면서 신뢰 목록에서 탈락했습니다.
- **해결:** HA UI의 `Trusted Proxies` 에 Docker 가상 브리지 전체 표준 대역인 `172.16.0.0/12` CIDR을 영구 등록하고, 외부 `80` 포트를 차단한 상태에서 DuckDNS API 토큰 기반 DNS Challenge SSL 자동 갱신 구조를 완성했습니다.

### 3.3 `Docker` 컨테이너 격리 해결 및 홈 허브 없는 `HomeKit` 기상등 연동
- **컨테이너 이슈 격리:** `Mosquitto 2.1+` 무한 재시작 크래시를 `mosquitto.conf` 리스너 정의 및 `chown 1883:1883` 권한 부여로 해결하고, `Matter` 컨테이너는 mDNS/IPv6 탐색을 위해 `network_mode: host` 와 D-Bus 소켓 마운트로 구성했습니다.
- **기상등 연동 트러블:** `Apple HomeKit` 에 스크립트 스위치를 노출하자 실행 즉시 `turn_off` 취소 신호가 들어오던 문제를 분석하고, 홈팟/애플TV 없이도 동작하도록 **아이폰 단축어(`HH:mm:ss` 포맷 변환) → HA `input_datetime` 도우미 → 예약 자동화 → `1% 2200K → 50% 2700K` 15분 디밍 스크립트** 구조로 분리 설계했습니다.

---

## 4. 구현된 자동화 및 결과 (Outcome)

집 안의 모든 IoT 기기를 Home Assistant 단일 관제 체계로 이전하여 실환경에서 운영 중입니다.

1. **알람 연동 15분 점진 기상등:** 아이폰 기상 알람 시간에서 15분을 자동 차감해 일출 색온도(`2200K`)에서 `2700K` `50%` 밝기까지 서서히 점등
2. **외출 시 자동 소등:** 재실/위치 상태 기반으로 집 밖 이탈 시 방등 자동 전원 차단
3. **WOL(Wake on LAN) 원격 부팅:** 서버 및 데스크톱 PC 매직 패킷 원격 부팅 및 Ping 기반 전원 상태 실시간 동기화
4. **IR 가전 통합 및 Siri 로컬 음성 제어:** Zigbee IR 송신기(`SmartIR`)와 `HomeKit Bridge` 를 연동해 클라우드 지연 없이 에어컨·PC 전원 로컬 음성 제어
5. **SmartThings API 유료화 대응 로컬 1-Tier 완전 이관:** 2026년 12월 SmartThings API 유료화 정책에 대응해 기존 Zigbee 센서(`MHO-C401N-z`)와 Moes 스위치(`ERS-10TZBVB-AA` `event` 모드)를 `Zigbee2MQTT` 로 직접 이관하고, 상태 우선 스마트 토글 자동화 구축
6. **어항 엣지 비전 AI 모니터링 (`OpenVINO YOLO11n`):** USB QHD 웹캠(`2048×1536 MJPG` 4:3 풀 화각) + `FastAPI` MJPEG 관제 UI, `HSV + LAB a-채널 + Top-Hat` 부트스트랩 라벨링 → `Roboflow` 정제 → `YOLO11n` 파인튜닝 → `OpenVINO` 엣지 추론으로 체리새우 개체수·활동량 및 여과기 출수 유동량 실시간 감시 구현
