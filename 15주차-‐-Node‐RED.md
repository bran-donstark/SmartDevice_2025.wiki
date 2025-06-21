# Node-RED

**Node-RED**는 **시각적 프로그래밍 도구**로, 브라우저 기반의 플로우(flow) 에디터를 통해 다양한 하드웨어 장치, API, 온라인 서비스 등을 **연결하고 자동화**할 수 있도록 설계된 도구입니다.

---

## ✅ 특징

- **플로우 기반 개발**: 데이터를 처리하는 과정을 노드(node)를 연결하여 시각적으로 구성
- **Drag & Drop** 방식의 편리한 UI
- 다양한 **입출력 노드**와 **처리 노드** 제공
- **JavaScript 기반**의 커스터마이징 가능
- IoT, 스마트홈, API 자동화, 시스템 모니터링 등 다양한 분야에 활용

---

## 🛠️ 주요 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **노드(Node)** | 데이터를 생성, 처리, 전송하는 단위 블록 |
| **플로우(Flow)** | 노드들을 연결한 실행 경로 |
| **대시보드(Dashboard)** | 사용자 인터페이스(UI)를 구성할 수 있는 시각적 도구 |
| **런타임(Runtime)** | Node.js 위에서 동작하는 Node-RED의 실행 환경 |

---

## 📋 대표적인 노드 종류

| 노드 유형 | 설명 |
|-----------|------|
| **Inject** | 수동 또는 주기적으로 메시지를 발생 |
| **Debug** | 메시지를 디버깅 창에 출력 |
| **Function** | JavaScript 코드를 작성하여 메시지 처리 |
| **HTTP** | HTTP 요청을 보내거나 받을 수 있음 |
| **Dashboard 노드** | 사용자 UI 구성에 사용 (버튼, 슬라이더, 그래프 등) |

---

## 🌐 활용 사례

- IoT 디바이스 제어 (예: 아두이노, ESP32)
- 센서 데이터 시각화
- 스마트홈 자동화
- 외부 API 연동 (예: 날씨, 카카오톡, Telegram 등)
- 서버 및 시스템 상태 모니터링

---

## 🔒 보안 주의 사항

- 외부 네트워크에 열려 있는 경우, **인증 설정 필수**
- HTTPS, 사용자 인증 등 적용 권장

---

## 실습 준비

Node.js 설치

![image](https://github.com/user-attachments/assets/7367f231-d28e-4fc6-befe-60e6a0955495)

Node.js 홈페이지(https://nodejs.org/en/) 접속하여 설치


![image](https://github.com/user-attachments/assets/280984bb-e1dc-4eae-bb8f-299118f23adb)


관리자 권한 명령 프롬프트 실행
"npm install -g --unsafe-perm node-red" 입력

![image](https://github.com/user-attachments/assets/1c39df8e-af18-4186-833c-efa410e41a13)


"node-red" 입력 → URL 실습 페이지 실행

![image](https://github.com/user-attachments/assets/754d1fb0-a3f6-4635-962b-0118f2b2e333)

---


## inject 노드











