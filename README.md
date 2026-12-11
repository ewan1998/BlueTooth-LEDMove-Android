# 블루투스 LED 제어 앱 (Android)

블루투스(HC-06)로 아두이노와 연결해 **LED 8개를 켜고 끄거나 좌우로 흐르게 하고, 조이스틱 값을 받아 보는** 안드로이드 앱입니다.
펌웨어는 [BlueTooth-LEDMove-Uno](https://github.com/ewan1998/BlueTooth-LEDMove-Uno) 저장소에 있습니다.

## 주요 기능

| 메뉴 | 기능 |
|---|---|
| **LED** | LED 1~8 개별 ON/OFF, 오른쪽·왼쪽으로 흐르기, 전송, 초기화 |
| **Joystick** | 보드의 조이스틱 X·Y 값과 버튼 입력을 받아 표시, 시작/정지/초기화 |
| **Author / ThinkerCad / Wokwi** | 제작자 소개, 회로 설계·시뮬레이션 자료 |

## 동작 방식

앱과 보드는 **Firmata 프로토콜**로 통신하고, 사용자 정의 명령(SysEx)을 보냅니다.

| 명령 | 코드 |
|---|---|
| LED 1~8 토글 | `0x11`, `0x22`, … `0x88` |
| 오른쪽으로 흐르기 | `0x81` |
| 왼쪽으로 흐르기 | `0x82` |
| 전송 | `0x83` |
| 초기화 | `0x84` |
| 조이스틱 정지 / 시작 / 초기화 | `0x15` / `0x16` / `0x17` |

## 개발 환경

- 언어: Java
- Android: minSdk 29 (Android 10 이상)
- 구조: Navigation Drawer + Fragment, ViewModel
- 라이브러리: [me.aflak:bluetooth](https://github.com/OmarAflak/Bluetooth-Library) 1.3.9, Firmata 통신 클래스 직접 포함(`util/`)

## 실행 방법

1. Android Studio로 프로젝트를 엽니다.
2. 보드의 HC-06 모듈을 휴대폰과 페어링합니다.
3. 앱에서 연결합니다. 앱은 블루투스 이름 `HC-06-HW2`인 기기에 연결하므로, 이름이 다르면 `MainActivity.java`에서 바꿔 주세요.
