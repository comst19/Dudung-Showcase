# Engineering

## 01. Android screen streaming

### Problem

Android Emulator 화면을 브라우저에 전달하면서 수동 테스트에 필요한 반응성과 지속성을 유지해야 했습니다. 단일 PNG 캡처는 구현이 단순하지만, 화면 변화마다 ADB 캡처와 브라우저 decode가 필요해 지속적인 영상 전달에 적합하지 않았습니다.

### Constraints

- Android Emulator와 브라우저 사이에 네이티브 모바일 클라이언트를 둘 수 없습니다.
- 브라우저가 재생할 수 있는 codec과 WebRTC 협상 조건을 따라야 합니다.
- 화면이 멈추거나 협상이 실패해도 테스트 작업공간 전체가 사라지면 안 됩니다.
- Emulator, scrcpy process, ADB forward와 WebRTC track을 같은 기기 수명주기 안에서 정리해야 합니다.

### Approach

scrcpy 4.0 server를 Emulator에 실행해 raw H.264 packet을 가져옵니다. Host는 `node-datachannel`로 WebRTC video track을 만들고 H.264 NAL unit을 RTP packet으로 전달합니다.

브라우저 offer에서 선택된 payload type과 video MID를 유지합니다. Track open 전에 도착한 SPS, PPS와 첫 IDR frame은 캐시한 뒤 연결이 열릴 때 먼저 전달합니다.

WebRTC 협상 실패, 연결 종료 또는 첫 프레임 timeout이 발생하면 ADB PNG 캡처 경로로 전환합니다.

### Decision

기본 경로는 scrcpy H.264와 WebRTC로 정했습니다. Android 화면을 계속 encode하는 검증된 scrcpy server를 활용하면서 브라우저의 실시간 영상 기능을 사용할 수 있기 때문입니다.

PNG Bridge는 제거하지 않고 복구 경로로 유지했습니다. 영상 협상 문제 때문에 사용자가 Android 작업공간 전체를 잃는 것보다 화질과 지연을 감수하고 화면을 계속 제공하는 편이 낫다고 판단했습니다.

### Trade-offs

- WebRTC는 PNG polling보다 낮은 지연과 연속 영상을 제공하지만 SDP, codec configuration과 RTP 상태를 직접 관리해야 합니다.
- scrcpy server binary를 Host 배포물과 함께 관리해야 합니다.
- PNG fallback은 연결 복구 가능성을 높이지만 캡처와 decode 비용이 크고 입력 반영이 느립니다.
- 현재 구조는 영상 전송에 WebRTC를 사용하지만 입력은 별도 HTTPS 경로를 사용합니다.

## 02. Display-aware browser input

### Problem

브라우저의 영상 요소 크기와 Android display의 실제 픽셀 크기는 일치하지 않습니다. 화면 방향, 해상도와 Fold 자세가 바뀌면 이전 좌표 변환도 더 이상 유효하지 않습니다.

### Constraints

- 브라우저 viewport와 영상 letterbox 크기가 사용자마다 다릅니다.
- Android display는 세션 중 회전하거나 크기가 바뀔 수 있습니다.
- 매 pointer event마다 ADB로 display size를 조회하면 입력 지연이 커집니다.
- 입력 요청 전에 시작된 오래된 화면 capture가 입력 이후 화면을 덮어쓰면 안 됩니다.

### Approach

브라우저는 영상 요소 안의 포인터 위치를 0부터 1 사이의 정규 좌표로 변환합니다. Host는 입력 시점의 Android display size를 기준으로 실제 픽셀 좌표를 계산한 뒤 ADB tap 또는 swipe를 실행합니다.

첫 입력에서 조회한 display size는 연속 입력에 재사용합니다. 화면 크기, 방향 또는 Fold 자세가 성공적으로 변경되면 해당 캐시를 무효화합니다. 입력 중에는 이전 capture 결과를 revision으로 구분해 오래된 프레임이 화면을 되돌리지 않도록 처리합니다.

### Decision

좌표 변환 책임을 Host에 두었습니다. 브라우저가 알고 있는 것은 렌더링 영역이고, Android의 실제 display 상태를 확정할 수 있는 곳은 Runtime이기 때문입니다.

### Trade-offs

- 정규 좌표는 브라우저 크기와 독립적이지만 Host가 최신 display 상태를 유지해야 합니다.
- Display size 캐시는 입력 왕복을 줄이지만 모든 화면 변경 경로에서 정확히 무효화해야 합니다.
- ADB input은 별도 Android 앱 설치 없이 동작하지만 복잡한 IME와 일부 하드웨어 입력을 완전히 대체하지는 않습니다.

