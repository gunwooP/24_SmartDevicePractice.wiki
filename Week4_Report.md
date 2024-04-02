# BLUETOOTH⏩

## ✅ 클래식 방식
### 1. Arduino 코드
_파일 > 예제 > BluetoothSerial > SerialToSerialIBT_

![스크린샷(25)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/e0e83a30-8ea4-4d29-acaa-c75c60622560)

![스크린샷(24)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/dad6a47e-6b0c-4b4f-a439-1dabd36272e2)

_나만의 디바이스 이름을 설정해준다 !!_

### 2. 어플리케이션 설치
_Android 폰 > Play 스토어 > Serial Bluetooth Terminal 검색 후 설치_

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/10a36841-d55b-420c-b8a5-d091f2ad7474)

### 3. 블루투스 기기 등록

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/474329c9-a054-4164-8562-7d02e156ff3c)

### 4. 데이터 송수신 실행 결과
_App > Menu > Devices > PARK-BT-Slave_


## ✅ BLE 방식
**: Bluetooth Low Energy (저전력 블루투스)**

### 1. 준비물
_ESP32, ESP32 확장 실드, RGB LED 모듈, 점퍼 케이블_
### 2. 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/238b02ac-0398-4fca-9ca3-23d92a932566)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/557924d9-8519-418a-9667-0c1ccb73bc28)

### 3. RGB모듈 제어

                   #define RED_PIN 4   // 빨간색 핀
                   #define GREEN_PIN 15 // 초록색 핀
                   #define BLUE_PIN 2  // 파란색 핀

                   void setup() {
                     pinMode(RED_PIN, OUTPUT);
                     pinMode(GREEN_PIN, OUTPUT);
                     pinMode(BLUE_PIN, OUTPUT);
  
                     // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
                     digitalWrite(RED_PIN, HIGH);
                     digitalWrite(GREEN_PIN, HIGH);
                     digitalWrite(BLUE_PIN, HIGH);
                  }

                  void loop() {
                    // 빨강
                    analogWrite(RED_PIN, 0);
                    analogWrite(GREEN_PIN, 255);
                    analogWrite(BLUE_PIN, 255);
                    delay(1000);

                    // 초록
                    analogWrite(RED_PIN, 255);
                    analogWrite(GREEN_PIN, 0);
                    analogWrite(BLUE_PIN, 255);
                    delay(1000);

                    // 파랑
                    analogWrite(RED_PIN, 255);
                    analogWrite(GREEN_PIN, 255);
                    analogWrite(BLUE_PIN, 0);
                    delay(1000);

                    // 백색
                    analogWrite(RED_PIN, 0);
                    analogWrite(GREEN_PIN, 0);
                    analogWrite(BLUE_PIN, 0);
                    delay(1000);

                    // 끄기
                    analogWrite(RED_PIN, 255);
                    analogWrite(GREEN_PIN, 255);
                    analogWrite(BLUE_PIN, 255);
                    delay(1000);
                  }
