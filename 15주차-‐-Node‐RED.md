# Node-RED

<img width="254" height="247" alt="image" src="https://github.com/user-attachments/assets/acdcaf90-4849-4e6e-94ea-5ad38d90cff7" />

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

![image](https://github.com/user-attachments/assets/c5682563-b4eb-49d5-9024-f36c7d33938c)

 inject와 debug 노드를 가져와 연결

![image](https://github.com/user-attachments/assets/5fc85cea-0367-4d40-9f95-a9f23903bd1e)

노드를 클릭하여 디버그 메시지 확인

![image](https://github.com/user-attachments/assets/8b99da8b-011b-453a-b6c9-7d786766c5b4)

![image](https://github.com/user-attachments/assets/99fefd4c-fcd6-488c-8507-836fa641f939)

![image](https://github.com/user-attachments/assets/1f5c486b-ab84-4bd5-a268-976c3aa61dc0)

3초마다 안녕하세요를 반복

--- 

## 메시지 객체 출력

![image](https://github.com/user-attachments/assets/9495c1f5-d823-4005-bd4d-6de16dd7baf1)

위와 같이 설정 후

![image](https://github.com/user-attachments/assets/24f66ea5-1511-420d-b8a5-00be6988bf2c)

object로 변경

![image](https://github.com/user-attachments/assets/8f4a216c-8635-4bbe-b35b-5588f219f287)

결과

---

## 각 속성값 전달

![image](https://github.com/user-attachments/assets/c29d8ada-62c7-46f4-a6ae-9652f1c19204)

위와 같이 설정

![image](https://github.com/user-attachments/assets/ae210372-c3ae-41d7-8301-aecf87e05f74)

debug 2를 새로 추가하여 설정

![image](https://github.com/user-attachments/assets/47f578cf-4b5d-4754-9144-a409486a8b15)

---

## function 노드

![image](https://github.com/user-attachments/assets/0191a7f4-840b-457d-832b-e60c7e5f579a)


![image](https://github.com/user-attachments/assets/5e7b98ae-0cda-4b2e-8c1d-d497929b3338)

각 노드 설정

![image](https://github.com/user-attachments/assets/da6f8138-f388-4595-bb8d-6acf3a4266f9)

function 노드가 있는경우

![image](https://github.com/user-attachments/assets/952c9fe3-0b22-4b4f-87c0-a88fb288e996)

function 노드가 없는경우 반말로 안녕만 출력

---

## 덧셈처리

![image](https://github.com/user-attachments/assets/2648affd-c42c-41af-91bd-466a129f317a)

number로 바꾸고 3입력

![image](https://github.com/user-attachments/assets/9127fa82-997d-4562-978f-42d295481367)

위와 같이 노드 설정

![image](https://github.com/user-attachments/assets/d8687887-f654-48b4-838a-34499adac481)






