# 1. STA 모드 (Station Mode)

## 📌 개념

ESP32가 Wi-Fi 클라이언트로 동작하여 기존 Wi-Fi 네트워크에 접속합니다.

## ✅ 특징

- 기존 Wi-Fi 공유기에 연결되어 인터넷 사용이 가능합니다.  
- 공유기로부터 로컬 IP 주소를 할당받습니다.  
- 인터넷과 연결된 웹서버 구축 시 주로 사용됩니다.


# 2. AP 모드 (Access Point Mode)

## 📌 개념

ESP32가 Wi-Fi 공유기 역할을 하여 자체 네트워크를 생성합니다.

### ✅ 특징

- 인터넷 없이도 작동 가능하며 로컬 통신에 적합합니다.  
- SSID 및 비밀번호를 직접 설정할 수 있습니다.  
- 연결된 장치는 ESP32에서 제공하는 페이지나 서비스에 접근할 수 있습니다.

---

## 🌐간단한 웹서버 구축


### ✏️코드작성
```cpp
#include <WiFi.h>

const char* ssid = "YourSSID";
const char* password = "YourPassword";

WiFiServer server(80);

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println(WiFi.localIP());
  server.begin();
}

void loop() {
  WiFiClient client = server.available();
  if (client) {
    client.println("Hello from ESP32!");
    delay(10);
    client.stop();
  }
}
```

![image](https://github.com/user-attachments/assets/49ee99f3-5e09-48a7-ab81-cbc943d79f9a)

위 코드를 입력 후 컴파일

![image](https://github.com/user-attachments/assets/aedc20fb-fd6a-400f-9bff-34c905d6789a)

시리얼 모니터창에서 ESP32에 할당된 IP주소를 확인


### 🔍결과

![image](https://github.com/user-attachments/assets/1dbc2206-c710-4653-8322-9e2ec9b586c4)

해당 IP주소로 접속 시 입력해둔 코드대로 텍스트 출력

---

## 🚨내장 LED를 제어하는 웹서버

### ✅필요 라이브러리: ESPAsyncWebServer, Async TCP

![image](https://github.com/user-attachments/assets/3ebe8c88-2be3-4b17-b64d-d361f045b438)
![image](https://github.com/user-attachments/assets/72cf2d12-00a0-4cc0-995a-b82c5092d568)


라이브러리에서 ESPAsyncWebServer, Async TCP 검색 후 다운로드

### ✏️코드작성
```cpp
#include <WiFi.h>

// Wi-Fi 접속 정보
const char* ssid = "your ssid id";
const char* password = "your password";

// 보드에 내장된 LED 핀 (보통 GPIO2)
const int LED_PIN = 2;

// 웹서버 생성
WiFiServer server(80);

void setup() {
  pinMode(LED_PIN, OUTPUT);       // LED 핀 출력으로 설정
  digitalWrite(LED_PIN, LOW);     // 처음엔 꺼짐

  Serial.begin(115200);
  WiFi.begin(ssid, password);

  // Wi-Fi 연결 대기
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.print("Connected! IP: ");
  Serial.println(WiFi.localIP());

  server.begin();
}

void loop() {
  WiFiClient client = server.available();

  if (client) {
    Serial.println("Client connected");

    // HTTP 요청 받기
    String request = client.readStringUntil('\r');
    Serial.println("Request: " + request);
    client.flush();

    // 요청 분석 (LED 제어)
    if (request.indexOf("GET /LED_ON") >= 0) {
      digitalWrite(LED_PIN, HIGH);  // LED 켜기
    } else if (request.indexOf("GET /LED_OFF") >= 0) {
      digitalWrite(LED_PIN, LOW);   // LED 끄기
    }

    // HTML 페이지 전송
    client.println("HTTP/1.1 200 OK");
    client.println("Content-Type: text/html; charset=utf-8");
    client.println();

    client.println("<!DOCTYPE html><html>");
    client.println("<head><title>LED 제어</title></head>");
    client.println("<body style='text-align:center; font-family:sans-serif;'>");
    client.println("<h1 style='color:#3498db;'>ESP32 LED 제어</h1>");

    client.println("<form action=\"/LED_ON\" method=\"GET\">");
    client.println("<button style='padding:15px 30px; font-size:20px; background-color:#3498db; color:white; border:none; border-radius:8px;'>불 켜기 🔵</button>");
    client.println("</form><br>");

    client.println("<form action=\"/LED_OFF\" method=\"GET\">");
    client.println("<button style='padding:15px 30px; font-size:20px; background-color:#aaa; color:white; border:none; border-radius:8px;'>불 끄기 ⚫</button>");
    client.println("</form>");

    client.println("</body></html>");

    delay(1);
    client.stop();
    Serial.println("Client disconnected");
  }
}
```


![image](https://github.com/user-attachments/assets/e7a3550d-7b04-435f-883e-5f47b9814955)
위 코드를 입력 후 컴파일

![image](https://github.com/user-attachments/assets/6e937a83-6a33-4f7d-a920-daf8bdd63c06)
시리얼 모니터창에서 ESP32에 할당된 IP주소를 확인


### 🔍결과

https://github.com/user-attachments/assets/acc57f89-3db7-411e-8263-d6e9ee70d17d




