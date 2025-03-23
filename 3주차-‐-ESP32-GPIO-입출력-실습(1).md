# ESP32 GPIO 입출력 실습 보고서

## 1. 개요

이 보고서는 ESP32의 GPIO(General Purpose Input/Output) 핀을 활용하여 디지털 및 아날로그 입출력을 제어하는 방법을 학습하기 위한 실습 내용을 다룹니다.

### 학습 목표

- ESP32에서 GPIO 핀을 설정하고 사용하는 방법을 이해한다.
- 디지털 출력 및 입력을 통해 LED 및 버튼을 제어하는 실습을 진행한다.
- 아날로그 출력(PWM) 및 입력(ADC)을 활용하여 LED 밝기를 조절하는 실습을 수행한다.

### 핵심 키워드

ESP32, GPIO, 디지털 입력, 디지털 출력, 아날로그 입력, 아날로그 출력, PWM, ADC

### 준비물

- ESP32 개발 보드  
- ESP32 확장 실드 (선택 사항)  
- LED 모듈  
- 버튼 모듈  
- 가변 저항 모듈  
- 점퍼 케이블  

---

## 2. ESP32 GPIO 개요

ESP32는 다양한 GPIO 핀을 제공하며, 이를 통해 디지털 및 아날로그 입출력을 수행할 수 있습니다.

### ✅ GPIO 주요 사항

- **디지털 출력**: HIGH(1) 또는 LOW(0) 신호를 출력할 수 있음.
- **디지털 입력**: 버튼 등의 외부 신호를 읽을 수 있음.
- **아날로그 출력(PWM, DAC)**: PWM 방식으로 LED 밝기 또는 모터 속도를 제어할 수 있음.
- **아날로그 입력(ADC)**: 가변 저항 등의 아날로그 센서 값을 읽을 수 있음.

### ✅ ESP32 GPIO 핀 구조

- **사용 가능 핀**: EN, VIN, 3V3, GND 핀 및 입력 전용 핀(34, 35, 36, 39) 제외하고 사용 가능
- **PWM 출력 가능 핀**: GPIO 0-19, 21-23, 25-27, 32-33
- **DAC 출력 가능 핀**: GPIO 25, 26
- **ADC 입력 가능 핀**: GPIO 36-39 (ADC1), GPIO 0, 2, 4, 12-15, 25-27 (ADC2)

---

## 3. 디지털 출력 (LED 제어)

### 실습 목표

ESP32의 디지털 출력을 이용하여 LED를 켜고 끄는 실습을 진행합니다.

### 회로 연결

- **LED 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  

### 코드 작성

```cpp
const int ledPin = 4; // D4 핀에 LED 연결

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // LED ON
  delay(1000);                // 1초 대기
  digitalWrite(ledPin, LOW);  // LED OFF
  delay(1000);                // 1초 대기
}
```

---

## 4. 디지털 입력 (버튼 제어)

### 실습 목표

ESP32의 디지털 입력을 이용하여 버튼 상태를 감지하고, 이를 통해 LED를 제어하는 실습을 진행합니다.

### 회로 연결

- **버튼 모듈**  
  - **S(신호)**: D5  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  
- **LED 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  

### 코드 작성

```cpp
const int ledPin = 4;    // D4 핀에 LED 연결
const int buttonPin = 5; // D5 핀에 버튼 연결
int buttonState = 0;     // 버튼 상태 변수

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin); // 버튼 상태 읽기

  if (buttonState == HIGH) {
    digitalWrite(ledPin, HIGH); // 버튼이 눌리면 LED ON
  } else {
    digitalWrite(ledPin, LOW);  // 버튼이 눌리지 않으면 LED OFF
  }
}
```

---

## 5. 아날로그 입력 (가변 저항을 통한 LED 밝기 제어)

### 실습 목표

가변 저항으로부터 아날로그 입력을 받아 LED의 밝기를 제어하는 실습을 진행합니다.

### 회로 연결

- **가변 저항 모듈**  
  - **S(신호)**: VP(A0)  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  
- **LED 모듈**  
  - **S(신호)**: D4  
  - **VCC(전원)**: 3.3V  
  - **GND(접지)**: GND  

### 코드 작성

```cpp
const int ledPin = 4;     // D4 핀에 LED 연결
const int potPin = 36;    // VP(A0) 핀에 가변 저항 연결
int sensorValue = 0;      // 센서 값 저장 변수

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  sensorValue = analogRead(potPin); // 가변 저항 값 읽기
  int brightness = map(sensorValue, 0, 4095, 0, 255); // 밝기 변환
  analogWrite(ledPin, brightness); // LED 밝기 조절
}
```

---

## 6. 결론

이 실습을 통해 ESP32의 GPIO를 활용하여 디지털 및 아날로그 입출력을 제어하는 방법을 학습하였습니다. 이를 바탕으로 다양한 센서 및 액추에이터를 활용한 프로젝트를 수행할 수 있습니다.