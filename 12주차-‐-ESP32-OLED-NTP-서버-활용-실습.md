## 📖OLED (Organic Light Emitting Diode) 디스플레이란?

- **자체 발광** 디스플레이로, 백라이트 없이 픽셀이 직접 빛을 냄
- **장점**:
  - 얇고 가벼움
  - 낮은 전력 소비
  - 높은 명암비 및 넓은 시야각
- **활용 예시**:
  - 스마트워치, 피트니스 밴드, IoT 기기의 상태 표시 등

---

## 📖I2C (Inter-Integrated Circuit) 인터페이스란?

- **2선식 직렬 통신 방식**으로, 다음 두 가지 신호선 사용:
  - `SDA` (Serial Data Line)
  - `SCL` (Serial Clock Line)
- **구조**: 마스터-슬레이브 구조
  - 하나의 마스터가 여러 개의 슬레이브 장치를 제어
  - 각 슬레이브는 고유한 주소를 가짐
- **장점**:
  - 배선이 간단하고, 핀 수가 적게 듦
  - 여러 장치를 하나의 버스로 연결 가능

---

## 라이브러리 설치
Adafruit_SSD1306와 Adafruit_GFX 라이브러리 설치

![image](https://github.com/user-attachments/assets/d6c3133f-196d-413e-9e15-4d94440dbbde)

![image](https://github.com/user-attachments/assets/dc499ceb-5916-4f82-8a09-494301d64de0)

## ✅OLED 디스플레이 문자 출력

## 🛠️회로연결
![image](https://github.com/user-attachments/assets/e4b20c61-e518-47b7-8cbe-52ade08282dc)



## ✏️코드작성
```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```

## 🔥결과

![oled1](https://github.com/user-attachments/assets/83511a05-43de-43f4-880d-a06fed48f1f1)


---


## ✅OLED 디스플레이 현재 시간 출력





