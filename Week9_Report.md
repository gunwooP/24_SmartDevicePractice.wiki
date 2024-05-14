## 🅾 CoAP

* ### CoAP
**: Constrained Application Protocol**

_제약이 있는 장치들을 위한 특수한 인터넷 애플리케이션 프로토콜로서 RFC 7252에 정의되었다._

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ceda2f04-19a3-444f-9cf8-70fe765c6267)

## 🅾 MQTT & HTTP

* ### MQTT
**: Message Queuing Telemetry Transport**

* ### HTTP
**: HyperText Transfer Protocol**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/33711ea3-0185-40b3-bdef-f30a55e92355)

## 🅰 초음파 센서 거리 측정

**: 음파 파동을 사용하여 거리를 측정하는 초음파 센서를 ESP32에 연결해 거리를 측정하는 실습**

1. ### 준비물

_ESP32, ESP32 확장 실드, 초음파 센서_

2. ### 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6030e1ca-d207-4c6a-8631-5e28339a6a66)

3. ### Arduino 코드

![스크린샷(62)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/99315b6d-3217-465a-ae6e-1d175ef9ff20)

4. ### 시리얼 모니터 실행 결과 

![스크린샷(64)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6d8b26d6-18b2-422e-b198-88a7da6ba277)

## 🅱 초음파 센서값 Publish

1. ### 라이브러리 설치

![스크린샷(65)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/775209a2-5e2d-4be7-9af4-36dce03a2a86)

2. ### Arduino 코드

![스크린샷(68)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/c5c51b77-f209-428e-9739-d8637ab4d8d5)

ㅣ

![스크린샷(70)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d1c84fa5-4819-4380-be77-d1592f2a480f)

    1. 

    WiFiClient espClient; // espClient 선언
    PubSubClient client(espClient); // client 함수에 espClient 인자 존재

    2. 

    void reconnect() { // 반환값 없는 reconnect() 함수를 호출하여 MQTT Broker에 재연결 시도
      // 연결이 될 때까지 반복
      while (!client.connected()) { // 클라이언트가 연결되지 않는 한 계속 반복 수행
        Serial.print("MQTT 연결 시도 중..."); // 시리얼 모니터에 MQTT 연결 시도 중... 출력
        // 랜덤 클라이언트 ID 생성
        String clientId = "ESP32Client-"; // 문자열 clientId 선언 후 초기화
        clientId += String(random(0xffff), HEX); // 랜덤 16진수 값을 clientId에 더한다 (a += b -> a = a + b)
        Serial.print("클라이언트 ID: "); // 시리얼 모니터에 클라이언트 ID: 를 그대로 출력
        Serial.println(clientId); // clientId를 문자열로 출력한 뒤 줄바꿈
        // 연결 시도
        if (client.connect(clientId.c_str())) { // MQTT Broker에 연결 시도
          Serial.println("연결됨"); // 시리얼 모니터에 연결됨 출력 후 줄바꿈
        } else { // 연결이 실패할 경우 5초 후에 다시 시도
          Serial.print("실패, rc="); // 시리얼 모니터에 실패, rc= 출력
          Serial.print(client.state()); // 시리얼 모니터에 state() 함수의 값 출력
          Serial.println("5초 후 다시 시도"); // 시리얼 모니터에 5초 후 다시 시도 출력 후 줄바꿈
          // 5초 대기 후 다시 시도
          delay(5000); // delay 함수에 5000 인자 값
        } // else 중괄호
      } // if 중괄호
    } // while 중괄호

     3. 

     long now = millis(); // long 타입의 현재 시간을 밀리 단위로 가져온다
      if (now - lastMsgTime > 1000) {  // 1초가 초과했을 때 초음파 센서 값을 읽어 MQTT Topic에 발행 (1초 간격)
        lastMsgTime = now; // 마지막 메시지 시간을 현재 시간으로 업데이트 (대입)
        // 초음파 센서 값을 읽어옵니다.
        float sensorValue = readUltrasonicSensor(); // 실수형 sensorValue가 인자 없는 readUltrasonicSensor 객체를 생성
        char sensorString[8]; // 8개의 요소를 갖는 문자형 배열 선언
        dtostrf(sensorValue, 1, 2, sensorString); // 센서 값을 1자리 소수점으로 문자열로 변환합니다
        client.publish("user1/esp32/ultra", sensorString); // MQTT Topic에 센서 값을 발행
      } // if 중괄호
    }

     4.

     if (now - lastMsgTime > 1000) { // 1초가 초과했을 때 초음파 센서 값을 읽어 MQTT Topic에 발행 (1초 간격)
       lastMsgTime = now; // 마지막 메시지 시간을 현재 시간으로 업데이트 (대입)
       float sensorValue = readUltrasonicSensor(); // 실수형 sensorValue가 인자 없는 readUltrasonicSensor 객체를 생성
       char sensorString[8]; // 8개의 요소를 갖는 문자형 배열 선언
       dtostrf(sensorValue, 1, 2, sensorString); // 센서 값을 1자리 소수점으로 문자열로 변환합니다
       client.publish("user1/esp32/ultra", sensorString); // MQTT Topic에 센서 값을 발행
     } // if 중괄호

_// 6-2 코드에 대한 보충 설명은 위 코드 각 라인에 주석 처리 해놓음 !!_

3. ### MQTT Dashboard 앱 설치

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/089bbdb9-33d9-48f5-a265-b02a8f62cbd5)

4. ### 실행 결과

✅ _"초음파센서" 대시 보드 추가_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/5f64bb41-d8a9-443d-b9cc-abb7a7d4b25e)

✅ _"초음파센서" 대시 보드에 텍스트 위젯 추가_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/9e1ec108-ec18-46e2-aa5d-494145237708)

✅ _텍스트 위젯 설정_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/f39c2988-c945-4041-aab5-6790e615be87)

✅ _초음파 센서 실시간 거리 값 변화를 IoT MQTT Panel 앱에서 확인_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/5a5290b9-477e-4d98-bd44-cac216442929)

## 🅰 능동 부저 제어

1. ### 준비물

_ESP32, ESP32 확장 실드, 능동 부저_

2. ### 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/47243643-1054-4137-aee3-7295b4b0ab58)

3. ### Arduino 코드

![스크린샷(73)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/fbc107a9-ea56-4a55-853f-648a9eada3ed)

4. ### 실행 결과

https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/edd84f74-623f-46cb-b44a-3f00a6d41ba5

## 🅱 능동 부저 Subscriber

1. ### Arduino 코드

![스크린샷(74)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/0c632f13-6c81-4e22-a371-572290e04a42)

ㅣ

![스크린샷(75)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6edfc38f-62dd-415f-ab60-bd394aa44abe)

2. ### 실행 결과

✅ _"부저" 대시 보드 생성_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/02f53474-d1c7-416d-8be8-d6c4c2b469a6)

✅ _"부저" 대시 보드에 스위치 위젯 추가_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/f25f6ca0-be26-4294-97a3-84b67859b9e1)

✅ _스위치 위젯 설정_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/cebc80e8-fd5b-41af-b747-61b590509dd6)

✅ _대시 보드 앱에서 스위치 상태 변경_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/874a39fb-c881-4478-afec-965aae05944b)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/0118af24-ef0c-4f0b-b611-4ea5344f172f)

✅ _스위치 상태 변경에 따라 메세지 전송_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d492130f-34d3-432f-a651-fb3fa4f0aed8)

✅ _부저 소리 확인_

https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/c1729412-5fb6-4968-8a85-6ed7ea904ede


