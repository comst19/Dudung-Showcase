# Dudung

APK를 올리고 브라우저에서 Android 앱을 테스트합니다. Android Studio나 에뮬레이터가 없는 팀원도 초대 코드로 접속해 앱을 직접 눌러볼 수 있습니다.

[서비스 열기](https://dudung-navy.vercel.app) · [사용 방법](https://dudung-navy.vercel.app/#guide-start) · [시스템 구조](docs/ARCHITECTURE.md) · [구현 기록](docs/ENGINEERING.md)

![Dudung 시작 화면](assets/screenshots/dudung-overview.jpg)

## 시작 전에

데스크톱 Chrome 또는 Edge, 테스트할 `.apk` 파일과 초대 코드가 필요합니다. 초대 코드는 실행 서버 운영자나 Host 소유자에게 받습니다. 다른 사람의 Host에 접속할 때는 내 PC에 Android 도구를 설치하지 않아도 됩니다.

내 PC에서 실행 환경을 제공하려면 [Personal Host 설치 안내](https://dudung-navy.vercel.app/?view=host)를 따라 설정합니다. 이 저장소에는 앱 소스나 로컬 실행 스크립트가 없으므로, 테스트는 위 서비스 링크에서 시작합니다.

## 사용 흐름

1. 초대 코드로 실행 서버에 연결합니다. 자신의 PC를 Personal Host로 사용할 수도 있습니다.
2. 테스트할 APK를 업로드합니다.
3. Android 버전과 기기 형태를 선택합니다.
4. 에뮬레이터 부팅과 앱 설치가 끝나면 브라우저에서 조작합니다.
5. 테스트를 종료하면 APK, 앱 데이터와 실행 중인 기기가 함께 정리됩니다.

## 주요 기능

| 기능 | 할 수 있는 일 |
|---|---|
| 앱과 기기 전환 | 여러 APK를 올리고 최대 3대의 기기를 탭으로 전환합니다. 각 기기의 앱 상태는 유지됩니다. |
| 테스트 환경 선택 | Android 11부터 16까지, Phone·Tablet·Flip·Fold·Resizable 중에서 고릅니다. 사용 가능한 조합은 실행 서버에 따라 달라집니다. |
| 화면 설정 | 지원하는 기기에서 화면 크기, 밀도, 방향과 폴더블 자세를 바꿉니다. |
| 브라우저 조작 | Android 화면을 보면서 클릭, 스와이프, 스크롤과 내비게이션 입력을 보냅니다. |
| Personal Host | 내 PC에서 에뮬레이터를 실행하고 초대 코드로 다른 사람에게 테스트 환경을 공유합니다. |

## 지원 범위

배포 사이트의 [사용 안내](https://dudung-navy.vercel.app/#guide-start)를 기준으로 정리했습니다. 확인일은 2026년 9월 10일이며, 접속한 서버의 안내를 우선합니다.

| 항목 | 범위 |
|---|---|
| 브라우저 | 최신 데스크톱 Chrome·Edge 우선 지원 |
| 세션당 개수 | 기기 최대 3대, APK 최대 5개 |
| 사용 시간 | 기본 60분. 만료 5분 전 연장을 선택하면 그 시점부터 60분을 다시 제공합니다. |
| 무활동 종료 | 화면 조작이나 서버 요청이 15분 동안 없으면 실행 환경과 업로드 파일을 삭제합니다. |
| 하드웨어 기능 | 카메라, NFC, 생체 인증, Bluetooth와 일부 ARM 네이티브 라이브러리는 제한될 수 있습니다. |

## 자주 막히는 상황

- **파일 선택이 비활성화돼 있어요.** 먼저 초대 코드로 서버에 연결하세요. 중앙 서버의 '오늘의 초대 코드'는 한국 시간 자정에 바뀝니다.
- **APK를 설치할 수 없어요.** 서명된 APK인지 확인하고, APK의 minSdk 이상인 Android 버전과 지원되는 ABI를 선택하세요. 서명·버전 충돌이라면 같은 패키지의 기존 앱을 기기에서 제거한 뒤 다시 설치하세요.
- **종료한 테스트를 다시 열 수 있나요?** 세션 종료 시 APK와 앱 데이터가 삭제되므로 새 세션에서 APK를 다시 올려야 합니다.

그 밖의 부팅·실행 오류는 [오류 해결 안내](https://dudung-navy.vercel.app/#guide-errors)에서 확인할 수 있습니다.

## 기능 화면

### APK 업로드

초대 코드로 연결한 뒤 파일을 선택하거나 끌어 놓습니다. 선택한 APK와 확인 결과는 오른쪽 목록에 표시됩니다.

![APK 업로드 화면: 서버 연결 전에는 파일 선택과 다음 단계가 비활성화됩니다](assets/screenshots/apk-upload.jpg)

2026년 9월 10일 배포 화면을 캡처했습니다. 위 화면은 서버 연결 전 상태입니다.

### Personal Host 설치

Host 페이지에서 운영체제별 설치 명령과 준비 과정을 확인합니다. 설치한 Host 프로그램이 SDK와 에뮬레이터 실행 조건을 진단합니다.

![Personal Host 설치 안내: macOS·Linux와 Windows 설치 명령](assets/screenshots/host-setup.jpg)

2026년 9월 10일 배포 화면의 설치 안내 영역입니다.

## 동작 방식

Android 앱은 실행 서버나 Host PC의 에뮬레이터에서 실행됩니다. 브라우저는 APK를 전송하고 화면을 받아 보여주며, 사용자의 입력을 서버로 보냅니다.

Personal Host 구현에서는 scrcpy의 H.264 영상을 WebRTC로 전달하고, 입력은 HTTPS API를 거쳐 ADB로 실행합니다. 연결 과정과 자원 관리는 [시스템 구조](docs/ARCHITECTURE.md)에 정리했습니다.

## 사용 기술

| 영역 | 기술 |
|---|---|
| 웹 | React 19, TypeScript, Vite |
| 연결 API | Vercel Functions, Node.js, Zod |
| Host | Node.js 22+, TypeScript, Cloudflare Quick Tunnel |
| Android 실행 | Android SDK, Emulator, ADB, AAPT2 |
| 화면 전송 | scrcpy 4.0, H.264, WebRTC, node-datachannel |

이 저장소는 Dudung의 소개 자료입니다. 제품 소스 코드는 포함하지 않습니다. 기술 문서는 기존 Personal Host 구현을 기준으로 하며, 배포 사이트의 중앙 서버 연결 방식과는 차이가 있습니다.
