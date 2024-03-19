* 
## 1️⃣ arduino ide 2.3.2 설치

      https://www.arduino.cc/en/software 


위의 링크에 접속하여서 다운로드를 받는다 !!

### 1. 노트북 운영체제에 맞는 옵션 선택

![스크린샷(2)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/e2f8b98e-f04b-4f00-b4e6-632b6731fc06)

### 2. JUST DOWNLOAD!

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4b4d79e8-7a45-4c12-9d4e-f5fe31f3c7e0)

### 3. 따로 설정할 내용없이 계속 버튼 클릭: 설치과정

![image](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/137f8144-9114-4008-8e33-04db84797d74)

### 4. 파일 탐색기에서 설치 확인

![스크린샷(4)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/ff7f9c82-ef9f-46ff-9df7-7da8792bf477)


## 2️⃣ ESP32 보드 매니저 설정

### 1. 파일 > 기본 설정 > 추가 보드 관리자 URL

             https://[raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
### 2. 보드매니저 > 필터 검색... > esp32 by Espressif Systems 검색 후 설치

![스크린샷(5)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/b2e10aaa-0023-44a6-b8cc-f446fe09490b)

## 3️⃣ 보드 및 포트 선택 

### 1. 보드 선택 > _보드 및 포트를 선택하세요._ > 'DOIT ESP32 DEVKIT V1' 선택 후 확인

![스크린샷(6)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/4ec55db6-4e70-488f-9085-8ce0b677a021)

### 2. 포트 선택 > _보드 및 포트를 선택하세요._ > 'COM5 Serial Port (USB)' 선택 후 확인

![스크린샷(10)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/27e64217-2fd4-4c67-9d0c-edc663ce88e7)



## 4️⃣ 시리얼 드라이버 설치

### 1. 장치 관리자(제어판) > 포트 > CP210X 찾기

![스크린샷(7)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/a3cc4055-7fff-4907-84c2-18d9e26d6277)

### 2. CP210X 드라이버 다운로드

        https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

### 3. CP210X 드라이버 업데이트

![스크린샷(9)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/adfd7f4e-4256-4fd7-bdcf-f92bd43cbf0a)
 

## 5️⃣ Blink 실습 진행

### 1. 파일 > 예제 > 01.Basics > Blink

![스크린샷(11)](https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6e2a5603-df09-4cd5-b9c1-09e56cf1de70)

### 2. 보드 및 포트 선택 > 확인 > 업로드

https://github.com/gunwooP/24_SmartDevicePractice/assets/87624864/6d02ebfc-0b8f-4d18-8852-4dc91fd8c1ed

## 6️⃣ 에러 및 느낀점

* 업로드 버튼을 클릭하면 파란색 불빛이 깜박일 줄 알고 기다렸지만 그렇지 않았다. 출력 화면에 Connecting...이 나올 때 ESP32 오른쪽 아래 boot 버튼을 3초 정도 누르니까 파란색 불이 깜박였다. 

* 장치를 노트북에 직접 연결해서 실습을 해보니 신기하고 간단한 예제를 경험해 보니까 뿌듯했다. 


