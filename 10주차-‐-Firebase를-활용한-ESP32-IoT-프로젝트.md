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

데이터베이스 만들기를 클릭 후 설정

![image](https://github.com/user-attachments/assets/ea33e008-a591-4b48-9b4d-2752895915f8)

![image](https://github.com/user-attachments/assets/c1a1803e-1154-4d47-96a0-a3ac4bc78121)

![image](https://github.com/user-attachments/assets/4d137554-1f71-466b-a60d-e90effc36538)

Database의 읽기, 쓰기 규칙을 설정

![image](https://github.com/user-attachments/assets/66e15cb5-01f1-44ae-be5e-4d5c31669b64)

 Authentication 설정

![image](https://github.com/user-attachments/assets/8f2f9ce4-9cf4-4c96-ab59-e02651cde418)

익명 선택

![image](https://github.com/user-attachments/assets/c94cb4fa-7cd1-4532-81f1-ab6b665e39eb)

![image](https://github.com/user-attachments/assets/8ad131e4-f3f9-4f1c-b3ce-e19fc941f07d)

프로젝트 설정으로 이동 후 웹API키 확인 및 복사

![image](https://github.com/user-attachments/assets/6ab61ec0-ee9f-4b58-8a93-62c1fa06dfaf)

라이브러리에서 Firebase ESP32 Client by Mobizt 설치

![image](https://github.com/user-attachments/assets/a0fb6f9c-e15b-449d-a147-8fe0d3894506)


# ✅Firebase를 활용한 LED 제어

## ✏️코드작성

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

## 🔥결과 


https://github.com/user-attachments/assets/2a9d3a23-92cd-423c-ab8a-9b52ca4e2222


# ✅Firebase를 활용한 LED 제어

## 🛠️회로연결

![image](https://github.com/user-attachments/assets/86b3fac5-95a6-4a26-bbd6-2853886d007a)


## ✏️코드작성

```cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

## 🔥결과 


https://github.com/user-attachments/assets/61143f01-b6c7-4c45-8cfa-84e6911a9210


# ✅빛 센서값 데이터 로깅


## ✏️코드작성

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

## 🔥결과 

![image](https://github.com/user-attachments/assets/816a0602-b87d-4e10-b51c-fcc99c6501d3)


# ✅시간별 조도 그래프

ESP32-LIGHT-SENSOR 프로젝트 생성

![image](https://github.com/user-attachments/assets/f8b07da1-6cc5-4a5e-98bd-af73017f099d)

![image](https://github.com/user-attachments/assets/3be02565-be91-4cbc-86e0-5d18c37691ba)

웹 앱 아이콘을 선택하여 앱 설정으로 진입

![image](https://github.com/user-attachments/assets/1c60884c-6256-4287-8779-e0fc0e85d6de)


앱 등록

![image](https://github.com/user-attachments/assets/d3f8b393-e7d5-4225-a719-82022620f644)






