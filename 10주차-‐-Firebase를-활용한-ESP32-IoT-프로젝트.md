# 📚 10주차 참고: Firebase & NTP 소개

---

## 🔥 Firebase 소개

### ✅ Firebase란?
- Google에서 제공하는 **모바일 및 웹 애플리케이션 개발 플랫폼**
- 클라우드 기반 백엔드 서비스 제공
- IoT 기기와의 실시간 데이터 연동에 적합

### ✅ 주요 기능

| 기능 | 설명 |
|------|------|
| **Realtime Database** | 실시간 데이터 저장 및 동기화 (JSON 기반 NoSQL DB) |
| **Firebase Authentication** | 사용자 인증 (이메일, 구글, 페이스북 등) |
| **Cloud Firestore** | 확장성과 성능이 향상된 NoSQL DB |
| **Cloud Functions** | 이벤트 기반 서버리스 함수 실행 |
| **Firebase Hosting** | 웹 호스팅 서비스 |
| **Firebase Storage** | 파일 저장소 (사진, 영상 등) |

### ✅ IoT에서의 활용
- 센서 데이터 실시간 저장 및 모니터링
- ESP32 등 IoT 장치와 연동하여 실시간 제어 가능
- 간단한 설정만으로 양방향 통신 구현 가능

---

## ⏰ NTP (Network Time Protocol) 소개

### ✅ NTP란?
- **네트워크 상에서 시간 정보를 동기화하는 프로토콜**
- UTC (협정 세계시)를 기준으로 정확한 시간 제공
- IoT 기기의 시간 기반 로직을 정확히 수행하기 위해 필요

### ✅ 동작 방식
1. NTP 클라이언트(ESP32 등)가 NTP 서버에 요청
2. 서버는 현재 시간 정보를 응답
3. 클라이언트는 응답값을 기준으로 시스템 시간 보정

## 1.Firebase 프로젝트 만들기

Firebase 홈페이지 접속하여 로그인
![image](https://github.com/user-attachments/assets/15785f3a-a58b-400e-98da-465e9bc104c9)

![image](https://github.com/user-attachments/assets/b732ea55-deea-4003-9f2c-4baa9ed3f367)

로그인 후 첫 화면에서 프로젝트 만들기를 선택

![image](https://github.com/user-attachments/assets/7e261da1-ae82-48db-811a-7f0ae68f8fba)

왼쪽 빌드에 들어간 뒤 RealTime Database를 클릭

![image](https://github.com/user-attachments/assets/6d048d23-88ad-4f50-af84-c4a8a195a0e8)

데이터베이스 만들기를 클릭

![image](https://github.com/user-attachments/assets/ea33e008-a591-4b48-9b4d-2752895915f8)



