## 💡아날로그 출력 (PWM)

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

## 💡아날로그 입력 (가변 저항)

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