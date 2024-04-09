# ⏰웹 서버 만들기
## ✅✅ 5-1 Arduino Code
    #include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
    #include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

    const char* ssid = "AndroidHotspot8301";             // 연결할 Wi-Fi의 SSID를 입력합니다.
    const char* password = "12345678";     // Wi-Fi의 비밀번호를 입력합니다.

    WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

    void handleRoot() {
      server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
    }

    void setup() {
      Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

      WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
      Serial.println("Connected to WiFi");           
      while (WiFi.status() != WL_CONNECTED) {
        delay(1000);
        Serial.print(".");
      }

      server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

      while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
          delay(500);
          Serial.print(".");
      }

      Serial.println("");
      Serial.println("WiFi connected.");
      Serial.println("IP address: ");
      Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

       server.begin();                                // 서버를 시작합니다.
    }

    void loop() {
      server.handleClient();                         // 클라이언트의 요청을 처리합니다.
    }

**Wi-Fi의 SSID와 PW를 수정하고 업로드한다.**

_SSID: AndroidHotspot8301_

  _PW: 12345678_
## ✅ 모바일 핫스팟 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/5a772a3a-5aa1-4852-aa52-91cecd144e20)

_-> 안드로이드 모바일 기기를 통해 핫스팟을 켜서 노트북과 ESP32를 연결한다._
## 시리얼 모니터 IP 주소

![스크린샷(37)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/65ddb5d2-405c-453a-a9a7-f3e91ab19ec5)

**웹 페이지 접속 및 출력**

![스크린샷(38)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/9aa6995c-da58-4dbc-8a95-f312f25c7d0c)

# ⌛HTML 글씨 변경

## Arduino Code

    const char index_html[] PROGMEM = R"rawliteral(
    <p style="font-family: georgia"> Hello from ESP32!</p>
    <p style="color: red"> Hello from ESP32!</p>
    <p style="font-size: 300%"> Hello from ESP32!</p> 
    )rawliteral";

## ✅ 출력 결과

![스크린샷(41)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/f137ec31-381a-4c76-8cab-85e15e529a02)

_Style > Color > Size 순_

# ⌚강의 내용 정리
## ✅✅ 팀 버너스 리

* _영국의 컴퓨터 과학자_

* _WWW(World Wide Web)의 창시자_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/5177f806-f6e2-4d8e-8c29-5fe0e8aed7ec)

## ✅✅✅ OSI 7 Layer

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4bb5bc6f-3034-493c-a6a7-a672d0605769)

**계층 키워드**

_7. 응용: UI_

_6. 표현: 암호화_

_5. 세션: 연결_

_4. 전송: TCP_

_3. 네트워크: IP_

_2. 데이터링크: 스위치_

_1. 물리: 허브_

## ✅✅✅✅ DHCP란 ??

**= Dynamic Host Configuration Protocol**

* _네트워크 장치에 자동으로 IP 주소를 할당하는 프로토콜_
* _네트워크 관리를 간소화하고 IP 주소 사용을 효율적으로 만듦_





