## 프로젝트 준비하기

준비물: ESP32, ESP32 확장 실드, 토양 습도 센서

## 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/3a70f8d6-0e1f-4697-a62b-f6a2f837c32e)

## Arduino 코드

     const intsoilSensorPin = 34;
      voidsetup(){
      Serial.begin(115200);
      }
      voidloop(){
      Serial.print("토양습도센서값:");
      Serial.println(analogRead(soilSensorPin));
      delay(1000);
      }

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/28760b08-7cb5-4630-a353-5e9408f60002)

## 토양 센서값 읽기

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/1d60fed0-09fb-4220-80bb-959295eaa28f)

## 카카오톡 앱 설정하기

### 1. 카카오톡 개발자 사이트 가입

     https://developers.kakao.com/

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/12123bf5-8f8d-4330-a1b8-589a9684e145)

### 2. 앱 등록 및 정보설정

* **애플리케이션 추가하기**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/86bb681e-af5f-4e0d-a32e-7aa1fd8ed883)

* **REST API키 복사해 두기**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/7657ee0c-fe83-4599-8350-57c9b760f6a5)

* **Web 플랫폼 등록**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/15c12343-6983-4efa-9c9b-7a84af77cafd)

* **사이트 도메인 등록**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/31b06a2e-a473-49ce-8d4f-f42d7ca86111)

* **카카오톡 로그인 활성화**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d34f0760-0176-432e-ad6b-4df6332f279a)

* **Redirect URL에 아래 링크 주소를 저장**

      https://www.example.com/oauth

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/222b43ff-0e78-46e4-b2be-d1ab99b5361b)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/415e80f1-1b88-4b63-8f7b-05e7a9e0a29c)

* **동의항목 > 카카오톡 메시지 전송 > 설정**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/133324c1-9fcf-436e-88b5-53ef9cf16f29)

* **선택 동의 > 동의 목적 > 저장**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/8891baf0-4bc0-484a-ac57-4618ac275d4d)

### 3. Access 토큰 발급 받기

**• Redirect URI로 인가 코드(Authorization code) 전달받기** 

**-- 브라우저 주소창에서 code= 이후의 값을 복사해 둡니다**

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/eb496512-d637-49bb-a108-c798d7943505)

**• Refresh 토큰 및 Access 토큰 받기**

**-- curl 명령**
## 프로젝트 코드 1

## 프로젝트 코드 2

## 실행 결과