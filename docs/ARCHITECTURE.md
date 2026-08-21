# Architecture

## System overview

Dudung은 Web Client, 연결 API, Personal Host와 Android Runtime으로 구성됩니다.

```mermaid
flowchart LR
    Guest["Guest Browser"] --> Web["Dudung Web"]
    Owner["Host Owner Browser"] --> Web
    Web --> API["Vercel Connection API"]
    API --> Tunnel["Cloudflare Quick Tunnel"]
    Guest --> Tunnel
    Tunnel --> Host["Personal Host"]
    Owner --> Local["Loopback Host API"]
    Local --> Host
    Host --> Session["Session Manager"]
    Session --> Runtime["Android Runtime"]
    Runtime --> Emulator["Android Emulator"]
```

Web Client는 제품 UI와 브라우저 작업공간을 제공합니다. Vercel API는 암호화된 Host 초대 코드를 해석하고 해당 Host에 세션 생성을 요청합니다. 세션 생성 뒤 브라우저는 발급받은 Runtime origin과 접근 토큰으로 Personal Host에 직접 요청합니다.

## Web layer

Web Client는 React, TypeScript와 Vite로 구현됩니다.

주요 책임은 다음과 같습니다.

- Personal Host 초대 코드 입력과 세션 연결
- APK 업로드와 메타데이터 표시
- Android 버전과 기기 프로필 선택
- 준비 단계와 Runtime 오류 표시
- 여러 기기와 설치 앱을 관리하는 작업공간
- Android 영상 렌더링과 입력 수집
- 세션 만료, 무활동 경고와 종료 UI
- Host 소유자용 로컬 관리 화면

Runtime origin, 세션 종류와 접근 토큰은 브라우저 탭 단위 저장소에 보관합니다. 연결된 Runtime이 프런트엔드와 다른 origin이므로 프런트엔드의 same-site 쿠키만으로 직접 요청을 인증할 수 없기 때문입니다. 전체 세션 종료와 초대 코드 변경 시 해당 정보를 제거합니다.

## Connection API

Vercel API는 Android Runtime을 직접 실행하지 않습니다. 초대 코드와 Host 세션을 연결하는 Control Plane 역할만 담당합니다.

```mermaid
sequenceDiagram
    participant Browser
    participant WebAPI as Vercel API
    participant Host as Personal Host

    Browser->>WebAPI: 암호화된 초대 코드
    WebAPI->>WebAPI: Host origin과 단기 토큰 복호화
    WebAPI->>Host: 초대 토큰으로 세션 생성 요청
    Host->>Host: 초대 유효성·Host 준비 상태 확인
    Host-->>WebAPI: Runtime origin과 세션 접근 토큰
    WebAPI-->>Browser: 연결 정보 전달
    Browser->>Host: 이후 APK·기기·입력 요청
```

초대 코드는 AES-256-GCM으로 payload를 암호화하고, payload 암호화 키를 RSA-OAEP 공개키로 보호합니다. 중앙 API만 개인키로 payload를 해석하며, Host는 토큰의 hash와 만료 상태를 기준으로 최종 권한을 확인합니다.

## Personal Host layer

`dudung-host` CLI는 Host PC에서 다음 책임을 가집니다.

- Node.js, Java, Android SDK와 Emulator 가속 조건 진단
- 필요한 Android 시스템 이미지 설치
- loopback Runtime 시작과 종료
- Cloudflare Quick Tunnel 실행과 임시 HTTPS origin 생성
- Host 준비 상태와 현재 세션 수 제공
- 초대 코드 발급과 폐기
- Host 소유자 세션 생성
- 종료 시 활성 세션과 임시 자원 정리

Host 제어 API는 loopback 경계에서 사용합니다. 게스트에게는 Host 설치, 이미지 관리, 초대 발급과 Host 종료 권한을 제공하지 않습니다.

현재 Host CLI의 외부 연결 경로는 Cloudflare Quick Tunnel입니다. 별도의 Cloudflare Durable Object relay 구현도 존재하지만 현재 Host 시작 경로에 연결된 운영 경로가 아니므로 이 문서의 현재 Architecture에는 포함하지 않습니다.

## Android Runtime

Android Runtime은 Node.js와 TypeScript로 구현되며 Android SDK 도구를 프로세스 경계로 호출합니다.

```mermaid
flowchart TB
    Session["Session Manager"] --> Catalog["Device Catalog"]
    Session --> Apk["APK Analyzer"]
    Session --> Device["Device Lifecycle"]
    Apk --> AAPT2["AAPT2"]
    Device --> Emulator["Android Emulator"]
    Device --> ADB["ADB"]
    ADB --> Emulator
    Emulator --> Bridge["Streaming and Input Bridge"]
```

Runtime의 주요 책임은 다음과 같습니다.

- Android SDK와 시스템 이미지 상태 확인
- 카탈로그 기반 AVD 생성과 Emulator 부팅
- APK 메타데이터 분석과 호환성 확인
- APK 설치, Launcher Activity 탐색과 앱 실행
- 화면 크기, 밀도, 방향과 폴더블 자세 적용
- scrcpy 영상 프로세스와 ADB input 관리
- Emulator 프로세스와 임시 디렉터리 정리

## Streaming flow

기본 화면 경로는 scrcpy H.264와 WebRTC입니다.

