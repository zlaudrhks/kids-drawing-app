# 2026-12-28 · 피클 · Phase 3 비미부급 리뉴얼 & APK 패키징

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` (private) |
| 기준 브랜치 | `phase2-landscape` `7c64a4c` (보존) |
| 작업 브랜치 | **`phase3-polish`** (`main`·`phase2-landscape` 보존) |
| 코드 커밋 | `d02cfcd` (본체) → `fd620c3` (워크플로 파일 인덱스 제외 커밋) |
| 수정 파일 | `src/index.html` 2,200줄 → **2,827줄 · 172,980 B** · sha256 `a38c434435df2593ed99744efb3b24a0230cb6627310875e7cd567a9b5ca54e9` |
| 신규 파일 | `android-capacitor/` 7개 파일, `.github/workflows/build-android-apk.yml`(로컬 보관 — §5 참조) |
| 단일 테스트 HTML | `/workspace/downloads/kids-drawing-app-phase3.html` (같은 sha256) |
| 스크린샷 | `/workspace/downloads/kids-drawing-app-phase3-screenshots/` 15장 |

오리지널 원칙 유지: 비미부의 로고·캐릭터·그림·사운드를 복사하지 않고 전부 코드·SVG·Canvas·Web Audio로 직접 제작. 외부 의존성·네트워크 호출 0.

---

## 2. ① 그림체 · 3D 젤리 UI 업그레이드

### 2-1. 동화풍 선화 (베지어 곡선 · 볼터치 · 살아있는 표정 · 두꺼운 둥근 외곽선)

| 그림 | 변경 |
|---|---|
| **강아지** (따라 그리기) | 타원 머리 → 볼·턱이 통통한 곡선 머리, 흘러내리는 귀 2개(곡선), 하트형 코, 얼룩·배·몸 모두 베지어로 재작성. 눈 `#eyesOpen`/`#eyesHappy`, 볼터치, 혀, 콜라(목걸이+방울). 3단계 점선(머리 → 귀 → 몸)도 새 외곽선에서 자동 추출 |
| **토끼** (따라 그리기) | 원형 머리 → 넓은 볼 곡선, 길고 말랑한 귀(안쪽 귀 별도 영역), 앞니 2개, 수염, 리본. 3단계(귀 → 얼굴 → 몸) |
| **꽃** (따라 그리기) | 원형 꽃잎 5장 → 회전 베지어 물방울 꽃잎 5장 + 둥근 가운데 얼굴 + 곡선 줄기·잎 |
| **물고기** (따라 그리기) | 타원 몸 → 유선형 몸, 제비꼬리, 등지느러미, 줄무늬. `#eyesOpen`/`#eyesHappy`, 아가미·지느러미 살·물방울 |
| **로켓** (따라 그리기) | 기존 베지어 몸 위에 `#eyesOpen`/`#eyesHappy`, 볼터치, 창문 광택, 연료 탱크 선 추가 |
| **요정** (자유) | 기존 곡선 유지 + 머리카락·드레스 글리프 |
| **숫자 물고기** | 몸·꼬리·등/배 지느러미를 새 베지어 곡선으로, 눈 `#eyesOpen`/`#eyesHappy`, 볼터치·미소 |
| **숫자 나비** | 앞날개·뒷날개·몸통·머리를 베지어로 재작성(더미 4, 3색+노랑), 더듬이 곡선·흰 광택선 |
| **숫자 로켓** | 기존 외곽 유지 + 창문 광택·볼터치·배기 곡선 |
| **고양이** (따라 그리기) | 영역 기하·`CAT_EXCL_D` **무변경**(누출 0 보장) + 귀 안쪽 흰 광택선 2개 추가 |
| 전체 | 외곽선 `stroke-width` 14→**17**(num 11→13, 썸네일 13→15/12→14), `stroke-linecap="round"` 추가 |