## 03. Personal Host connectivity

### Problem

사용자 PC의 Android Emulator를 외부 게스트에게 연결해야 하지만, Host가 고정 public IP나 도메인을 준비하게 만들 수는 없었습니다. 동시에 Host 주소, 세션 권한과 Host 제어 기능을 그대로 공개해서도 안 됐습니다.

### Constraints

- Host는 NAT와 방화벽 뒤에 있을 수 있습니다.
- Host 소유자 외에는 SDK 설치, 시스템 이미지와 Host 종료를 제어하면 안 됩니다.
- 게스트는 Host 주소를 직접 입력하거나 별도 네트워크 도구를 설치하지 않아야 합니다.
- 임시 연결 주소가 바뀌어도 초대 흐름이 동작해야 합니다.

### Approach

`dudung-host start`가 loopback Runtime을 시작하고 Cloudflare Quick Tunnel에서 임시 HTTPS origin을 발급받습니다. Host는 origin과 단기 초대 토큰을 AES-256-GCM으로 암호화하고, 사용한 대칭키를 중앙 API의 RSA-OAEP 공개키로 암호화합니다.

게스트가 초대 코드를 제출하면 Vercel API가 payload를 해석하고 지정 Host에 세션 생성을 요청합니다. Host는 로컬에 보관한 token hash와 만료 상태를 검증한 뒤 별도의 세션 접근 토큰을 발급합니다.

### Decision

Host discovery 데이터베이스보다 암호화된 self-contained invite를 선택했습니다. Host가 켜져 있는 동안만 유효한 임시 origin과 권한을 코드로 전달하면 고정 Host 등록과 주소 관리가 필요하지 않기 때문입니다.

Host 제어 API는 loopback에 남기고, 외부 경로에는 게스트 세션 API만 노출했습니다.

### Trade-offs

- Quick Tunnel은 계정과 고정 도메인 없이 시작할 수 있지만 주소가 일시적이며 장기적인 가용성을 보장하지 않습니다.
- Self-contained invite는 중앙 Host 목록을 줄이지만 중앙 API의 개인키 관리가 중요합니다.
- 게스트 연결 뒤 Runtime origin은 브라우저 네트워크 요청에 필요하므로 완전히 숨겨지는 정보는 아닙니다.
- 현재 저장소의 Cloudflare Durable Object relay는 구현되어 있지만 Host CLI의 기본 실행 경로는 아닙니다.

## 04. Large APK delivery

### Problem

APK는 일반적인 JSON 요청보다 크고, 게스트 연결은 브라우저, 임시 Tunnel과 Personal Host를 통과합니다. 하나의 요청에 전체 파일을 담으면 중간 계층의 요청 크기와 timeout, 메모리 사용에 영향을 받기 쉽습니다.

### Constraints

- 업로드 대상은 중앙 저장소가 아니라 연결된 Personal Host입니다.
- 브라우저는 업로드 진행 중인 part를 재현 가능한 범위로 나눠야 합니다.
- Host는 승인된 세션과 upload ID에 속한 데이터만 받아야 합니다.
- 완료되지 않은 업로드는 세션 정리 대상에 포함되어야 합니다.

### Approach

브라우저가 파일명과 크기로 upload ticket을 만들면 Host가 upload ID와 part size를 반환합니다. 브라우저는 APK를 part로 나누고 최대 4개 part를 병렬 전송합니다. 모든 part 전송 후 완료 요청을 보내며, Host는 순서를 확인해 파일을 조립하고 APK 분석을 시작합니다.

### Decision

중앙 Web 서버가 APK를 보관하거나 다시 전달하지 않고 브라우저가 선택된 Host로 직접 part를 전송하도록 했습니다. 제품 Control Plane과 사용자 APK Data Plane을 분리하고 중앙 서버의 파일 중계 부담을 피하기 위한 선택입니다.

### Trade-offs

- 병렬 part는 단일 요청보다 네트워크 활용도가 높지만 upload ticket, 순서와 완료 상태를 별도로 관리해야 합니다.
- 직접 전송은 중앙 저장을 피하지만 Host와 Tunnel 연결 품질에 영향을 받습니다.
- 중단된 part와 조립 중인 임시 파일을 세션 종료 시 정리해야 합니다.

## 05. Session lifecycle and cleanup

### Problem

