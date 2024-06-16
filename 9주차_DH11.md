# ☝DH11 온습도 제어

## 준비물

_ESP32, ESP32 확장 실드, DH11 센서 모듈_

## 회로 연결

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/81d994ac-eee2-4fcb-9194-f9357fd28aa6)

_S, V, G 순서 주의해서 연결하기 !!_

## 라이브러리 설치

![스크린샷(56)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/bf804f25-122a-462d-b2ad-5de04fc5700a)

## 온습도 센서값 읽는 함수

          float temperature = dht.readTemperature();
          float humidity = dht.readHumidity();

## 시리얼 모니터 출력 결과

![스크린샷(51)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/66bfe1c3-27a5-45a7-98bf-29ee1ea4c339)

# ✌DH11 온습도 표시 (웹 서버)

## Arduino 코드

![스크린샷(53)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/c7c479a0-54cd-4c46-8b15-98954e4b1c43)

![스크린샷(54)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/99bfa207-6aa6-40b3-a07d-ff5ef46c9efe)

![스크린샷(55)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/d6280bab-f645-4f10-bf78-c8b2776cb370)

## 시리얼 모니터에서 IP 주소 확인

![스크린샷(49)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/0da39e98-ab24-482b-9c3d-55d5fa47af10)

**웹 서버 실행 결과**

![스크린샷(50)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/907a790a-5653-4fcc-a7ed-890bdb2b9603)

## ✍Port
**: 항구: 배가 정박하는 곳: (인터넷에 비유하자면) 클라이언트가 어떤 특정한 서버에 접속했을 때 정박하는 곳이다.**
### 공유기

_무선 공유기 = Wi-Fi_

_공유기도 IP를 할당받는다._

* _공인 IP: 공유기의 IP_
* _사설 IP: 공유기에 연결된 기기들의 IP_

_장점: 경제적인 부담을 경감시킬 수 있다._


### 포트 번호

_80번 포트: HTTP (WINDOWS)_

_8080번 포트: HTTP (MAC)_

_23번 포트: TELNET_

_22번 포트: SSH_

## ✍Port Forwarding
: **공유기를 통해 사용자들이 사설 IP로 접속할 수 있게 하는 방법**

### IP 확인

![스크린샷(57)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ab617ca8-4896-4108-b0e2-37294066fdab)

_> 명령 프롬프트 창에서 ipconfig 입력_

![스크린샷(58)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/cc02d111-3e43-4491-ae0d-bf8431b5558c)

_--나의 IPv4 주소는_ **192.168.123.105**

### 이미지 뷰

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b2044f4d-fe02-4d7d-9464-e7c413b4b628)
