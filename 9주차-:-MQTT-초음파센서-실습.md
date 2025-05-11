<html>
<body>
<!--StartFragment--><h1 data-start="84" data-end="112" class="">9주차 - MQTT: 초음파 센서 개요 및 실습</h1>
<h2 data-start="114" data-end="127" class="">📌 MQTT 개요</h2>
<h3 data-start="129" data-end="142" class="">🔷 MQTT란?</h3>
<ul data-start="143" data-end="320">
<li data-start="143" data-end="188" class="">
<p data-start="145" data-end="188" class=""><strong data-start="145" data-end="184">Message Queuing Telemetry Transport</strong>의 약자</p>
</li>
<li data-start="189" data-end="239" class="">
<p data-start="191" data-end="239" class=""><strong data-start="191" data-end="206">경량 메시지 프로토콜</strong>로, <strong data-start="209" data-end="239">IoT 환경에서 센서와 장치 간의 통신에 최적화</strong></p>
</li>
<li data-start="240" data-end="320" class="">
<p data-start="242" data-end="320" class="">TCP/IP 기반으로 작동하며, <strong data-start="260" data-end="313">퍼블리셔(Publisher), 브로커(Broker), 서브스크라이버(Subscriber)</strong> 구조를 가짐</p>
</li>
</ul>
<h3 data-start="322" data-end="337" class="">🔷 MQTT의 특징</h3>
<ul data-start="338" data-end="534">
<li data-start="338" data-end="366" class="">
<p data-start="340" data-end="366" class=""><strong data-start="340" data-end="347">경량성</strong>: 작은 코드 및 낮은 대역폭 요구</p>
</li>
<li data-start="367" data-end="418" class="">
<p data-start="369" data-end="418" class=""><strong data-start="369" data-end="384">발행/구독 기반 통신</strong>: 클라이언트 간 직접 통신 없이 브로커를 통해 메시지를 전달</p>
</li>
<li data-start="419" data-end="534" class="">
<p data-start="421" data-end="472" class=""><strong data-start="421" data-end="448">QoS(Quality of Service)</strong> 지원: 메시지 전송 품질 수준을 선택 가능</p>
<ul data-start="475" data-end="534">
<li data-start="475" data-end="491" class="">
<p data-start="477" data-end="491" class="">QoS 0: 한 번만 전송</p>
</li>
<li data-start="494" data-end="512" class="">
<p data-start="496" data-end="512" class="">QoS 1: 최소 한 번 전송</p>
</li>
<li data-start="515" data-end="534" class="">
<p data-start="517" data-end="534" class="">QoS 2: 정확히 한 번 전송</p>
</li>
</ul>
</li>
</ul>
</body>
</html>

# ⚙️MQTT 통신 구조

