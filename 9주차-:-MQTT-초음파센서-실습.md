<html>
<body>
<!--StartFragment--><h1 data-start="84" data-end="112" class="">9주차 - MQTT: 초음파 센서 실습 및 개요</h1>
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


## ✅초음파 센서를 이용한 거리 측정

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


## ✅초음파 센서 값 Publish


### 1. 라이브러리에서 PubSubClient by Nick O'Leary 다운로드

![image](https://github.com/user-attachments/assets/5c768fe8-26c1-43c0-a14f-0f0cac1f1385)


### 2. 스토어에서 IoT MQTT Panel 다운로드

![image](https://github.com/user-attachments/assets/e66e0158-69f5-4c8d-80ab-2a004e25520a)

![image](https://github.com/user-attachments/assets/bfca0fcd-4ba6-4c9b-ab74-10b1efd19041)

### 3. SETUP A CONNECTION을 클릭 후 값을 설정

![image](https://github.com/user-attachments/assets/063d8480-224c-4086-8450-ddc9567deb67)

### 4. pannel 을 추가

