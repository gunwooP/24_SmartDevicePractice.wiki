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

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6d66cc32-1502-4a0f-9181-0724ecd89b5f)

     const unsigned char VeryGood [] PROGMEM = {
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0x00, 0x00, 0x00, 0x0f, 
	     0x00, 0x00, 0x00, 0x3f, 0x00, 0x00, 0x00, 0x7f, 0x00, 0x00, 0x01, 0xff, 0x00, 0x00, 0x03, 0xff, 
	     0x00, 0x00, 0x07, 0xfc, 0x00, 0x00, 0x0f, 0xf8, 0x00, 0x00, 0x3f, 0xe0, 0x00, 0x00, 0x7f, 0xc0, 
	     0x00, 0x00, 0xff, 0x80, 0x00, 0x01, 0xfe, 0x00, 0x00, 0x03, 0xfc, 0x00, 0x00, 0x03, 0xf8, 0x00, 
	     0x00, 0x07, 0xf0, 0x00, 0x00, 0x0f, 0xe0, 0x00, 0x00, 0x1f, 0xc0, 0x00, 0x00, 0x1f, 0xc0, 0x00, 
	     0x00, 0x3f, 0x80, 0x00, 0x00, 0x7f, 0x00, 0x00, 0x00, 0x7e, 0x00, 0x00, 0x00, 0xfe, 0x00, 0x00, 
	     0x00, 0xfc, 0x00, 0x00, 0x01, 0xf8, 0x00, 0x00, 0x01, 0xf8, 0x00, 0x00, 0x03, 0xf0, 0x00, 0x00
     };

     const unsigned char Good [] PROGMEM = {
	     0x00, 0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0xff, 0x00, 0x00, 0x07, 0xff, 0x00, 0x00, 0x1f, 0xf0, 
	     0x00, 0x00, 0x7f, 0x00, 0x00, 0x01, 0xfc, 0x00, 0x00, 0x03, 0xf0, 0x00, 0x00, 0x0f, 0xc0, 0x00, 
	     0x00, 0x1f, 0x00, 0x00, 0x00, 0x3e, 0x00, 0x00, 0x00, 0x3c, 0x00, 0x00, 0x00, 0x78, 0x00, 0x00, 
	     0x00, 0xf0, 0x00, 0x00, 0x01, 0xe0, 0x00, 0x00, 0x03, 0xc0, 0x00, 0x00, 0x03, 0x80, 0x00, 0x00, 
	     0x07, 0x80, 0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x0f, 0x00, 0x00, 0x00, 0x0e, 0x00, 0x00, 0x00, 
	     0x1e, 0x00, 0x03, 0x00, 0x1c, 0x00, 0x07, 0x80, 0x3c, 0x00, 0x07, 0x80, 0x3c, 0x00, 0x07, 0xc0, 
	     0x38, 0x00, 0x07, 0xc0, 0x38, 0x00, 0x07, 0xc0, 0x38, 0x00, 0x07, 0x80, 0x78, 0x00, 0x03, 0x80, 
	     0x78, 0x00, 0x00, 0x00, 0x70, 0x00, 0x00, 0x00, 0x70, 0x00, 0x00, 0x00, 0x70, 0x00, 0x00, 0x00
     };

     const unsigned char Bad [] PROGMEM = {
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0x00, 0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x1f, 
	     0x00, 0x00, 0x00, 0x3f, 0x00, 0x00, 0x00, 0xff, 0x00, 0x00, 0x01, 0xff, 0x00, 0x00, 0x07, 0xff, 
	     0x00, 0x00, 0x0f, 0xfc, 0x00, 0x00, 0x1f, 0xf0, 0x00, 0x00, 0x3f, 0xe0, 0x00, 0x00, 0x7f, 0x80, 
	     0x00, 0x00, 0xff, 0x00, 0x00, 0x01, 0xfe, 0x00, 0x00, 0x03, 0xfc, 0x00, 0x00, 0x07, 0xf8, 0x00, 
	     0x00, 0x0f, 0xf0, 0x00, 0x00, 0x1f, 0xe0, 0x00, 0x00, 0x1f, 0xc0, 0x00, 0x00, 0x3f, 0x80, 0x00, 
	     0x00, 0x7f, 0x00, 0x00, 0x00, 0xfe, 0x00, 0x00, 0x00, 0xfe, 0x00, 0x00, 0x01, 0xfc, 0x00, 0x00, 
	     0x01, 0xf8, 0x00, 0x00, 0x03, 0xf8, 0x00, 0x00, 0x03, 0xf0, 0x00, 0x00, 0x07, 0xf0, 0x00, 0x00
     };

     const unsigned char VeryBad [] PROGMEM = {
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 
	     0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0x00, 0x00, 0x00, 0x0f, 
	     0x00, 0x00, 0x00, 0x3f, 0x00, 0x00, 0x00, 0x7f, 0x00, 0x00, 0x01, 0xff, 0x00, 0x00, 0x03, 0xff, 
	     0x00, 0x00, 0x0f, 0xfe, 0x00, 0x00, 0x1f, 0xf8, 0x00, 0x00, 0x3f, 0xf0, 0x00, 0x00, 0x7f, 0xc0, 
	     0x00, 0x00, 0xff, 0x80, 0x00, 0x01, 0xfe, 0x00, 0x00, 0x03, 0xfc, 0x00, 0x00, 0x07, 0xf8, 0x00, 
	     0x00, 0x0f, 0xf0, 0x00, 0x00, 0x0f, 0xe0, 0x00, 0x00, 0x1f, 0xc0, 0x00, 0x00, 0x3f, 0x80, 0x00, 
	     0x00, 0x7f, 0x00, 0x00, 0x00, 0x7f, 0x00, 0x00, 0x00, 0xfe, 0x00, 0x00, 0x00, 0xfc, 0x00, 0x00, 
	     0x01, 0xf8, 0x00, 0x00, 0x03, 0xf8, 0x00, 0x00, 0x03, 0xf0, 0x00, 0x00, 0x07, 0xf0, 0x00, 0x00
     };

