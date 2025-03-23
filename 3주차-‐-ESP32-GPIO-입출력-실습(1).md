2. ESP32 GPIO 개요
ESP32는 다양한 GPIO 핀을 제공하며, 이를 통해 디지털 및 아날로그 입출력을 수행할 수 있습니다.​

✅ GPIO 주요 사항
디지털 출력: HIGH(1) 또는 LOW(0) 신호를 출력할 수 있음.​

디지털 입력: 버튼 등의 외부 신호를 읽을 수 있음.​

아날로그 출력(PWM, DAC): PWM 방식으로 LED 밝기 또는 모터 속도를 제어할 수 있음.​

아날로그 입력(ADC): 가변 저항 등의 아날로그 센서 값을 읽을 수 있음.​

✅ ESP32 GPIO 핀 구조
EN, VIN, 3V3, GND 핀 및 입력 전용 핀(34, 35, 36, 39) 제외하고 사용 가능.​

PWM 출력: GPIO 0-19, 21-23, 25-27, 32-33​
[GitHub](https://github.com/alwint3r/esp32-read-multiple-gpio-pins?utm_source=chatgpt.com)

DAC 출력: GPIO 25, 26​
[GitHub](https://github.com/espressif/arduino-esp32/blob/master/cores/esp32/io_pin_remap.h?utm_source=chatgpt.com)

ADC 입력: GPIO 36-39 (ADC1), GPIO 0, 2, 4, 12-15, 25-27 (ADC2)