```mermaid
sequenceDiagram
    participant Android as Android Emulator
    participant Scrcpy as scrcpy Server
    participant Host as Host Bridge
    participant Browser

    Host->>Android: scrcpy server push·start
    Android->>Scrcpy: 화면을 H.264로 encode
    Scrcpy->>Host: raw H.264 packets
    Browser->>Host: WebRTC SDP offer
    Host-->>Browser: SDP answer
    Host-->>Browser: H.264 RTP track
```

Host는 브라우저 offer가 선택한 H.264 payload type과 MID를 사용합니다. WebRTC track이 열리기 전에 도착한 codec configuration과 첫 key frame은 보관한 뒤 track open 시 먼저 전달합니다.

협상이 실패하거나 연결이 종료되거나 첫 영상 프레임이 제한 시간 안에 도착하지 않으면 기존 ADB PNG 캡처 경로로 전환합니다. PNG는 기본 스트리밍이 아니라 복구 경로입니다.

## Input flow

입력은 현재 WebRTC DataChannel이 아니라 Host의 HTTPS API로 전달합니다.

```mermaid
flowchart LR
    Pointer["Browser Pointer"] --> Normalize["0..1 Coordinates"]
    Normalize --> InputAPI["HTTPS /input"]
    InputAPI --> Display["Current Display Size"]
    Display --> Pixel["Android Pixel Coordinates"]
    Pixel --> ADB["ADB tap / swipe / key"]
    ADB --> Emulator["Android Emulator"]
```

브라우저는 영상 요소 안의 포인터 위치를 정규 좌표로 변환합니다. Runtime은 입력 시점의 Android display size를 읽어 실제 좌표를 계산합니다. 연속 입력에서는 display size를 캐시하고, 화면 크기, 방향과 폴더블 자세가 바뀌면 캐시를 무효화합니다.

## APK flow

```mermaid
sequenceDiagram
    participant Browser
    participant Host
    participant Analyzer as APK Analyzer
    participant Emulator

    Browser->>Host: 업로드 생성 요청
    Host-->>Browser: upload ID와 part size
    par 최대 4개 part
        Browser->>Host: APK part 전송
    end
    Browser->>Host: 업로드 완료 요청
    Host->>Host: part 조립
    Host->>Analyzer: APK metadata 분석
    Analyzer-->>Host: package, version, minSdk, ABI
    Host->>Emulator: adb install
    Host->>Emulator: Launcher Activity 실행
```

Personal Host 게스트 업로드는 파일을 여러 part로 나누고 최대 4개를 병렬 전송합니다. 업로드 완료 후 Runtime이 파일을 조립하고 AAPT2를 사용해 APK 메타데이터를 분석합니다.

같은 세션에서 새 기기를 만들 때 이미 업로드한 APK를 재사용할 수 있습니다. 각 기기는 설치 앱 목록과 현재 실행 앱을 독립적으로 관리합니다.

## Session lifecycle

세션은 브라우저 연결과 Android 기기 실행 상태를 분리해 관리합니다.

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> Uploading
    Uploading --> Preparing
    Preparing --> Running
    Running --> Running: 앱·기기 전환과 입력
    Running --> Stopping: 사용자 종료
    Running --> Stopping: 최대 시간·무활동 만료
    Running --> Stopping: Host 종료
    Stopping --> Terminated
    Terminated --> [*]
```

기본 세션은 최대 시간과 무활동 제한을 별도로 가집니다. 상태 조회 자체는 사용자 활동으로 계산하지 않으며, 사용자가 명시적으로 계속 사용하거나 연장할 때만 관련 시간이 갱신됩니다.

정리 대상은 다음과 같습니다.

- 세션 접근 토큰
- 업로드 APK와 분석 결과
- Emulator와 설치 앱 데이터
- ADB forward와 scrcpy 프로세스
- WebRTC와 PNG Bridge 자원
- 세션 임시 디렉터리

## Deployment architecture

```mermaid
flowchart TB
    GitHub["Showcase Repository"]
    ProductSource["Private Product Source"] --> Vercel["Vercel Web and Functions"]
    Vercel --> Browser["Browser"]
    Browser --> QuickTunnel["Cloudflare Quick Tunnel"]
    QuickTunnel --> Host["Windows / macOS / Linux Host"]
    Host --> Android["Local Android SDK and Emulator"]
```

Web Client와 연결 API는 Vercel에 배포합니다. Android Runtime은 Serverless 환경에서 실행하지 않고 Host PC에 설치합니다. Host의 Quick Tunnel origin은 실행할 때 자동으로 생성되는 임시 주소이며 고정 인프라 주소로 취급하지 않습니다.

## Security boundary

- 실제 APK는 신뢰할 수 없는 입력으로 취급합니다.
- 세션마다 예측하기 어려운 접근 토큰과 독립 임시 경로를 사용합니다.
- ADB와 Host 제어 API는 외부에 직접 공개하지 않습니다.
- 초대 코드에 Host origin과 토큰을 평문으로 넣지 않습니다.
- 게스트는 Host 관리 기능이 아니라 테스트 세션 API만 사용합니다.
- 세션 종료, 실패와 만료는 동일한 자원 정리 경로로 수렴합니다.
- 운영 로그에 APK 내용, 화면과 키 입력을 남기지 않습니다.
