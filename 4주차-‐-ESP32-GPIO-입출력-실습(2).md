## 📌PWM (Pulse Width Modulation)

### 📖PWM 개요
- 디지털 신호를 이용해 아날로그 출력을 흉내내는 방식

- LED 밝기 조절, 모터 속도 제어 등에 활용

### ⚙️ESP32의 PWM 기능
- LEDC (LED Controller) 모듈을 사용하여 PWM 신호 생성

- 최대 16채널 지원

- 1~16비트 해상도 설정 가능

### ✅PWM 사용 방법 (Arduino IDE)
- ledcSetup(), ledcAttachPin(), ledcWrite() 함수 활용

## 💡아날로그 출력(PWM) 실습

### 🎯실습 목표

PWM 출력을 이용하여 LED 밝기를 조절하는 실습을 진행

### 🛠️회로 연결

- **LED 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  
![image](https://github.com/user-attachments/assets/551364d6-ee7e-4bd3-b9da-ed64de2ccee3)



### ✏️코드 작성

```cpp
const int ledPin = 4;
int brightness = 0;

void setup() {
  ledcSetup(0, 5000, 8);
  ledcAttachPin(ledPin, 0);
}

void loop() {
  for (brightness = 0; brightness <= 255; brightness++) {
    ledcWrite(0, brightness);
    delay(10);
  }
  for (brightness = 255; brightness >= 0; brightness--) {
    ledcWrite(0, brightness);
    delay(10);
  }
}
```
### 🔍결과

https://github.com/user-attachments/assets/2f0a7f7f-d5c8-4bec-98ca-2fbd9a2d97f4


---
## 📌ADC (Analog-to-Digital Converter)

### 📖ADC 개요
- ADC는 **아날로그 신호를 디지털 데이터로 변환** 하는 장치  
- ESP32 등 마이크로컨트롤러에서 센서 데이터를 읽을 때 사용  

## 🚀ESP32의 ADC 특징
- **12비트 분해능** (0~4095 범위)  
- 기본적으로 **0~3.3V 입력 지원** (전압 범위 조정 가능)  
- 여러 개의 ADC 핀을 제공 (ADC1과 ADC2로 구분)  

## ✅ADC 사용 방법 (Arduino IDE)
- `analogRead(pinNumber)` 함수를 사용하여 값을 읽음  
- 읽은 값을 실제 전압으로 변환하려면 전압 범위를 고려해야 함  

## 💡아날로그 입력(가변 저항) 실습

### 🎯실습 목표

가변 저항 값을 읽어 LED 밝기를 조절하는 실습을 진행합니다.

### 🛠️회로 연결

- **버튼 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  
- **LED 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  
![image](https://github.com/user-attachments/assets/e7e07125-75f8-4838-81cd-3698fc37de0f)

### ✏️코드 작성

```cpp
const int potPin = 34;
const int ledPin = 4;
int potValue = 0;

void setup() {
  ledcSetup(0, 5000, 8);
  ledcAttachPin(ledPin, 0);
}

void loop() {
  potValue = analogRead(potPin);
  int brightness = map(potValue, 0, 4095, 0, 255);
  ledcWrite(0, brightness);
  delay(10);
}

```
### 🔍결과


https://github.com/user-attachments/assets/fb161cb4-b77c-4dd6-bf28-ef1f2708146c


---

## 🔥 **결론 및 추가 실습 방향(4주차 진행 예정)**
- **아날로그 출력(PWM)** // PWM 출력을 이용하여 LED 밝기를 조절하는 실습을 진행
- **아날로그 입력(가변 저항)** // 가변 저항 값을 읽어 LED 밝기를 조절하는 실습을 진행