한 번의 브라우저 테스트는 APK 파일만 만드는 작업이 아닙니다. Emulator process, AVD 상태, 앱 데이터, ADB forward, scrcpy process, WebRTC connection과 임시 디렉터리가 함께 생성됩니다. 일부만 남아도 다음 세션의 포트, 저장 공간과 상태에 영향을 줍니다.

### Constraints

- 브라우저가 닫혀도 서버가 세션을 정리해야 합니다.
- 화면 이동과 일시적인 연결 끊김은 즉시 Android 환경을 삭제하는 신호가 아닙니다.
- 한 세션 안의 여러 기기는 독립적으로 동작하지만 전체 종료 시 함께 정리되어야 합니다.
- Host process가 비정상 종료된 뒤에도 자신이 만든 고아 Emulator만 식별해야 합니다.

### Approach

세션마다 접근 토큰, 임시 저장소와 기기 목록을 관리합니다. 각 기기는 Emulator, 설치 앱, 활성 앱과 Streaming Bridge를 소유합니다.

명시적 종료, 최대 세션 시간, 무활동 만료와 Host 종료는 동일한 정리 책임으로 수렴합니다. Runtime은 자신이 시작한 process 정보를 제한된 권한의 registry에 기록하고, 재시작 시 marker와 실제 process를 대조해 자신의 고아 자원만 정리합니다.

### Decision

브라우저 연결과 Android 실행 환경의 수명을 분리했습니다. 사용자가 사용 방법 화면을 열거나 잠깐 연결이 끊겼다는 이유만으로 Emulator를 삭제하면 테스트 상태를 보존할 수 없기 때문입니다.

세션 종료는 부가적인 housekeeping이 아니라 사용자에게 결과를 보여주는 제품 기능으로 다뤘습니다.

### Trade-offs

- 실행 환경을 연결보다 오래 유지하면 복구는 쉬워지지만 무활동 자원 비용이 발생합니다.
- Registry 기반 고아 정리는 안전한 대상을 구분할 수 있지만 marker와 process command 검증이 필요합니다.
- 모든 종료 원인을 하나의 정리 경로로 모으면 일관성은 높아지지만 각 자원의 dispose 순서를 명확히 유지해야 합니다.

## 06. Runtime and version compatibility

### Problem

Web은 배포 즉시 갱신되지만 Personal Host는 사용자 PC에 설치됩니다. 같은 제품 버전 안에서도 Host transport나 세션 계약이 바뀌면 오래된 Host와 최신 Web이 연결될 수 있습니다.

Android 환경도 Host CPU ABI, 설치된 시스템 이미지와 기기 프로필에 따라 실제 제공 범위가 달라집니다.

### Constraints

- Web과 Host를 항상 동시에 배포할 수 없습니다.
- 공개 버전을 불필요하게 올리지 않고도 필수 Host 설치본을 구분해야 합니다.
- UI가 표시한 Android 환경은 해당 Host에서 실제 생성 가능해야 합니다.
- 오래된 비동기 Host 상태 응답이 최신 연결 상태를 덮어쓰면 안 됩니다.

### Approach

Host health는 semantic version, 내부 Host Build ID, 준비 상태와 설치된 시스템 이미지 정보를 제공합니다. Web은 최소 지원 버전과 최신 Host 정보를 비교해 호환 불가, 업데이트 가능과 현재 상태를 구분합니다.

기기 선택기는 고정된 마케팅 목록이 아니라 Host의 실제 카탈로그를 사용합니다. Android API와 프로필 capability, APK minSdk와 native ABI를 함께 확인합니다.

Host 상태 요청에는 최신 요청만 반영하는 version guard를 두어 이전 요청 결과가 새로운 연결 상태를 덮어쓰지 않도록 합니다.

### Decision

사용자에게 보이는 제품 버전과 실행 호환성을 위한 Build ID를 분리했습니다. 사용자 경험이 바뀌지 않는 필수 Runtime 수정까지 새로운 공개 릴리스처럼 노출하지 않으면서도 호환되지 않는 설치본은 차단할 수 있기 때문입니다.

### Trade-offs

- 별도 Build ID는 정밀한 호환성 판단을 가능하게 하지만 릴리스 manifest와 Host binary를 함께 관리해야 합니다.
- 동적 카탈로그는 실제 상태를 반영하지만 Host 준비 상태가 UI 기능 범위에 직접 영향을 줍니다.
- 호환성 차단은 잘못된 조합의 실행을 막지만 사용자가 Host를 업데이트하고 재시작해야 하는 경우가 생깁니다.