### 프로젝트 코드 2

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/92c9eede-f8d4-4b87-b17c-c8599ec6677b)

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

![10-1](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ed6b8837-6dd4-4fc3-b171-de9d7a72cc83)

### 프로젝트 코드 10-2

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/36694c66-8221-470c-bbb3-481658af4e4d)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/cbfd22b4-55dd-4c9c-b1f7-cd5a8ceb47eb)

     #include <Wire.h>
     #include <Adafruit_GFX.h>
     #include <Adafruit_SSD1306.h>

     #include <WiFi.h>
     #include <time.h>

     #include "images.h"  // 이미지 파일을 포함하는 헤더 파일

     const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
     const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호
     const int httpPort = 80;

     const char* apiKey = "KxUwYnsTwupDGZaymV6gEPF1LS%2BhmuALUZMguQbFDa6ZvuG6O5dy%2BWPgc6%2FJk4deTOnPOosebmo7BxdLthM7pw%3D%3D";
     const char* version = "&ver=1.3";
     const char* server = "apis.data.go.kr";
     const char* stationName = "과천동";
     const char* returnType = "xml";  //or json
     const char* numOfRows = "1";
     const char* pageNo = "1";
     const char* dataTerm = "DAILY";

     WiFiClient client;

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

       WiFi.mode(WIFI_STA);
       WiFi.begin(ssid, password);
       Serial.println("\nConnecting to WiFi");
       while (WiFi.status() != WL_CONNECTED) {
         Serial.print(".");
         delay(1000);
       }
       Serial.println("\nWiFi is connected");

       display.clearDisplay();       // 디스플레이 지우기
       display.setTextSize(1);       // 텍스트 크기를 1로 설정
       display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
       display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

       display.drawBitmap(
         0,
         0,
         VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

       display.display();
     }

     void loop() {
       String a[3];
       int i = 0;
       String dateNtime;
       String pm10Val;
       String pm10Grade;
       String tmp_str;
       static int IntervalReq = 1800;  // 30분을 초단위로 계산

       if (IntervalReq++ > 1800) {  //30분 간격으로 data요청
         IntervalReq = 0;
         Requesthttp();
       };

       delay(50);
       while (client.available()) {

         String line = client.readStringUntil('\n');
         Serial.println(line);

         i = line.indexOf("</dataTime>");
         if (i > 0) {
           tmp_str = "<dataTime>";
           dateNtime = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
           Serial.println(dateNtime);
         }

         i = line.indexOf("</pm10Value>");

         if (i > 0) {
           tmp_str = "<pm10Value>";
           pm10Val = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
           Serial.println(pm10Val);
         }

         i = line.indexOf("</pm10Grade>");

         if (i > 0) {
           tmp_str = "<pm10Grade>";
           pm10Grade = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
           Serial.println(pm10Grade);
           client.stop();
           display.clearDisplay();
           displayIcon(atoi(pm10Grade.c_str()));  // 등급에 따라 해당 아이콘 그리기
           displayString(dateNtime, pm10Val);     // 날짜 및 시간과 미세먼지 농도 표시
           display.display();
           break;
         }
       }

       delay(1000);
     }

     void Requesthttp() {
       if (client.connect(server, httpPort)) {
         Serial.println("\nSuccessed connection, and request http protocol");

         // HTTP 요청을 보냄
         client.print(String("Get /B552584/ArpltnInforInqireSvc"));
         client.print(String("/getMsrstnAcctoRltmMesureDnsty?serviceKey="));
         client.print(String(apiKey));
         client.print(String("&returnType=") + String(returnType));
         client.print(String("&numOfRows=") + String(numOfRows));
         client.print(String("&pageNo=") + String(pageNo));
         // URL 인코딩하여 문자열 전송
         client.print(String("&stationName=") + urlencode(String(stationName)));
         client.print(String("&dataTerm=") + String(dataTerm));
         client.print(String(version));
         client.print(String(" HTTP/1.1\r\n"));
         client.print(String("Host: ") + String(server) + String("\r\n"));
         client.print(String("Connection: close\r\n"));
         client.print(String("\r\n\r\n"));
       } else {
         Serial.println("\nfailed connection");
       }
     }

     void displayString(String dnt, String pmval) {
       display.setCursor(50, 3);
       display.println(dnt.substring(0, 10));  // 날짜를 디스플레이에 출력
       display.setCursor(50, 13);
       display.println(dnt.substring(11));  // 시간을 디스플레이에 출력
       display.setCursor(50, 23);
       display.print(pmval);
       display.println(" ug/m^3");  // 미세먼지 농도를 디스플레이에 출력
     }

     void displayIcon(int grade) {
       switch (grade) {
         case 1:
           display.drawBitmap(
             0,
             0,
             VeryGood, 32, 32, 1);  // VeryGood 아이콘을 디스플레이에 그리기
           break;
         case 2:
           display.drawBitmap(
             0,
             0,
             Good, 32, 32, 1);  // Good 아이콘을 디스플레이에 그리기
           break;
         case 3:
           display.drawBitmap(
             0,
             0,
             Bad, 32, 32, 1);  // Bad 아이콘을 디스플레이에 그리기
           break;
         case 4:
           display.drawBitmap(
             0,
             0,
             VeryBad, 32, 32, 1);  // VeryBad 아이콘을 디스플레이에 그리기
           break;
       }
     }

     String urlencode(String str) {
       String encodedString = "";
       char c;
       char code0;
       char code1;
       for (int i = 0; i < str.length(); i++) {
         c = str.charAt(i);
         if (c == ' ') {
           encodedString += '+';
         } else if (isalnum(c)) {
           encodedString += c;
         } else {
           code1 = (c & 0xf) + '0';
           if ((c & 0xf) > 9) {
             code1 = (c & 0xf) - 10 + 'A';
           }
           c = (c >> 4) & 0xf;
           code0 = c + '0';
           if (c > 9) {
             code0 = c - 10 + 'A';
           }
           encodedString += '%';
           encodedString += code0;
           encodedString += code1;
         }
        }
       return encodedString;
     }

### 실행 결과

![10-2](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b2bd731a-0900-4212-b3b4-a8e0480e8517)

### REST API
**: REpresentational State Transfer API**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/c60c4aeb-2983-430d-8ae0-b978b8228bfc)

_웹 개발에서 사용되는 프로그래밍 인터페이스를 의미하며 HTTP 요청을 통해 특정 리소스에 접근하고 데이터를 주고받을 수 있는 방법을 제공한다. 이는 클라이언트와 서버 간의 통신을 단순하게 만들어주며, 웹 응용 프로그램의 효율성과 확장성을 향상시킨다. 또한 다양한 형태의 데이터를 다루고 다양한 플랫폼과 언어에서 사용할 수 있어 많은 웹 개발자들에게 인기가 있다. REST API를 통해 다양한 서비스와 시스템을 연결하고 데이터를 공유하는 등 다양한 웹 개발 작업을 보다 효과적으로 수행할 수 있다._

### 용어 정리

**LCD (Liquid Crystal Display)**

_: 액정 표시 장치_

**OLED (Organic Light Emitting Diodes)**

_: 유기 발광 다이오드_

**parsing (파싱)**

_: 구문 분석_