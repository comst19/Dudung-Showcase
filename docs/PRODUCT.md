# Product

## Problem

Android 앱을 직접 확인하려면 Android Studio, SDK, 시스템 이미지와 Emulator를 준비해야 합니다. Android 버전이나 화면 형태가 달라지면 새로운 가상 기기를 구성해야 하고, 다른 사람과 같은 환경을 공유하려면 설치 과정을 반복해야 합니다.

Dudung은 Android 실행 환경과 사용자 인터페이스를 분리합니다. Android 도구와 Emulator는 Host PC에서 실행하고, 사용자는 브라우저에서 APK 업로드, 기기 선택과 앱 조작에 집중합니다.

## Target user

### Android 앱을 빠르게 확인하려는 사용자

APK를 전달받았지만 로컬 Android 개발 환경을 준비하지 않은 기획자, 디자이너, QA 담당자와 협업자가 대상입니다.

### 여러 Android 조건을 확인하려는 개발자

하나의 APK를 여러 Android 버전과 Phone, Tablet, Flip, Fold 환경에서 수동으로 확인하려는 개발자가 대상입니다.

### 자신의 실행 환경을 공유하려는 Host 소유자

개인 PC의 Android 환경을 직접 관리하면서 선택한 사용자에게만 테스트 세션을 제공하려는 사용자가 대상입니다.

## User journey

### 1. Host 연결

Host 소유자는 `dudung-host`를 설치하고 필요한 Android 시스템 이미지를 준비합니다. 게스트는 Host 소유자가 발급한 초대 코드를 Dudung Web에 입력합니다.

### 2. APK 업로드

사용자는 하나 이상의 APK를 선택합니다. Dudung은 package name, version, minSdk와 native ABI 등 테스트 환경 선택에 필요한 메타데이터를 확인합니다.

### 3. Android 환경 선택

연결된 Host에 설치된 시스템 이미지 안에서 Android 버전과 기기 프로필을 선택합니다. 지원되는 환경에서는 화면 크기, 밀도, 방향과 폴더블 자세를 조절합니다.

### 4. 환경 준비

Host가 AVD를 준비하고 Emulator를 시작한 뒤 APK를 설치하고 Launcher Activity를 실행합니다. 사용자는 이미지 확인, 기기 시작, 앱 설치 과정을 단계별 상태로 확인합니다.

### 5. 브라우저 테스트

사용자는 Android 화면을 브라우저에서 보고 tap, swipe, scroll과 Android navigation 입력을 전달합니다. 같은 세션에서 기기와 설치된 앱을 전환할 수 있습니다.

### 6. 종료와 정리

사용자가 테스트를 종료하거나 세션이 만료되면 Host는 Emulator, APK, 앱 데이터와 임시 스트리밍 자원을 정리합니다.

## Core experience

### 설치 부담을 Host에 집중

게스트는 Android Studio나 Emulator를 설치하지 않습니다. 실행 조건 확인, SDK와 시스템 이미지 관리는 Host 프로그램이 담당합니다.

### 제품 흐름 안에서 환경 구성

Android 버전과 기기 형태를 명령이나 AVD 이름이 아니라 제품의 선택 항목으로 제공합니다. 실제로 사용할 수 없는 조합은 Host의 설치 상태와 카탈로그를 기준으로 제외합니다.

### 앱과 기기를 유지한 작업공간

기기 탭을 전환해도 각 Emulator는 실행 상태를 유지합니다. 기기마다 설치된 앱, 현재 실행 앱, 방향과 화면 설정을 독립적으로 관리합니다.

### 다른 사람과 공유 가능한 Personal Host

Host 소유자가 초대 코드를 발급하고 폐기합니다. 게스트는 코드로 생성된 테스트 세션만 사용하며 Host 설치, 이미지 관리와 종료 같은 소유자 기능에는 접근하지 않습니다.

### 종료를 제품 기능으로 취급

테스트 데이터는 영구 보관 대상이 아닙니다. 사용자가 전체 테스트를 종료하거나 세션이 만료되면 해당 세션의 실행 환경과 데이터를 함께 제거합니다.

## Main features

- 여러 APK 업로드와 앱 전환
- 최대 3개의 Android 기기 작업공간
- Android 11부터 16까지의 버전 카탈로그
- Phone, Tablet, Flip, Fold, Resizable 프로필
- 화면 크기, 밀도, 방향과 폴더블 자세 조절
- WebRTC Android 화면 스트리밍
- tap, swipe, scroll, text와 Android navigation 입력
- 세션 연장, 무활동 경고와 전체 테스트 종료
- Personal Host 설치 상태와 시스템 이미지 관리
- 암호화된 초대 코드 발급과 폐기

## Product principles

### Browser first

게스트의 핵심 작업은 브라우저 안에서 끝나야 합니다. Android 실행 환경의 설치와 운영은 Host 역할로 분리합니다.

### 실제 상태를 보여주기

지원 환경, 연결 상태와 준비 과정은 예상이나 고정 문구가 아니라 Host Runtime의 실제 상태를 기준으로 표시합니다.

### 기기 화면을 중심에 두기

테스트 작업공간에서는 관리 UI보다 사용자가 업로드한 앱과 Android 화면을 우선합니다.

### 명시적인 수명주기

세션의 남은 시간, 무활동 정리 조건과 종료 결과를 사용자에게 보여줍니다. 브라우저 연결 상태와 Android 실행 상태는 별도로 관리합니다.

### 최소 권한 공유

게스트에게는 테스트 세션 권한만 제공합니다. Host 설정, 설치와 초대 관리 기능은 Host 소유자의 로컬 경계에 남깁니다.
