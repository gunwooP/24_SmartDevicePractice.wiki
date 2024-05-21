![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/84320471-e649-4533-83fc-3e1bb2e807b3)

# Firebase 프로젝트 만들기

## 1. 구글 계정 로그인

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/17f8356a-e2eb-49a8-b38b-9fb73a9687a4)

## 2. 프로젝트 만들기 선택

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6c8669f7-ce46-48d1-aa9b-ef3eccc2320a)

## 3. 프로젝트 이름 입력 및 진행

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/85596ef3-d8a0-44e9-8eaa-a5477698eea5)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/2a633357-3bb8-49b9-8f32-9db63b2bda0b)

## 4. Firebase 프로젝트 생성 완료

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b30193f3-b070-4257-9bcb-2c75a5a1fde2)

# Realtime Database 설정

## 1. 빌드 > Realtime Database

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/195042d9-8a1a-432e-a6c4-b0b4e2f27276)

## 2. 데이터베이스 만들기 클릭

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/0367d9c3-a725-494a-85bf-544b095685e3)

## 3. 위치 설정 && 테스트 모드

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/12f37c4a-e370-4f7c-bf11-eeb62571ad01)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ced528d5-6b7f-4e29-be48-861df5722142)

## 4. URL 복사 및 DB 규칙 설정

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/f927e193-298b-4fe2-8fa5-df7481eaa27d)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/0368a8e2-9811-4774-819f-b58837892e32)

# Firebase 인증 등록

## 1. 빌드 > Authentication

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/67da8ad1-69c8-429c-b82b-55b4f9370b75)

## 2. 시작하기 클릭

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d8c94264-8b2f-4496-b75c-536419234481)

## 3. 익명 선택 및 사용 설정 ON

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/46ce1dd7-a61d-4685-995b-0624ac72c115)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/a7a58cb4-3cd9-4298-bb61-ea40fe7443b7)

# WEB API KEY 받기

## 1. 프로젝트 설정

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/43a95bea-7bfd-4687-abbf-e5f282fb6f7e)

## 2. WEB API KEY 확인 및 복사

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4723440e-50e9-4e54-8e82-6478b0903c7c)

# 라이브러리 설치

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/a642d1db-b068-4bcc-b41d-e5d9b2067d75)

_% 가장 최신 버전에서 에러가 발생하여서 4.3.10 버전으로 다운로드해야 함 %_

# 프로젝트 코드

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/f65c5c03-7f30-4a41-bd51-9f0bf6ac7205)

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/eb0030e1-7ce6-425c-a4cf-46290a2735bb)

# 실행 결과

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/c166babb-7bc2-49f7-860d-19163b55c81d)

_% Firebase의 ledState값에 따라 ESP32의 내장 LED가 켜지거나 꺼짐을 확인할 수 있음 %_

# 빛 감지 센서값 읽기 

## 준비물

_ESP32, ESP32 확장 실드, 빛 감지 센서_

## 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4da2fcd0-e69d-416d-9631-d711eea76252)

## Arduino 코드

    int sensorPin = 34;
    int value = 0;

    void setup() {
      Serial.begin(115200);
    }

    void loop() {
      value = analogRead(sensorPin);

      Serial.println(value);

      delay(500);
    }

## 시리얼 모니터 실행 결과



https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/fea28356-eb86-4240-a296-92813f451952



# 빛 센서값 데이터 로깅
# Firebase의 데이터 활용