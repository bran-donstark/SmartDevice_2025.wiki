# IoT 및 스마트 디바이스 실험 보고서
> **실험 제목:** 스마트 디바이스 개요 및 기본 실습  

## 1. 실험 개요
### 1.1 목적
- IoT 및 스마트 디바이스의 개념을 이해한다.
- 기본적인 센서 및 마이크로컨트롤러 사용법을 익힌다.
- 데이터 수집 및 제어 실습을 수행한다.

### 1.2 실험 환경
- **하드웨어:** Raspberry Pi, Arduino, DHT11(온습도 센서), LED, 저항
- **소프트웨어:** Python, Arduino IDE, C++
- **연결 방식:** GPIO 핀을 활용한 센서 및 액추에이터 연결

---

## 2. 이론적 배경
### 2.1 IoT 개요
사물인터넷(IoT, Internet of Things)은 인터넷에 연결된 물리적 장치들이 데이터를 수집, 교환, 처리하는 기술을 의미한다.

### 2.2 스마트 디바이스란?
스마트 디바이스는 네트워크 연결이 가능하며, 센서를 통해 데이터를 수집하고, 프로세서를 이용해 연산하며, 액추에이터를 통해 반응하는 장치이다.

---

## 3. 실험 내용
### 3.1 실험 회로 구성
아래 회로도를 참고하여 연결한다.

![회로도 이미지](https://via.placeholder.com/600x300 "회로도 예시")

### 3.2 코드 구현
#### 3.2.1 Python 코드 (Raspberry Pi 예제)
```python
import Adafruit_DHT

sensor = Adafruit_DHT.DHT11
pin = 4  # DHT11이 연결된 GPIO 핀

humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)

if humidity is not None and temperature is not None:
    print(f"온도: {temperature:.1f}°C, 습도: {humidity:.1f}%")
else:
    print("센서 값을 읽을 수 없습니다.")
#include <DHT.h>

#define DHTPIN 2     
#define DHTTYPE DHT11  
DHT dht(DHTPIN, DHTTYPE);

void setup() {
    Serial.begin(9600);
    dht.begin();
}

void loop() {
    float temp = dht.readTemperature();
    float hum = dht.readHumidity();

    Serial.print("온도: ");
    Serial.print(temp);
    Serial.print("°C, 습도: ");
    Serial.print(hum);
    Serial.println("%");

    delay(2000);
}