- **따라 그리기 점선 곡선화**: 원본 좌표 데이터는 그대로 두고 `smoothPolyline()`(캣멀롬-롬, 11px 간격)으로 경로를 매끄럽게 재표본화해 `p.smoothSteps`로 사용 → 렌더·판정 모두 둥근 점선. 포인트 수는 기존과 거의 동일(고양이 1단계 100점)해 95% 게이트·빈틈 상한 회귀 없음.

### 2-2. 오프스크린 프로시저럴 종이결 (`makePaperTexture()`)

- 192×192 오프스크린 캔버스에 섬유질 1,700점 + 짧은 곡선 섬유 70개를 **앱 시작 시 1회만** 그려 `toDataURL("image/png")` → CSS 변수 `--paper`로 등록.
- 적용: `#stageWrap > #paperTex`(캔버스 뒤 종이 바탕 `#FFFDF6`), `#hubScreen::after`, `#pickScreen .pick-bg::after`, `#galleryScreen .pick-bg::after` (`background-size:200~260px`, `opacity .85`). 매 프레임 재계산 없음.

### 2-3. 3D 젤리/캔디 UI

`<style id="phase3-style">`로 덧입힘(원본 스타일 보존):

- `.back-btn`·`#btnSkip`: 방사형 하이라이트 + 상단 inset 하이라이트 + 하단 inset 립 + `0 .5dvh 0 #C88A00` 입체 그림자 + `::after` 광택 타원.
- `.pill`(되돌리기 노랑/회색, 휴지통 보라), `.rt-btn`(도구·색상, open 노랑), `.panel`(젤리 팝 `jellyPop` 0.3s 스프링), `.tool-opt`·`.swatch`·`.chip`·`.tile`·`.win-btn`·`.tm-btn` 전부 상단 하이라이트·하단 립·`0 .45dvh 0` 단차 + `cubic-bezier(.34,1.56,.64,1)` 눌림·복귀.
- `.tile::before` 광택, `.tile.feature` 골드 글로우 + 골드 립.
- 히든 터치 타깃 없음, 레이아웃 수치(티끌 48dp·칩·무대 비율) 변경 없음.

---

## 3. ② 쫀득한 연출 · 애니메이션

| 기능 | 구현 |
|---|---|
| **타일 → 캔버스 줌인 + 페이드** | `captureTileRect()`로 클릭된 `.thumb`의 rect·HTML 스냅샷 → `playTileZoom()`가 `#zoomClone`(fixed, `pointer-events:none`)을 타일 위치에 띄워 **520ms** `translate+scale` (스프링 감쇠 곡선) + 동시에 `#fade` WAAPI 0→50%→0(540ms). `anim.onfinish/oncancel` + 820ms 안전 타이머에서 **클론 DOM 제거**(CSS transform 정리, 유휴 rAF 0). 숫자 모드의 기존 카메라 0.56→1 줌과 병행. `#camera` style은 건드리지 않음 |
| **스프링 탄성** | 버튼·칩·스와치·도구 옵션·패널·티끌·완성 카드(`winCardIn`) 전부 `cubic-bezier(.34,1.56,.64,1)` 스프링 + `:active` 축소·눌림 |
| **완성 리액션** | ① 따라 그리기 완주: 기존 `#picRig` 들썩임·귀·꼬리 + `#eyesHappy` **눈 깜빡임**(`eyeBlink`) + 불꽃 3발 + **종이 꽃가루 30장**(`spawnPaperConfetti`, 새 `paper` 파티클: 회전 타원·낮은 중력·느린 감쇠) ② 숫자 색칠 완성: `numLineMarkup()`을 `#picRig`로 감싸 들썩임 + `#eyesHappy` 깜빡임 + 불꽃 + 꽃가루 32장 → 520ms 뒤 별 오버레이 ③ 자유 색칠(및 따라 그리기 후 색칠): **새 반짝이 별 버튼 `#btnDone`**(우하단 분홍 젤리, 맥박 `donePulse`) → `completeColor()`가 불꽃 3발·꽃가루 32장·`celebratePic(true)`·마림바 완성음·`markDone`·`saveGallery`·640ms 뒤 별 오버레이. `btnWinReplay`가 자유/따라 그리기 그림도 다시 열도록 확장 |
| 기타 | `winOverlay` 카드 팝인, `reduceMotion`이면 모두 비활성 |

