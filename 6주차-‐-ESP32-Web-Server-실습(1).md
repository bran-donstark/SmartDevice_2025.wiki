![image](https://github.com/user-attachments/assets/49ee99f3-5e09-48a7-ab81-cbc943d79f9a)

![image](https://github.com/user-attachments/assets/aedc20fb-fd6a-400f-9bff-34c905d6789a)

![image](https://github.com/user-attachments/assets/1dbc2206-c710-4653-8322-9e2ec9b586c4)

![image](https://github.com/user-attachments/assets/3ebe8c88-2be3-4b17-b64d-d361f045b438)

![image](https://github.com/user-attachments/assets/e7a3550d-7b04-435f-883e-5f47b9814955)

![image](https://github.com/user-attachments/assets/6e937a83-6a33-4f7d-a920-daf8bdd63c06)


https://github.com/user-attachments/assets/6c6a3c73-b942-4bb9-a651-878d0739fac3

# ESP32 Wi-Fi 모드 정리 (6주차 참고)

ESP32는 강력한 Wi-Fi 기능을 내장하고 있어 다양한 무선 네트워크 환경에서 유연하게 활용할 수 있습니다.  
특히, **STA 모드(Station Mode)**와 **AP 모드(Access Point Mode)**를 통해 다양한 IoT 응용이 가능합니다.

---

## 1. STA 모드 (Station Mode)

### 📌 개념

ESP32가 Wi-Fi 클라이언트로 동작하여 기존 Wi-Fi 네트워크에 접속합니다.

### ✅ 특징

- 기존 Wi-Fi 공유기에 연결되어 인터넷 사용이 가능합니다.  
- 공유기로부터 로컬 IP 주소를 할당받습니다.  
- 인터넷과 연결된 웹서버 구축 시 주로 사용됩니다.

### 💻 예제 코드

```cpp
WiFi.begin("MyWiFi", "MyPassword");

while (WiFi.status() != WL_CONNECTED) {
  delay(1000);
  Serial.println("Connecting...");
}

Serial.println("Connected with IP:");
Serial.println(WiFi.localIP());
```

## 2. AP 모드 (Access Point Mode)

### 📌 개념

ESP32가 Wi-Fi 공유기 역할을 하여 자체 네트워크를 생성합니다.

### ✅ 특징

- 인터넷 없이도 작동 가능하며 로컬 통신에 적합합니다.  
- SSID 및 비밀번호를 직접 설정할 수 있습니다.  
- 연결된 장치는 ESP32에서 제공하는 페이지나 서비스에 접근할 수 있습니다.

### 💻 예제 코드

```cpp
WiFi.softAP("ESP32-AccessPoint", "12345678");

IPAddress IP = WiFi.softAPIP();
Serial.println("AP IP address: ");
Serial.println(IP);
```
