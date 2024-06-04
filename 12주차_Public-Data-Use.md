## 🌳미세먼지 공공데이터 활용 신청

### 가입 및 로그인

      https://www.data.go.kr/index.do

  **-- 위의 링크를 통해 공공데이터포털에 접속**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d09b8b75-f152-45be-91f8-09ee24f1ff9a)

### 미세먼지 데이터 검색

  **-- Open API 데이터 활용**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/dafc9687-c4c3-4ca0-9883-4cb52ee6e716)

### 활용 신청

  **-- 신청 전에 먼저 회원가입 및 간편 로그인 진행**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/fe19d2e7-4309-4cee-8546-88bad7d2ec5e)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/2e0adb53-7188-4966-9556-fd1424b37b31)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ae70c72f-fd1e-4fb9-8538-76da11366f0f)

### 인증키 복사해 두기

  **-- 일반 암호화 & 복호화 인증키 기억**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/967e7609-838d-4b8b-a5f2-4d9be1b14286)

### 데이터 미리 보기

  **-- 아래 3개의 태그 활용 예정**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/42fdd452-6206-482a-9386-ecf48a7fb11e)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6df90576-ee5e-412a-a6a5-fcc997f18ae5)

## 📟OLED 디스플레이에 아이콘 표시

### 이미지 준비하기

  **-- OLED LCD size가 128 x 32 이므로 _하나의 아이콘 당 32 x 32 size로 준비하고 각각의 파일로 저장 (총 4개 )_**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4aa9676d-4cd6-437d-b01e-94e848cb57ba)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/1d8b68d8-6b76-45a4-b709-42446ca90847)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b4a6bf29-d362-4fcd-a98f-76e3c2ddba3d)

### images.h 파일 만들기

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/afe6f5a6-1844-48e8-9879-1ce450c75c99)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b200057c-5f74-4ffd-b4a2-bedaceaf06e4)

  **-- 배열 이름 "VeryGood"으로 변경**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/00f912f9-de23-45f4-9604-ca65fb01c159)

### 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/5555d9ad-ab08-4113-954e-1a5e952fd7eb)

### 프로젝트 코드 1

### 프로젝트 코드 10-1

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/708818b9-9888-43f8-a9b1-664564a40bca)

     #include <Wire.h>
     #include <Adafruit_GFX.h>
     #include <Adafruit_SSD1306.h>

     #include "images.h"  // 이미지 파일을 포함하는 헤더 파일

     #define SCREEN_WIDTH 128  // OLED 디스플레이의 너비 (픽셀 단위)
     #define SCREEN_HEIGHT 32  // OLED 디스플레이의 높이 (픽셀 단위)

     #define OLED_RESET -1        // 리셋 핀 번호 # (아두이노 리셋 핀을 공유하는 경우 -1)
     #define SCREEN_ADDRESS 0x3C  //128x64의 경우 0x3D, 128x32의 경우 0x3C
     Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

     void setup() {
       Serial.begin(115200);

       // SSD1306_SWITCHCAPVCC = 내부적으로 3.3V에서 디스플레이 전압 생성
       if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
         Serial.println(F("SSD1306 allocation failed"));
         for (;;)
           ;  // OLED초기화 실패시, 더 이상 진행하지 않음
       }

       // 초기 디스플레이 버퍼 내용을 화면에 표시합니다.
       // 라이브러리는 이를 Adafruit 스플래시 화면으로 초기화합니다.
       display.display();
       delay(2000);  // 2초간 대기

       display.clearDisplay();       // 디스플레이 지우기

       display.drawBitmap(
         0,
         0,
         VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

       display.drawBitmap(
         32,
         0,
         Good, 32, 32, 1);  // Good 이미지를 디스플레이에 그리기

       display.drawBitmap(
         64,
         0,
         Bad, 32, 32, 1);  // Bad 이미지를 디스플레이에 그리기

       display.drawBitmap(
         96,
         0,
         VeryBad, 32, 32, 1);  // VeryBad 이미지를 디스플레이에 그리기

       display.display();
     }

     void loop() {
     }

### 실행 결과

### 프로젝트 코드 10-2

### 실행 결과