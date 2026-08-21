# Dudung

> APK를 개인 PC의 Android Emulator에서 실행하고, 화면과 입력을 브라우저로 전달하는 Android 앱 테스트 플랫폼입니다.

Dudung은 Android Studio와 Emulator를 직접 준비하지 않은 사용자도 브라우저에서 APK를 확인할 수 있도록 만든 시스템입니다. Host 소유자는 자신의 PC를 Android 실행 환경으로 제공하고, 게스트는 초대 코드만으로 연결해 앱을 업로드하고 조작합니다.

[Live Demo](https://dudung-navy.vercel.app) · [제품 알아보기](docs/PRODUCT.md) · [Architecture](docs/ARCHITECTURE.md) · [Engineering](docs/ENGINEERING.md)

## Demo

아래 화면은 현재 Dudung Web의 실제 시작 화면입니다. APK 업로드 이후의 Android 작업공간은 연결된 Host와 테스트 APK가 필요한 실행 화면이므로, 공개 자산에는 샘플 데이터로 재현한 화면을 실제 사용자 세션처럼 포함하지 않았습니다.

![Dudung 제품 시작 화면](assets/screenshots/dudung-overview.jpg)

## Product flow

```mermaid
flowchart LR
    A["Host 연결"] --> B["APK 업로드"]
    B --> C["Android 환경 선택"]
    C --> D["Emulator 준비와 앱 실행"]
    D --> E["브라우저 조작과 공유"]
```

1. Personal Host를 연결하거나 Host 소유자가 발급한 초대 코드를 입력합니다.
2. 하나 이상의 APK를 업로드합니다.
3. Android 버전과 Phone, Tablet, Flip, Fold, Resizable 프로필을 선택합니다.
4. Host가 시스템 이미지를 확인하고 Emulator를 시작한 뒤 APK를 설치하고 실행합니다.
5. 브라우저에서 화면을 보고 입력을 전달하며, 테스트가 끝나면 세션 자원을 함께 정리합니다.

## Why Dudung

Android 앱의 실제 동작을 확인하려면 SDK, 시스템 이미지, Emulator와 테스트 기기를 준비해야 합니다. 다른 사람에게 같은 환경을 전달하려면 설치 과정과 실행 조건도 다시 맞춰야 합니다.

Dudung은 이 과정을 두 역할로 나눕니다.

- Host 소유자는 Android 실행 환경을 한 번 준비합니다.
- 게스트는 별도 Android 도구 설치 없이 브라우저와 초대 코드로 테스트합니다.
- 테스트 환경은 Android 버전과 기기 프로필을 기준으로 재현됩니다.
- APK, 앱 데이터, Emulator와 임시 스트리밍 데이터는 세션 종료 또는 만료 시 정리됩니다.

## How it works

```mermaid
flowchart LR
    Browser["Guest Browser"] --> Web["Dudung Web"]
    Web --> Broker["Session Broker"]
    Broker --> Tunnel["Temporary HTTPS Tunnel"]
    Tunnel --> Host["Personal Host"]
    Host --> Runtime["Android Runtime"]
    Runtime --> Emulator["Android Emulator"]
```

Dudung Web은 Vercel에서 제공됩니다. Personal Host는 로컬 PC에서 Node.js 기반 Runtime과 Android Emulator를 실행하고 Cloudflare Quick Tunnel로 임시 HTTPS 연결을 만듭니다. 초대 코드는 Host 주소와 단기 권한을 암호화해 전달하며, 게스트가 연결된 뒤의 APK와 기기 요청은 선택된 Host Runtime에서 처리됩니다.

화면과 입력은 서로 다른 경로를 사용합니다.

```mermaid
flowchart LR
    Emulator["Android Emulator"] --> Scrcpy["scrcpy H.264"]
    Scrcpy --> WebRTC["WebRTC RTP"]
    WebRTC --> Browser["Browser"]
    Browser --> Input["HTTPS Input API"]
    Input --> ADB["ADB Input"]
    ADB --> Emulator
```

세부 흐름과 시스템 경계는 [Architecture 문서](docs/ARCHITECTURE.md)에서 확인할 수 있습니다.

## Core experience

### 여러 APK와 기기

한 세션에서 여러 APK를 관리하고 최대 3개의 Android 기기 작업공간을 전환할 수 있습니다. 기기를 다시 생성하지 않고 설치된 앱을 실행, 재실행하거나 제거합니다.

### 실제 Android 환경 선택

Host에 설치된 시스템 이미지를 기준으로 Android 11부터 16까지의 버전과 Phone, Tablet, Flip, Fold, Resizable 프로필을 제공합니다. 화면 크기, 밀도, 방향과 지원되는 폴더블 자세도 조절할 수 있습니다.

### 브라우저 화면과 입력

scrcpy가 생성한 H.264 스트림을 WebRTC로 전달합니다. 포인터 입력은 현재 Android 화면 크기에 맞게 좌표를 변환한 뒤 ADB로 전달합니다.

### Personal Host 공유

Host 소유자는 자신의 PC에서 실행 환경을 관리하고 초대 코드를 발급합니다. 게스트에게 Host 제어 권한이나 로컬 설정을 제공하지 않고 테스트 세션 권한만 전달합니다.

![Personal Host 관리 화면](assets/screenshots/personal-host.jpg)

## Engineering highlights

### Android streaming pipeline

scrcpy 4.0의 raw H.264 프레임을 WebRTC RTP 트랙으로 전달합니다. 브라우저 협상이나 첫 영상 프레임이 실패하면 ADB PNG 캡처 경로로 전환합니다.

### Display-aware input

브라우저는 포인터 위치를 정규 좌표로 전송합니다. Runtime은 입력 시점의 Android display size를 기준으로 실제 픽셀을 계산하고, 회전이나 화면 변경 뒤에는 좌표 캐시를 갱신합니다.

### Encrypted Host invites

초대 코드는 AES-256-GCM과 RSA-OAEP를 결합해 Host origin과 단기 토큰을 보호합니다. Host 제어 기능과 게스트 세션 권한은 별도의 경계로 유지합니다.

### Large APK delivery

Personal Host 게스트 업로드는 APK를 여러 part로 나누고 최대 4개를 병렬로 전송합니다. 완료 요청에서 part를 조립한 뒤 APK 메타데이터와 호환성을 분석합니다.

### Session lifecycle

접근 토큰, APK, Emulator, 앱 데이터와 스트리밍 자원을 세션 단위로 관리합니다. 명시적 종료뿐 아니라 최대 시간, 무활동 만료와 Host 종료도 같은 정리 경로로 수렴합니다.

각 문제의 제약, 선택과 Trade-off는 [Engineering 문서](docs/ENGINEERING.md)에서 설명합니다.

## Tech stack

| 영역 | 기술 | 역할 |
|---|---|---|
| Web | React 19, TypeScript, Vite | 제품 UI와 브라우저 작업공간 |
| API | Vercel Functions, Node.js, Zod | 초대 코드 해석과 세션 연결 |
| Host Runtime | Node.js 22+, TypeScript | Host CLI, 세션과 Android 수명주기 |
| Android | Android SDK, Emulator, ADB, AAPT2 | 가상 기기, APK 분석·설치·실행 |
| Streaming | scrcpy 4.0, H.264, WebRTC, node-datachannel | Android 화면 전달 |
| Connectivity | HTTPS, Cloudflare Quick Tunnel | Personal Host 외부 연결 |
| Deployment | Vercel | Web Client와 연결 API 배포 |

## Repository boundary

이 저장소는 Dudung의 Public Showcase입니다. 제품 전체 Source Code를 배포하지 않고 다음 자료만 공개합니다.

- Product concept와 사용자 흐름
- 실제 구현을 일반화한 Architecture
- 주요 Engineering Decision과 Trade-off
- 민감 정보가 없는 실제 제품 화면

실제 Host 주소, 세션·초대 토큰, 암호화 키, 사용자 APK와 데이터, 내부 운영 정보는 포함하지 않습니다.

## More details

- [Product](docs/PRODUCT.md): 문제, 대상 사용자, 사용자 여정과 제품 원칙
- [Architecture](docs/ARCHITECTURE.md): Web, Host, Android Runtime과 데이터 흐름
- [Engineering](docs/ENGINEERING.md): 핵심 기술 문제와 설계 판단