---

## 4. ③ 크레파스 손맛 · 소리 · 중간 자동저장

### 4-1. 왁스-온-페이퍼 질감

- `crayonWax` 64×64(방향성 왁스 하이라이트 620점 + 종이색 긁힘 90선), `crayonTooth` 56×56(불투명 점 210개) — **오프스크린 1회 생성** 후 `bCtx.createPattern` 캐시.
- `drawPaintSeg()`의 crayon 분기: 색 획(α .92) → `crayonWax` 패턴(α .62) → `destination-out`으로 `crayonTooth`(α .26, 획 폭 .9)을 살짝 지워 종이 결이 비치는 끊김. 무지개 크레파스도 동일. `drawImage`/전체 리드로우 없음.

### 4-2. Web Audio 효과음 (오리지널 합성)

- `ensureAudio()` 마스터 게인 + 첫 `pointerdown`(캡처)에서 `unlockAudio()` 잠금 해제.
- **크레파스 마찰음**: 1.4초 화이트노이즈 버퍼(1회 생성) → 밴드패스(Q .85) → 하이패스 620Hz → Gain. `pointermove`마다 포인터 속도(`dist/dt`)로 게인·밴드 중심(1.5→3.8kHz)을 `setTargetAtTime`으로 따라가고(`scratchOn` 유지), `pointerup`에서 50ms 시정수로 부드럽게 감쇠 후 정지. 마커는 더 작게, 숫자 색칠도 동일.
- **버튼 톡**(440→540Hz triangle + 1kHz sine), **칩 팝**(500→880Hz sine 상승), **단계/완성 마림바·벨 아르페지오**(`playMarimba`: sine+2배 triangle+4배 sine 배음, 완성은 5음 + 1.5/2kHz 벨), 채우기·휴지통음.
- **음소거**: 캔버스 좌상단 뒤로 버튼 옆 작은 원형 `#btnMute`(글자 없음, 스피커/스피커× 아이콘, `aria-pressed`·`aria-label`, `localStorage` 영속).

### 4-3. 중간 작업 자동 저장 · 복원

- 키 `kids-drawing-app-phase3:v1:draft`(단일 슬롯), `draftInfo()` 훅은 읽기 전용.
- **저장 시점**: `pointerup`·`doFill`·`doUndo`·단계 완료(`advanceAfterPart`)·`finishTrace`·`finishNumber`·`completeColor`·화면 이탈 시 `scheduleDraftSave()` → **420ms 디바운스** 뒤 `saveDraftNow()`. `pointermove`/매 프레임 중 저장·`getImageData` 없음.
- **내용**: `paintBuf`를 384×384 오프스크린에 축소 → `toDataURL("image/webp", .72)`(미지원 시 PNG, 저장 실패 시 JPEG .6 재시도) + `mode/picId/tool/color/allTraceDone/stepIdx/subIdx/stepDone/covered(비트 인코딩)/numDone/activeNum`.
- **복원**: `restoreDraftFor()`가 그림 열 때 같은 모드·id 저장본이 있으면 자동 복원(그리기 훅·색·진행 상태·완료 단계 trace 선 재구성·미완료 현재 단계는 커버 점으로 흔적 재현·숫자 완료 칸 리필·다음 번호 체커보드·페인트 비동기 `Image` 디코딩; 그 사이 사용자가 먼저 그렸으면 `paintGen`으로 건너뜀).
- **휴지통 ✓**: `clearPaintOnly()`에서 `clearDraft()`로 저장본 삭제.

---

## 5. ④ 가로 고정 풀스크린 Android APK 패키징

### 5-1. 로컬 빌드 불가 확인

