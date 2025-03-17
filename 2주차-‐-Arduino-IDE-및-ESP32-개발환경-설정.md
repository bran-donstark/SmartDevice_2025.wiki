# 📖 IDE란?
IDE(Integrated Development Environment, 통합 개발 환경)는 코드 작성, 디버깅, 컴파일 및 실행 등을 한 곳에서 수행할 수 있도록 도와주는 소프트웨어 도구.

# ⚙️ IDE의 주요 기능
- 코드 편집 및 작성
- 보드 및 포트 관리
- 라이브러리 관리
- 시리얼 모니터 및 플로터 제공

# 📖 Arduino IDE란?
Arduino IDE는 Arduino 및 ESP32 같은 마이크로컨트롤러 보드를 프로그래밍하기 위한 개발 환경입니다. C++ 기반의 코드를 작성하고 업로드하며, 다양한 보드와 호환 가능.

# 🎯 Arduino IDE 2.0의 특징
- 새로운 UI 및 다크 모드 지원
- 실시간 오류 감지 및 코드 자동 완성
- 디버거 기능 내장
- 플러그인 및 확장 기능 지원

# 📌 Arduino IDE 설치
## 설치 과정
1. [Arduino 공식 웹사이트](https://www.arduino.cc/en/software)에서 설치 파일 다운로드
2. 설치 프로그램 실행 및 안내에 따라 설치 진행 **(별도의 추가 설정없이 next만 클릭)**
3. 설치 완료 후 Arduino IDE 실행

### -추가보드 관리자 주소 추가
![1](https://github.com/user-attachments/assets/6282323f-c1e9-4cd5-8661-ed59ad3ae818)
**파일(File) > 기본 설정(Preferences)** 추가보드 관리자 주소에 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json 를 추가

### -ESP32 보드 매니저 추가
![2](https://github.com/user-attachments/assets/35607f27-9866-4aab-b1f3-6ed481af4830)
**도구(Tools) > 보드(Board) > 보드 매니저(Board Manager)** 클릭 후 검색 창에 "ESP32" 입력하여 "esp32 by Espressif Systems"를 다운로드

### -시리얼 드라이버(CP210X) 설치
![image](https://github.com/user-attachments/assets/bff4b331-4a3b-44ff-bf1f-e9884bc43eba)
[SILICON LABS 공식 웹사이트](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) 접속 및 CP210X 드라이버 다운로드

![4](https://github.com/user-attachments/assets/625a9e99-1c51-47f2-8dd5-6d321c179632)

**장치관리자 > 포트** "Silicon Labs CP210x USB to UART Bridge(COM3)"가 표시되는지 확인 

![5](https://github.com/user-attachments/assets/d2f25948-b778-4534-aa85-1d66f1855c24)

"Silicon Labs CP210x USB to UART Bridge(COM3)" 우클릭하여 드라이버 업데이트 진행

### -ESP32 보드 및 포트 선택
![3](https://github.com/user-attachments/assets/b67722c3-5727-4bb8-b772-a9b58bcd7cc3)

**"보드 선택" > "보드 및 포트를 선택하세요."** 클릭 후 "DOIT ESP32 DEVKIT V1" 와 "COM3 Serial Port **(USB)**"를 선택

## ESP32 개발환경 설정

### -예제 코드 업로드
![image](https://github.com/user-attachments/assets/aee5ae62-51b3-4d3b-8cb8-18297c16738d)

**Examples > Basics > Blink** 선택

![image](https://github.com/user-attachments/assets/8fd0f907-0fc8-46d9-bd61-e0aabdd5e411)
코드 입력 하여 업로드, **업로드 완료 메시지 확인**

https://github.com/user-attachments/assets/a1fff3e8-e13c-405e-86f3-464a33701cc0

**1초마다 점멸**


## 🔍추가 실습 - LED 점멸 속도 조절
![image](https://github.com/user-attachments/assets/f6b3d335-1a2f-4ada-a524-b85bf29c0529)
코드 입력 하여 업로드, **업로드 완료 메시지 확인**

https://github.com/user-attachments/assets/8224cec4-ec0e-43a7-8d99-b2df9e3b86f1

**2초마다 점멸**

![image](https://github.com/user-attachments/assets/c458c0b0-12ff-4b0b-888a-db55a2f5361f)
코드 입력 하여 업로드, **업로드 완료 메시지 확인**

https://github.com/user-attachments/assets/e8d0107c-a729-48f2-945a-b8c094b08a70

**0.5초마다 점멸**

---

## 💡 **문제 해결 과정**
- 포트 인식 안됨: 드라이버 재설치 및 **하단포트 상단포트**를 순차적으로 삽입 후 각 포트에서의 LED 점멸 반응 확인
- 업로드 실패: 보드 선택 및 포트 확인 **(반드시 USB가 명시된 포트를 사용!)**

## 🔥 **결론 및 추가 실습 방향**
- ESP32 개발환경 설정을 통해 Arduino IDE에서 ESP32 LED delay 코딩 및 디버깅 실습이 가능했으며 
추가적으로 delay를 500ms와 2000ms로 컴파일&업로드 하여 실습하기
### 📍 **delay값을 변경하여 LED 점멸 속도를 조절하는 추가 실습을 진행 한 후**
- 코드를 수정하고 업로드하는 과정을 반복하며 ESP32 프로그래밍에 점점 익숙해짐을 느낌
