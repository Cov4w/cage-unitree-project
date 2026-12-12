# TEAM - CAGE

## Unitree Go2 Patrol Project

Unitree Go2 사족보행 로봇을 기반으로 **WebRTC 원격 제어**, **YOLO 화재·인원 감지**, **ArUco 마커 신원 확인**, **LiDAR/카메라 뷰 전환**, **Discord 봇 실시간 알림 및 양방향 음성 브릿지**를 통합한 자율·원격 순찰 시스템입니다.

---

## 팀원

- [김태민 (나사렛대학교)](https://github.com/gomtam/) - 팀장, ROS2 환경 구축, SLAM/NAVI 연구
- ~[이수 (우송대학교)](https://github.com/2siuuuu/) - 개발환경 구축, WebRTC 기반 구축~
- ~[김한솔 (우송대학교)](https://github.com/one1212/) - UI/UX 디자인 담당~
- [최승균 (우송대학교)](https://github.com/Cov4w/) - WebRTC 기반 구축, 웹 ↔ 로봇 제어 기능 추가, 디스코드 봇 개발 및 기능 추가
- [김상혁 (우송대학교)](https://github.com/DevHyeok01/) - ROS2 환경 구축, SLAM/NAVI 연구, Unitree 운영체제 유지보수

---

## 주요 기능

- **WebRTC 원격 제어 및 실시간 스트리밍 (`webrtc_producer.py`, `web_video_server.py`)**
  - 웹 인터페이스 조이스틱(50ms 주기) 및 동작 ID 기반 원격 제어
  - 실시간 비디오 스트림 ↔ LiDAR(레이더) 뷰 전환 지원
  - 자동 토큰 갱신 및 환경변수 검증을 통한 안정적인 연결 관리
- **YOLO 기반 화재 및 인원 감지 (`templates/best.pt`)**
  - 맞춤 데이터셋(person / fire)으로 학습한 YOLOv8 모델 적용
  - 웹 UI에서 YOLO 객체 감지 ON/OFF 실시간 토글 지원
  - 화재 지속 감지 시 알림 횟수 추적 및 자동 경고 전송
- **ArUco 마커 기반 신원 확인 (`aruco_identity_system.py`)**
  - OpenCV 3.x / 4.0~4.6 / 4.7+ 멀티 버전 자동 호환
  - 실시간 비디오 스트림 내 마커 스캔, 신원 정보 JSON 관리, 마커 이미지 생성
  - 스캔 완료 후 로봇 `stand up` 자세 자동 복구
- **Discord 봇 알림 및 양방향 음성 브릿지 (`discord_bot.py`)**
  - 화재 감지 및 신원 확인 이상 발생 시 JSON 이벤트 파일 감지 → Discord 채널 알림 전송
  - Discord 음성 채널 ↔ 로봇 간 실시간 양방향 음성 통신 브릿지
  - 로봇 BMS(배터리) 및 상태 조회 지원
- **SLAM / NAVI 자율 주행 순찰**
  - ROS2 SlamToolbox 기반 맵핑 및 순찰 연구

---

## 프로젝트 구조

```text
cage-unitree-project/
├── web_video_server.py       # Flask + SocketIO 웹 제어/스트리밍/YOLO/LiDAR 서버
├── webrtc_producer.py        # Unitree Go2 WebRTC 연결·제어·BMS 상태 수집 모듈
├── discord_bot.py            # Discord 알림 및 양방향 음성 브릿지 봇
├── aruco_identity_system.py  # ArUco 마커 생성 및 신원 확인 시스템
├── go2_webrtc_connect/       # Unitree Go2 WebRTC 오픈소스 드라이버
├── templates/
│   ├── index.html            # 웹 제어 대시보드 (조이스틱, 카메라/LiDAR 전환, YOLO 토글)
│   └── best.pt               # 화재/인원 감지 학습 모델 가중치
├── requirements.txt          # Python 의존성 목록
└── readme2.md                # 추가 의존성 설치 참고 문서
```

---

## 설치 및 실행 방법

### 1. 의존성 설치
```bash
pip install -r requirements.txt
```
> 추가 시스템 패키지(오디오/OpenCV 등) 설정은 [readme2.md](readme2.md)를 참고하세요.

### 2. 환경 변수 설정
프로젝트 루트에 `.env` 파일을 생성하고 Unitree Go2 접속 정보, 토큰 및 Discord 봇 토큰 등 필수 환경 변수를 설정합니다.

### 3. 서버 및 봇 실행
```bash
# 웹 비디오·제어 서버 실행
python web_video_server.py

# Discord 알림 및 음성 브릿지 봇 실행 (별도 터미널)
python discord_bot.py
```

---

## 버전 기록

### v0.2.0 (`feature/discord` 병합, 2025/08 ~ 2025/09)
- Discord 봇 연동: 화재/신원 확인 알림 및 양방향 음성 브릿지 구현
- ArUco 마커 기반 신원 확인 시스템(`aruco_identity_system.py`) 및 스캔 후 자동 `stand up` 복구 추가
- 웹 UI 개선: 비디오 ↔ LiDAR 시점 전환, YOLO 감지 ON/OFF 토글, 해상도 및 조이스틱 주기(50ms) 최적화
- 화재 지속 알림 순서 표기 오류 수정, 동적 경로 설정 및 토큰 자동 갱신 도입

### v0.1.0 (2025/06/13 ~ 2025/08/11, DMC 코넷 아이디어 콘테스트)
- WebRTC 기반 로봇 원격 제어 및 웹 조이스틱 이동 제어 구현
- 로봇 동작 ID 기반 특정 행동 제어
- COCO 데이터셋 기반 YOLOv11n 실시간 객체 판별 테스트

---

## 참고 오픈소스
- [go2_webrtc_connect](https://github.com/legion1581/go2_webrtc_connect)