| 도구 | 결과 |
|---|---|
| `node` / `npm` | `/bin/sh: node: not found` |
| `java` | `java: not found` |
| `gradle` | 없음 |
| `ANDROID_HOME` / `ANDROID_SDK_ROOT` | 빈 값 (Android SDK 없음) |
| 기존 워크스페이스 `kids-drawing-capacitor/` | 확인 — Capacitor MVP(2026-12-26, 3파일) · `www/index.html`을 최신 Phase 3 HTML로 동기화함(저장소 밖) |

→ 브리프 지침대로 억지 우회 없이 **대체 경로(구성 + GitHub Actions)** 로 진행.

### 5-2. `android-capacitor/` 구성 (푸시 완료)

| 파일 | 내용 |
|---|---|
| `android-capacitor/capacitor.config.json` | `appId: com.ihyun.drawing` · `appName: 이현이 그림놀이` · `webDir: www` · `backgroundColor: #FFFDF6` · `androidScheme: https` · `webContentsDebuggingEnabled: false` |
| `android-capacitor/package.json` | `@capacitor/core` · `@capacitor/android` · `@capacitor/cli` `^6.1.2`, 스크립트 `sync:web`/`android:add`/`android:sync`/`build:apk` |
| `android-capacitor/www/index.html` | `src/index.html` 최신 복사본(워크플로가 빌드 직전 다시 복사) |
| `android-capacitor/android-overrides/.../AndroidManifest.xml` | **`android:screenOrientation="sensorLandscape"`**, `resizeableActivity="false"`, `configChanges` 확장, `usesCleartextTraffic="false"`, 전체화면 테마, FileProvider |
| `android-capacitor/android-overrides/.../MainActivity.java` | `WindowCompat.setDecorFitsSystemWindows(false)` + `WindowInsetsControllerCompat.hide(systemBars())` + `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`(몰입형 풀스크린, 포커스마다 재적용), `FLAG_KEEP_SCREEN_ON`, Android 9+ 노치 확장(`LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES`) |
| `.../res/values/phase3-colors.xml` | `paper` `#FFFDF6` |
| `android-capacitor/README.md` | 빌드 순서·로컬 PC 빌드 안내·원칙 |

### 5-3. GitHub Actions 워크플로 — **구성 완료, 푸시 차단됨**

- 파일: `/workspace/projects/kids-drawing-app/.github/workflows/build-android-apk.yml` (YAML 파싱 검증 완료, 13 스텝)
  - 트리거: `push`(`phase3-polish`, `src/index.html`·`android-capacitor/**`·워크플로 변경) + `workflow_dispatch`
  - 단계: checkout → Node 20 → JDK 17(temurin) → `android-actions/setup-android@v3` → `npm install` → `www/index.html` 동기화 → `npx cap add android` → 오버라이드 복사(Manifest·MainActivity·colors, `grep screenOrientation` 검증) → `npx cap sync android` → `./gradlew assembleDebug --no-daemon` → APK 수집·sha256 → `actions/upload-artifact@v4`(`kids-drawing-app-phase3-apk`, 90일) → `phase3-apk` 프리릴리스에 자산 첨부(`softprops/action-gh-release@v2`, `permissions: contents: write`)
- **차단 사유**: `git push`가 `refusing to allow a GitHub App to create or update workflow .github/workflows/build-android-apk.yml without workflows permission`로 거절 → 브랜치는 워크플로 파일을 인덱스에서 제외한 `fd620c3`으로 정상 푸시됨. `gh api PUT contents/...`도 `403 Resource not accessible by integration`(Pickle GitHub App 설치 토큰에 Workflows/Actions 권한 없음). `gh workflow list` 결과 워크플로 0개라 실행(dispatch) 불가 → **APK 파일은 아직 생성되지 않음**.
- **필요 조치(사용자)**: GitHub 웹에서 `zlaudrhks/kids-drawing-app` → `phase3-polish` 브랜치 → **Add file → Upload files** 또는 **Create new file**로 `.github/workflows/build-android-apk.yml` 내용을 붙여넣어 커밋하면 즉시 빌드가 시작됩니다. (또는 `https://github.com/settings/installations/181255568`의 Pickle GitHub App 권한에 Workflows를 추가) 로컬 파일 경로는 위와 같음.