![image](https://github.com/user-attachments/assets/15b27d87-24b0-4980-95d9-692ada4925eb)

![image](https://github.com/user-attachments/assets/eea9080b-4df3-4ffe-8505-ed7e490dd035)


## ✅실습1. 초음파 센서를 이용한 거리 측정

### 🛠️회로연결

![image](https://github.com/user-attachments/assets/1f4a38f3-3fcf-4e41-a543-63d000c757fb)


### ✏️코드작성

```cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

### 🔥결과

https://github.com/user-attachments/assets/b3bedd18-cf90-4308-a3d2-9c7bc132db32


## ✅실습2. 초음파 센서 값 Publish

### ✏️코드작성

```cpp
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}

```

### 1. 라이브러리에서 PubSubClient by Nick O'Leary 다운로드

![image](https://github.com/user-attachments/assets/5c768fe8-26c1-43c0-a14f-0f0cac1f1385)


### 2. 스토어에서 IoT MQTT Panel 다운로드

![image](https://github.com/user-attachments/assets/e66e0158-69f5-4c8d-80ab-2a004e25520a)

### 3. SETUP A CONNECTION을 클릭 후 값을 설정

![image](https://github.com/user-attachments/assets/bfca0fcd-4ba6-4c9b-ab74-10b1efd19041)

![image](https://github.com/user-attachments/assets/063d8480-224c-4086-8450-ddc9567deb67)

### 4. pannel 을 추가

![image](https://github.com/user-attachments/assets/ccd8474f-a39e-4389-928d-5a3221408851)


### 🔥결과

https://github.com/user-attachments/assets/56791ee9-d93b-47d4-9c10-a5cf736448bb


## ✅실습3. 능동 부저 제어

### 🛠️회로연결

![image](https://github.com/user-attachments/assets/4778aa29-1c92-42ec-8e9f-b91944951542)

### ✏️코드작성

```cpp
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}

```

### 🔥결과


https://github.com/user-attachments/assets/e39bad1d-a716-4631-9aed-edd78a1a6b3a



## ✅실습4. 능동 부저 Subscriber

### ✏️코드작성

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

### 1. Add a new dashboard 를 클릭
![image](https://github.com/user-attachments/assets/e612fdfd-91b9-4602-a91a-0e670b39da0c)

### 2. dashboard 이름을 설정해준 뒤 CREATE를 클릭하여 생성
![image](https://github.com/user-attachments/assets/5e6227c3-9a19-4ba8-a99b-119120b1c552)

### 3. 생성된 dashboard 에 들어간 뒤 ADD PANEL를 클릭
![image](https://github.com/user-attachments/assets/290a5004-2804-4330-8474-1c0116812bc2)

### 4. Panel name, Topic, payload of/off 및 USE icon switch를 클릭 및 설정
![image](https://github.com/user-attachments/assets/dd428f99-0c29-4936-abe6-225b1f3d43b6)

### 🔥결과


https://github.com/user-attachments/assets/093ebd4b-d99c-41a4-9f28-56cc3d0852b4

---

## 💡문제 해결 과정

- 데크스탑 wifi 연결할 수 있는 동글이 없는 환경에서 pc mqtt로는 실습<html>
<body>
<!--StartFragment--><h1 data-start="84" data-end="112" class="">9주차 - MQTT: 초음파 센서 개요 및 실습</h1>
<h2 data-start="114" data-end="127" class="">📌 MQTT 개요</h2>
<h3 data-start="129" data-end="142" class="">🔷 MQTT란?</h3>
<ul data-start="143" data-end="320">
<li data-start="143" data-end="188" class="">
<p data-start="145" data-end="188" class=""><strong data-start="145" data-end="184">Message Queuing Telemetry Transport</strong>의 약자</p>
</li>
<li data-start="189" data-end="239" class="">
<p data-start="191" data-end="239" class=""><strong data-start="191" data-end="206">경량 메시지 프로토콜</strong>로, <strong data-start="209" data-end="239">IoT 환경에서 센서와 장치 간의 통신에 최적화</strong></p>
</li>
<li data-start="240" data-end="320" class="">
<p data-start="242" data-end="320" class="">TCP/IP 기반으로 작동하며, <strong data-start="260" data-end="313">퍼블리셔(Publisher), 브로커(Broker), 서브스크라이버(Subscriber)</strong> 구조를 가짐</p>
</li>
</ul>
<h3 data-start="322" data-end="337" class="">🔷 MQTT의 특징</h3>
<ul data-start="338" data-end="534">
<li data-start="338" data-end="366" class="">
<p data-start="340" data-end="366" class=""><strong data-start="340" data-end="347">경량성</strong>: 작은 코드 및 낮은 대역폭 요구</p>
</li>
<li data-start="367" data-end="418" class="">
<p data-start="369" data-end="418" class=""><strong data-start="369" data-end="384">발행/구독 기반 통신</strong>: 클라이언트 간 직접 통신 없이 브로커를 통해 메시지를 전달</p>
</li>
<li data-start="419" data-end="534" class="">
<p data-start="421" data-end="472" class=""><strong data-start="421" data-end="448">QoS(Quality of Service)</strong> 지원: 메시지 전송 품질 수준을 선택 가능</p>
<ul data-start="475" data-end="534">
<li data-start="475" data-end="491" class="">
<p data-start="477" data-end="491" class="">QoS 0: 한 번만 전송</p>
</li>
<li data-start="494" data-end="512" class="">
<p data-start="496" data-end="512" class="">QoS 1: 최소 한 번 전송</p>
</li>
<li data-start="515" data-end="534" class="">
<p data-start="517" data-end="534" class="">QoS 2: 정확히 한 번 전송</p>
</li>
</ul>
</li>
</ul>
</body>
</html>

# ⚙️MQTT 통신 구조

![image](https://github.com/user-attachments/assets/15b27d87-24b0-4980-95d9-692ada4925eb)

![image](https://github.com/user-attachments/assets/eea9080b-4df3-4ffe-8505-ed7e490dd035)


## ✅실습1. 초음파 센서를 이용한 거리 측정

### 🛠️회로연결

![image](https://github.com/user-attachments/assets/1f4a38f3-3fcf-4e41-a543-63d000c757fb)


### ✏️코드작성

```cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

### 🔥결과

https://github.com/user-attachments/assets/b3bedd18-cf90-4308-a3d2-9c7bc132db32


## ✅실습2. 초음파 센서 값 Publish

### ✏️코드작성

```cpp
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}

```

### 1. 라이브러리에서 PubSubClient by Nick O'Leary 다운로드

![image](https://github.com/user-attachments/assets/5c768fe8-26c1-43c0-a14f-0f0cac1f1385)


### 2. 스토어에서 IoT MQTT Panel 다운로드

![image](https://github.com/user-attachments/assets/e66e0158-69f5-4c8d-80ab-2a004e25520a)

### 3. SETUP A CONNECTION을 클릭 후 값을 설정

![image](https://github.com/user-attachments/assets/bfca0fcd-4ba6-4c9b-ab74-10b1efd19041)

![image](https://github.com/user-attachments/assets/063d8480-224c-4086-8450-ddc9567deb67)

### 4. pannel 을 추가

![image](https://github.com/user-attachments/assets/ccd8474f-a39e-4389-928d-5a3221408851)


### 🔥결과

https://github.com/user-attachments/assets/56791ee9-d93b-47d4-9c10-a5cf736448bb


## ✅실습3. 능동 부저 제어

### 🛠️회로연결

![image](https://github.com/user-attachments/assets/4778aa29-1c92-42ec-8e9f-b91944951542)

### ✏️코드작성

```cpp
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}

```

### 🔥결과


https://github.com/user-attachments/assets/e39bad1d-a716-4631-9aed-edd78a1a6b3a



## ✅실습4. 능동 부저 Subscriber

### ✏️코드작성

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "여기에_당신의_SSID_입력";
const char* password = "여기에_당신의_비밀번호_입력";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

### 1. Add a new dashboard 를 클릭
![image](https://github.com/user-attachments/assets/e612fdfd-91b9-4602-a91a-0e670b39da0c)

### 2. dashboard 이름을 설정해준 뒤 CREATE를 클릭하여 생성
![image](https://github.com/user-attachments/assets/5e6227c3-9a19-4ba8-a99b-119120b1c552)

### 3. 생성된 dashboard 에 들어간 뒤 ADD PANEL를 클릭
![image](https://github.com/user-attachments/assets/290a5004-2804-4330-8474-1c0116812bc2)

### 4. Panel name, Topic, payload of/off 및 USE icon switch를 클릭 및 설정
![image](https://github.com/user-attachments/assets/dd428f99-0c29-4936-abe6-225b1f3d43b6)

### 🔥결과


https://github.com/user-attachments/assets/093ebd4b-d99c-41a4-9f28-56cc3d0852b4

---

## 💡문제 해결 과정

- 데크스탑에 랜선 인터넷이 아닌 wifi를 연결하게 해주는 usb dongle이 없는 환경에서 pc mqtt로는 실습 진행이 불가했음.

- 스마트폰으로 스토어에서 IoT MQTT Panel을 다운로드하여 핫스팟 연결 후 실습 진행이 가능해짐.

- 실습2의 초음파 센서 값 Publish는 그래프가 아닌 progress panel을 이용해 초음파 센서 거리를 cm단위로 표시하게 됨.

- 실습4의 능동 부저 Subscriber 제어는 switch panel을 이용해 off 값에 0, on 값에 1을 미리 할당하여 스위치를 누르는 것 만으로 제어가 가능하게 됨.

- 이외 다양한 panel을 사용하여 가지각색의 방식으로 결과 출력이 가능함.

