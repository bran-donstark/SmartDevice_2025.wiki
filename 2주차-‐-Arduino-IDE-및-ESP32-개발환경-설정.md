# 1. Arduino IDE 설치

### 요구사항
- Arduino IDE 최신 버전 다운로드
- Windows, macOS, Linux 환경 지원

### 설치 단계
1. [Arduino 공식 웹사이트](https://www.arduino.cc/en/software)에서 설치 파일 다운로드
2. 설치 프로그램 실행 및 안내에 따라 설치 진행
3. 설치 완료 후 Arduino IDE 실행

## 2. ESP32 보드 매니저 추가

### ESP32 보드 URL 추가
1. **파일(File) > 기본 설정(Preferences)** 메뉴로 이동
2. "추가적인 보드 매니저 URL" 입력란에 아래 URL 추가:
   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```
3. "확인" 버튼 클릭

### ESP32 보드 설치
1. **도구(Tools) > 보드(Board) > 보드 매니저(Board Manager)** 선택
2. 검색 창에 "ESP32" 입력
3. "ESP32 by Espressif Systems" 선택 후 "설치(Install)" 클릭

## 3. ESP32 개발환경 설정

### 포트 및 보드 선택
1. **도구(Tools) > 보드(Board) > ESP32 Dev Module** 선택
2. **도구(Tools) > 포트(Port)**에서 ESP32 연결된 포트 선택

### 예제 코드 업로드
1. **파일(File) > 예제(Examples) > WiFi > SimpleWiFiServer** 선택
2. 업로드 버튼 클릭하여 ESP32에 코드 전송
3. 시리얼 모니터에서 실행 결과 확인

## 4. 문제 해결
- 포트 인식 안됨: 드라이버 재설치
- 업로드 실패: 보드 선택 및 포트 확인
- WiFi 연결 문제: 네트워크 설정 재확인

## 5. 결론
ESP32 개발환경 설정을 통해 Arduino IDE에서 ESP32 코딩 및 디버깅이 가능해졌습니다.