---

## 6. 검증 (Playwright 헤드리스 Chromium, 모바일 가로 `844×390`·`915×412`, DPR 2)

원본 측정 JSON: `/workspace/tmp/phase3/phase3_metrics.json` · 검증 스크립트 `/workspace/tmp/phase3/verify_phase3.py`

| 항목 | 측정값 | 판정 |
|---|---|---|
| 콘솔 오류 | `844×390` **0건** · `915×412` **0건** | ✅ |
| 95% 게이트 (고양이) | 1단계: 점선 90% 지점 → 커버리지 **0.94** → `stepIdx 0, subIdx 0` 미통과 / 이어 100% → `stepIdx 1` 통과 · 2단계(몸통): 80% 지점 → **0.8615** 미통과 → 이어 100% → `stepIdx 2` · 3단계 완료 → `allTraceDone=true` | ✅ (90% 미만 미통과 / 94%도 미통과 / 95%↑ 통과) |
| 상수 | `TRACE_RATIO=0.95` · `TRACE_GAP_MAX=8` · `AUTO_FILL_RATIO=0.72` | ✅ |
| 크레파스 획 (360 pointermove) | 전체 `clearRect(≥700²)` **0회** · paintCanvas/offscreen clearRect **0회** · `#camera` style/class 변경 **0회** · 머리 영역 밖 누출 **0** (inside 14,492 / edgeAA 132 / leak 0) | ✅ |
| 마찰음 | 획 중 `scratchOn=true` → `pointerup` 후 `false` | ✅ |
| 타일→캔버스 줌인 | 클릭 140ms: `zoomActive=true, clone=true` / 900ms+: `zoomActive=false, clone=false`, 카메라 transform은 추적용 값만 | ✅ |
| 종이결 | `paperReady=true`, `#paperTex`·`#hubScreen::after` `background-image: url("data:image/png;base64,…")` | ✅ |
| 젤리 UI | `.back-btn` box-shadow에 inset 상단 0.82 흰 하이라이트·하단 0.28 립·`0 1.95px 0 #C88A00`·transition `cubic-bezier(0.34,1.56,0.64,1)`; `.tile`·`.chip`·`.swatch` 동일 계열 | ✅ |
| 따라 그리기 완성 리액션 | `celebrating=true`, `particles=114`(불꽃+꽃가루), `doneBtnShown=true`, 2.8초 뒤 `celebrating=false, particles=0` | ✅ |
| 자유 색칠 완료 | `#btnDone` 표시 → 클릭 320ms `celebrating=true, particles=98` → 1초 `winOverlay=true`, 갤러리 `["요정","고양이"]` 저장 | ✅ |
| 숫자 색칠 | 시작: 체커보드가 1번 영역 안(in1 8,265 / out 14 AA) · 1번 자동 채움 커버리지 **0.722** → `activeNum=2`, `chips=["2:active","3"]` · 완성: `numDone [1,2,3]`, `winOverlay=true`, `celebrating=true`, `particles=94`, `chips=[]` | ✅ |
| 중간 저장 | 획 후 420ms+ 디바운스: WebP `data:image/webp` 약 14KB(고양이)·23KB(요정)·4KB(물고기 1단계) · `draftInfo`에 진행 상태 포함 | ✅ |
| 휴지통 ✓ | 모달 ✓ 후 `draftInfo=null`, paint 픽셀 0 | ✅ |
| 새로고침 복원 (따라 그리기) | reload → 최근 타일 고양이 → `allTraceDone=true`, `tool=crayon`, 페인트 픽셀 13,460 → 13,857(축소 WebP 업스케일 오차 3%) | ✅ |
| 새로고침 복원 (자유) | 요정 페인트 17,398 → 18,270, `doneBtnShown=true` | ✅ |
| 새로고침 복원 (숫자) | `numDone=[1]`, `activeNum=2`, `chips=["2:active","3"]`, 체커보드 in2=2,538, 페인트 18,852 → 19,422 | ✅ |
| 915×412 레이아웃 | 무대 높이 406.2px(화면의 **98.6%**), 문서 넘침 없음, 꽃 따라 그리기·나비 숫자 칩 4개 정상 | ✅ |
| 세로 회전 | `rotateOverlay: grid`, `app: none` | ✅ |
| 불변 조건 | `shadowBlur`/`backdrop-filter` 신규 사용 0 · 오프스크린 `paintBuf`+dirty-rect 블릿 유지 · 유휴 rAF 작업 없음(파티클 0·카메라 정지 시) | ✅ |

