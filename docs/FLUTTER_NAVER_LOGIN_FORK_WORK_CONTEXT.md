# flutter_naver_login 포크 작업 컨텍스트

> **이 파일을 포크 클론 루트에 복사해 두고**, 해당 폴더를 Cursor에서 열어 작업할 때 이 컨텍스트를 참고하세요.

---

## 1. 배경 (왜 이 포크를 쓰는가)

- **앱**: gsshop_mobile_v2_android
- **문제**: 네이버 로그인 성공 시 Android에서 `java.lang.IllegalStateException: Reply already submitted` 비정상 종료
- **원인**: flutter_naver_login 1.8.0 Android 쪽에서 MethodChannel `result`를 두 번 호출하는 버그 (공식 2.0.1에서 수정됨)
- **제약**: 앱은 **Flutter 3.19.6 (Dart 3.3.x)** 유지. pub.dev 2.x는 `sdk: ^3.7.2` 등이라 3.19.6과 호환 불가.
- **선택**: gsshop-microsvc 포크를 사용해, **Reply 수정은 포함**하고 **Flutter 3.19.6에서 쓸 수 있도록** 이 리포에서만 수정.

---

## 2. 이 리포(포크)에서 할 작업

### 필수: Flutter 3.19.6 호환을 위한 pubspec.yaml 수정

**파일**: `pubspec.yaml` (리포 루트)

**현재** (그대로 두면 앱에서 `flutter pub get` 실패):

```yaml
environment:
  sdk: ^3.7.2
  flutter: ">=3.3.0"
```

**수정 후** (Flutter 3.19.6 / Dart 3.3.x 호환):

```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
  flutter: ">=3.3.0"
```

- `sdk: ^3.7.2` → `sdk: ">=3.0.0 <4.0.0"` 로 완화.
- `flutter` 제약은 그대로 두어도 됨.

수정 후 커밋·푸시하고, 앱 쪽 `pubspec.yaml`의 `ref`를 해당 브랜치/커밋으로 맞추면 앱에서 의존성 해결됨.

---

## 3. 앱 쪽에서 이미 해 둔 것 (참고만)

- **의존성**: `flutter_naver_login`을 이 포크 **git** 로 지정 (`url: https://github.com/gsshop-microsvc/flutter_naver_login.git`, `ref: master`).
- **Dart 코드**: 2.x API 사용 (`getCurrentAccessToken()` 등)으로 수정 완료.
- **iOS 마이그레이션**(Info.plist 키, AppDelegate `NidThirdPartyLogin` 등)은 **앱 프로젝트**에서 진행 예정. 이 플러그인 리포에서는 건드리지 않음.

---

## 4. 작업 후 확인

1. 이 리포에서 `pubspec.yaml` 수정 → 커밋·푸시.
2. 앱 프로젝트(gsshop_mobile_v2_android)에서 `flutter pub get` 실행 → 정상 해결되는지 확인.
3. 앱에서 Android 네이버 로그인 성공 시 "Reply already submitted" 비정상 종료가 사라졌는지 확인.

---

## 5. 요약

| 구분 | 내용 |
|------|------|
| **이 리포에서 할 일** | ① `pubspec.yaml`의 `sdk: ^3.7.2` → `sdk: ">=3.0.0 <4.0.0"` 로 변경 ② **Reply already submitted** 수정: `FlutterNaverLoginPlugin.kt`의 `login()` 내부 `mOAuthLoginHandler.onSuccess()` 본문 비우기 (getCurrentAccount 호출 제거) |
| **목적** | Flutter 3.19.6에서 이 포크를 쓸 수 있게 하기 |
| **앱 쪽** | git 의존성 + 2.x API 적용 완료. 포크 수정 반영 후 `ref`만 맞추면 됨 |

이 컨텍스트를 그대로 옮겨가서 포크 클론을 연 Cursor에서 작업하면 됩니다.
