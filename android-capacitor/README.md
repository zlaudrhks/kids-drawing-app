# android-capacitor — Phase 3 가로 고정 풀스크린 Android 셸

`src/index.html`(단일 HTML)을 Capacitor 6 Android WebView에 그대로 싣는 패키징 구성입니다.
이 작업 셸에는 Node.js·JDK·Android SDK가 없어 로컬 APK 빌드는 불가능했고,
**GitHub Actions(`.github/workflows/build-android-apk.yml`)** 로 APK를 자동 빌드합니다.

## 구성

| 파일 | 역할 |
|---|---|
| `capacitor.config.json` | `com.ihyun.drawing` · 앱 이름 `이현이 그림놀이` · `webDir: www` · 종이 배경색 `#FFFDF6` |
| `package.json` | `@capacitor/core` · `@capacitor/android` · `@capacitor/cli` ^6.1.2 |
| `www/index.html` | `src/index.html` 최신 복사본 (워크플로가 빌드 직전 다시 복사) |
| `android-overrides/.../AndroidManifest.xml` | `android:screenOrientation="sensorLandscape"` 가로 고정, `resizeableActivity="false"`, 전체화면 테마 |
| `android-overrides/.../MainActivity.java` | `WindowCompat.setDecorFitsSystemWindows(false)` + `WindowInsetsControllerCompat.hide(systemBars())` 몰입형 풀스크린, 화면 꺼짐 방지, 컷아웃(노치) 영역까지 확장 |
| `android-overrides/.../values/phase3-colors.xml` | 종이 배경색 리소스 `paper` (`@color/paper`) |

## 빌드 과정 (GitHub Actions가 그대로 실행)

```bash
cd android-capacitor
npm install
mkdir -p www && cp ../src/index.html www/index.html
npx cap add android
cp android-overrides/app/src/main/AndroidManifest.xml android/app/src/main/AndroidManifest.xml
mkdir -p android/app/src/main/java/com/ihyun/drawing
cp android-overrides/app/src/main/java/com/ihyun/drawing/MainActivity.java android/app/src/main/java/com/ihyun/drawing/MainActivity.java
npx cap sync android
cd android && chmod +x ./gradlew && ./gradlew assembleDebug
# 산출물: android/app/build/outputs/apk/debug/app-debug.apk
```

## 로컬(PC)에서 직접 빌드하려면

1. Node.js 20+, JDK 17, Android SDK(플랫폼 34·빌드툴) 설치
2. `ANDROID_HOME` 환경변수 설정
3. 위 명령을 순서대로 실행 → `app-debug.apk`를 안드로이드 폰에 설치(출처 불명 앱 허용)

## 원칙

- 외부 링크·광고·추적·외부 네트워크 호출 없음(단일 오프라인 HTML, 오리지널 코드·SVG·Canvas·Web Audio 자산)
- AndroidManifest 권한은 Capacitor 템플릿 기본값인 INTERNET 하나만 두며, 실제 로드는 내장 번들(`https://localhost`)뿐임
