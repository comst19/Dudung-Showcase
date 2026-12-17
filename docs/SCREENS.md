# 화면으로 보는 두둥

[프로젝트 소개](../README.md) · [두둥 열기](https://dudung-navy.vercel.app/) · [사용 방법](https://dudung-navy.vercel.app/#guide-start)

초대받은 사람은 첫 화면에서 코드를 입력합니다. Android는 테스트할 APK를 직접 올리고, iOS는 Mac 소유자가 공유한 앱을 선택합니다. 아래 테스트 화면은 웹 1.1.3에서 샘플 앱 "모아"와 모의 기기 데이터로 촬영했습니다.

## Android

### APK 고르기

**APK 파일 선택**을 누르거나 파일을 업로드 영역에 놓습니다. 파일을 확인한 뒤 기기 설정으로 넘어갑니다.

![Android와 iOS 선택 탭 아래에 있는 APK 업로드 영역](../assets/screenshots/apk-upload.jpg)

### 기기 설정하기

Android 버전과 기기 유형을 고르면 오른쪽에서 화면 비율과 해상도를 미리 볼 수 있습니다. 이 예시에서는 Android 15의 Fold를 펼친 상태로 설정했습니다.

![Android 15, Fold, 열림을 선택한 새 기기 설정 화면](../assets/screenshots/device-setup.jpg)

### 기기를 바꿔 가며 테스트하기

상단에서 Phone과 Fold 사이를 전환할 수 있습니다. 왼쪽에서 현재 기기의 방향과 남은 시간을 확인하고, 앱 오른쪽의 **캡처**와 **녹화**로 재현 자료를 저장합니다.

![상단에서 Phone을 선택한 Android 테스트 화면과 오른쪽의 기록 도구](../assets/screenshots/android-test.jpg)

### 기기별 앱 관리하기

**기기별 앱 관리**에서 기기를 고르면 해당 기기에 설치된 앱이 보입니다. 다른 APK를 추가하거나 실행 중인 앱을 바꿀 수 있습니다.

![Phone과 Fold를 전환하며 설치된 앱을 확인하는 기기별 앱 관리 창](../assets/screenshots/device-manager.jpg)

## iOS

### 공유받은 앱 확인하기

**iOS** 탭에서 앱 이름과 시뮬레이터 정보를 확인한 뒤 **iOS 테스트 시작**을 누릅니다. 이 예시에서는 Mac 소유자가 iPhone 17에 "모아"를 준비했습니다.

![iPhone 17에서 실행할 공유 앱 모아를 확인하는 화면](../assets/screenshots/ios-choose.jpg)

### 화면 기록하기

**캡처**를 누르면 앱 화면이 PNG로 저장됩니다. 여러 동작을 보여 주려면 **녹화**를 누르고 문제를 재현한 다음 **중지**를 누릅니다. [시연 영상 보기](../assets/demo/ios-capture.gif)

![공유된 앱과 캡처, 녹화, 재실행, 전체 화면 도구가 보이는 iOS 테스트 화면](../assets/screenshots/ios-test.jpg)

## 초대하는 사람의 화면

[내 Host 설치](https://dudung-navy.vercel.app/?view=host#host-installer)에서 운영체제에 맞는 설치 안내를 확인합니다. iOS를 공유하려면 Mac에서 시뮬레이터용 앱을 선택한 뒤 사용할 초대 코드에 공유합니다.

![공식 사이트의 내 컴퓨터에 Host 설치하기 화면](../assets/screenshots/host-setup.jpg)

[시스템 구조](ARCHITECTURE.md) · [구현 기록](ENGINEERING.md) · [업데이트 노트](https://dudung-navy.vercel.app/#updates)