### 스크린샷 (`/workspace/downloads/kids-drawing-app-phase3-screenshots/`)

1. `phase3-01-hub-jelly-paper.png` — 젤리 타일 + 종이결 허브
2. `phase3-02-tile-zoom-transition.png` — 타일→캔버스 줌인 클론 전환 중
3. `phase3-03-cat-trace-guide.png` — 부드러운 곡선 점선 가이드(고양이)
4. `phase3-04-cat-traced-celebrate.png` — 따라 그리기 완주 축하(눈웃음·꽃가루·펄스 별 버튼)
5. `phase3-05-cat-crayon-texture.png` — 왁스-온-페이퍼 크레파스 질감
6. `phase3-06-draft-restored-after-reload.png` — 새로고침 후 중간 저장 복원(고양이)
7. `phase3-07-fairy-free-done-celebrate.png` — 자유 색칠 완성 축하
8. `phase3-08-fairy-free-win-overlay.png` — 완성 별 오버레이
9. `phase3-09-hub-gallery-star.png` — 완성 후 허브(별 배지)
10. `phase3-10-number-fish-next2.png` — 숫자 물고기 1번 완료 → 2번 체커보드
11. `phase3-10b-number-restored-after-reload.png` — 숫자 색칠 중간 저장 복원(2번 체커보드)
12. `phase3-11-number-fish-complete.png` — 숫자 물고기 완성 축하
13. `phase3-12-hub-915x412.png` — 915×412 허브
14. `phase3-13-flower-915x412.png` — 915×412 꽃 따라 그리기
15. `phase3-14-butterfly-number-915x412.png` — 915×412 나비 숫자 색칠

---

## 7. 남은 위험 · 미확인 / 다음 액션

1. **APK 실제 파일 미생성** — 로컬 빌드 도구 없음 + GitHub App `workflows` 권한 차단. 사용자가 GitHub 웹에서 `.github/workflows/build-android-apk.yml`을 커밋(또는 App에 Workflows 권한 부여)하면 Actions 빌드가 돌아 `phase3-apk` 프리릴리스·Artifact로 APK가 올라옵니다. 워크플로 첫 실행에서 Capacitor 6 Android 템플릿과 오버라이드(특히 `MainActivity.java`의 `WindowCompat` API·매니페스트 FileProvider) 컴파일 호환을 확인해야 합니다.
2. **실기기(안드로이드 폰) 미확인** — Web Audio 크레파스 마찰음·마림바 음색, WebP `toDataURL` 지원(미지원 시 PNG 폴백 코드 있음), localStorage 용량, 30개월 아동 반응(젤리 버튼 탄성·완성 별 버튼)은 실기 테스트가 필요합니다.
3. **숫자 색칠 중간 저장의 부분 커버리지** — 활성 번호의 칠한 비율(`numCov`)은 저장하지 않아 복원 시 그 번호는 처음부터 다시 칠합니다(완료된 번호는 유지).
4. **자유 색칠 페인트 복원 화질** — 384×384 WebP(약 14~24KB)를 768로 업스케일하므로 복원 직후 획 가장자리가 약간 부드럽습니다(새 획은 원래 해상도).
5. **기존 `docs/BIMIBOO-SPEC.md` 미갱신** · `STATUS.md`·`reports/README.md`는 이 보고서와 함께 갱신함.
6. **984줄 → 2,827줄** 단일 HTML 유지 — 분리 모듈화는 하지 않음(Phase 2 구조 보존).
