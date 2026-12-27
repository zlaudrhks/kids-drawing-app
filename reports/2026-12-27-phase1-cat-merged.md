# 🎨 Phase 1 통합 보고서 — 고양이(`cat`) 1종 한정 제미나이 UI 패치 + 클로드 기술 개선

- **작성**: 🎯 피클 (백그라운드 작업 — 패치 통합·검증)
- **날짜**: 2026-12-27 (KST)
- **브랜치**: `phase1-cat` (기준 `main` `fecaec2` 위 1커밋)
- **바뀐 파일**: `src/index.html` 1개 (기준 원본 `3e88d1f0…5014a4` 1,743줄·90,017 bytes → 패치 후 1,929줄·104,721 bytes, `main` 원본은 손대지 않음) + 이 보고서
- **범위**: Phase 1 고양이(`cat`) 한정. UI·판정 동작 변경은 `isCat = () => !!(curPic && curPic.id === "cat")` 가드로 `cat`에서만 적용하고, 다른 그림 11종의 화면·판정·채색은 원본과 같습니다(엔진 공통 최적화만 전 그림 적용).
- **테스트용 단일 HTML**: `/workspace/downloads/kids-drawing-app-phase1-cat.html` (이 브랜치의 `src/index.html`과 동일 바이트)

---

## 1. 바꾼 곳 한눈에 보기 (원본 줄 → 패치 후 줄)

| 영역 | 원본 `src/index.html` | 패치 후 | 내용 |
|---|---|---|---|
| CSS `#startBadge` | `:129` 뒤 | `:130~136` | "여기서 시작" 배지(em 단위, `#camera` 안 → `applyCamera()`가 글자 크기 역보정) |
| CSS `#modeToast` | `:133` 뒤 | `:140~146` | 1.8초 도구 전환 토스트 |
| CSS `.tool-btn.active` | `:156` | `:156~157` | `#FFE58A` 유지 + `outline:3px solid var(--ink)`(offset 2px) + 흰 링 `box-shadow:0 0 0 4px #fff` |
| CSS `#winModal` | `:177` 뒤 | `:191~199` | 주 버튼 58px / 보조 56px / 행 간격 12px / `.win-sub` 문구 |
| CSS `@media(max-width:430px)` | `:178~183` | `:199~209` | `.icon-btn` 48×48, `.progress-pill` 48px, `.tool-btn` 52px, `.swatch::before` 히트 확장 |
| CSS `@media(max-width:340px)` | (신설) | `:210~217` | 320px대에서만 간격·가로 폭 축소(상단 바 넘침 방지) |
| CSS reduced-motion | `:199~202` | `:233~236` | `#modeToast` 전환 끔 |
| HTML `#startBadge` | `:275` 뒤 | `:310` | `<div id="startBadge" aria-hidden="true">여기서 시작</div>` (`#camera` 안) |
| HTML `#modeToast` | `:299` 뒤 | `:335` | `<div id="modeToast" role="status" aria-live="polite">` |
| HTML `#winModal` | `:323~330` | `:351~366` | `#winSub` + 주 CTA 행 `#winBucketRow` / `#btnWinBucket`("🎨 색칠하러 가기") 추가 |
| `CAT_EXCL_D`·`exclPaths` | `:706` 뒤 | `:740~757` | 고양이 겹친 영역 제외 클립 다각형 7개(아래 3-2) |
| 요소 참조 | `:748~750` | `:797~799` | `startBadge`, `modeToast` 추가 |
| `isCat`, `showModeToast` | `:755` 뒤 | `:805~816` | `cat` 한정 가드, 토스트 헬퍼 |
| `sfxCatStage` | `:786` 뒤 | `:844~848` | 1단계 2음 → 2단계 3음 → 3단계 5음 상승 음계 |
| `applyCamera` | `:915~916` | `:978~983` | fingerGuide 크기 `clamp(54/cam.s, 10, 54)` + `startBadge` font-size `14/cam.s` |
| `resetCanvasState`/`doUndo`/`clearAll` | `:935~940`, `:1226~1240` | `:1008~1013`, `:1305~1318` | `endStrokeClip()`로 획 단위 클립 해제 보장 |
| `buildDock`/`selectTool` | `:1157~1159`, `:1197` | `:1225~1265` | `.tool-btn`에 `aria-pressed` 추가·갱신 |
| `startCelebrate`/`fillWinModal` | `:1273~1294` | `:1353~1388` | `opts.skipSfx`(cat 3단계), 모달 문구·CTA 결정 |
| `getPt`/`viewK` | `:1353~1356` | `:1446~1451` | 화면 1px = 768단위(`viewK`) 갱신 |
| `beginStrokeClip`/`endStrokeClip`/`drawSegment` | `:1369~1403` | `:1456~1517` | 획당 1번 클립 + 크레파스 `createPattern` + 고양이 `exclPaths` 클립 |
| `catPartDone`/`fillPartGaps`/`checkAdvance`/`advanceAfterPart` | `:1463~1490` | `:1587~1640` | 75% + 빈틈 6점, 자동 채움, 단계별 축하·토스트 |
| `pointerdown`/`pointermove`/`onUp` | `:1504~1587` | `:1662~1755` | 화면 기준 반경(52/40px), 멀티터치 가드, `exclPaths` 클립, `beginStrokeClip`/`endStrokeClip` |
| `tick` 가이드 | `:1628~1659` | `:1792~1834` | cat 색·속도, `#startBadge` 위치·표시 |
| 버튼 연결 | `:1844~1852` | `:1860~1877` | `btnDone` 재표시 시 `fillWinModal()`, `btnWinBucket` 핸들러 |

---

## 2. 반영 내역

### 2-A. ✨ 제미나이 UI/UX 패치 (전부 `cat` 한정 가드 `isCat()`)

1. **`.tool-btn.active` 강조** — 배경 `#FFE58A` 유지, `outline:3px solid var(--ink)`(offset 2px) + 흰 링(`box-shadow:0 0 0 4px #fff`). `buildDock`/`selectTool`에 `aria-pressed` 추가. (호출 시 `document.querySelector(".tool-btn.active")`의 outline/배경/`aria-pressed="true"` 확인)
2. **`#startBadge` + `#modeToast`** — 배지는 `#camera` 안에 두고 `applyCamera()`가 `font-size = 14/cam.s`로 역보정(화면에서 항상 14px), `transform`으로 손가락 아이콘 위에 띄움. 토스트는 `position:fixed` 중앙 상단, `.show` 1.8초(`showModeToast(msg, 1800)`), reduced-motion에서 transition 끔.
3. **430px 이하 터치 영역 48dp** — `.icon-btn` 40×46 → **48×48**, `.progress-pill` min-height 48, `.tool-btn` min-height 52(실측 55~57px), `.swatch`는 시각 크기 44px 유지 + **`.swatch::before`로 히트 영역 48×48**(`::after`는 하이라이트 장식 그대로). 아래 3-1 참고.
4. **`#winModal` 문구·CTA 위계** — `#winSub` 문구 + 주 버튼 `#btnWinBucket`("🎨 색칠하러 가기", **58px**, `#FFE58A`) / 보조 버튼 4개 **56px** / 행 간격 **12px**. `#btnWinBucket`은 `cat && allTraceDone && filled.size < regions.length`(따라 그리기를 마치고 색칠이 남았을 때)에만 표시. 핸들러: 모달 닫기 → `selectTool("bucket")` → 토스트 "색칠할 곳을 콕 눌러요". `btnDone`으로 모달을 다시 열 때도 `fillWinModal()`로 문구·버튼을 다시 계산.
   - 따라 그리기만 마쳤을 때: `winSub` "색칠할 곳이 남았어요! 콕 눌러 볼까요?" + `btnWinBucket` 표시
   - 1단계만 그렸을 때: "아직 따라 그릴 부분이 남았어요" + `btnWinBucket` 숨김
   - 7영역까지 다 칠했을 때(자동 축하): "저장하거나 다음 그림을 골라요" + `btnWinBucket` 숨김
5. **`applyCamera()` 역스케일 보정** — 원본 `54/cam.s`는 이미 `#camera scale(cam.s)`와 상쇄되어 화면에서 ~54px로 유지되고 있었음(원본에서도 실측 57.8px @2.19배). 패치는 `clamp(…, 10, 54)`로 감싸고, **새로 넣은 `#startBadge`의 글자 크기를 `14/cam.s`로 보정**. 실측: cam.s 2.187/2.718/3.479에서 fingerGuide 57.8/54.5/60.0px, 배지 95.6×30.2 ~ 102.1×32.8px, 글자 화면 14.0px 일정.
6. **`advanceAfterPart()` cat 단계별 축하 강도** — `sfxCatStage(stage)`(1단계 [659,880] / 2단계 [587,784,988] / 3단계 [523,659,784,1046,1318]), 폭죽 **1단계 12 / 2단계 18 / 3단계 26**(다른 그림은 원본 24 유지). 3단계 완료 시 `startCelebrate(false, {skipSfx:true})`로 `sfxAllWin`을 끄고 `sfxCatStage(3)`을 재생한 뒤 `selectTool("bucket")` 자동 전환 + 토스트 `"이제 색칠해요! 콕 눌러 칠해요"`(1.8초).
7. **`tick()` cat 가이드** — 미진행 점선 `rgba(148,163,184,0.24)`(다른 그림 `rgba(155,114,255,0.16)`), 현재 점선 `#FF6B4A`(밴드 `rgba(255,107,74,0.20+guideBoost*0.30)`), 화살표 `#FFE07A`(원본 `#FF94B4` — 주황 점선 위 대비 위해), 점선 흐름 `42→24`, 화살표 `28→17`, `prefers-reduced-motion`이면 흐름 정지, `#startBadge` left/top을 `#fingerGuide`와 같은 시작점으로 매 프레임 갱신.
   - 참고: 고양이는 3단계 모두 한 붓(경로 1개)이라 `others`(같은 단계의 다른 경로)가 항상 비어 있어, 연회색 점선은 `cat`에서 실제로는 그려지는 것이 없음(다른 그림은 cat 가드로 원본 색 유지). 코드는 지시서대로 반영.

### 2-B. 🧠 클로드 기술 개선

1. **크레파스 성능 최적화(전 그림)** — `drawSegment`의 7px 간격 `drawImage(crayonNoise)` 반복을 없애고 `pCtx.createPattern(crayonNoise,"repeat")`을 `strokeStyle`로 넣어 같은 획에 **stroke 1회** 더 긋는 방식. `ctx.save()/clip()/restore()`를 세그먼트마다 걸던 것을 **`beginStrokeClip()`/`endStrokeClip()`로 획(pointerdown~pointerup)당 1번**으로 변경(붓 포함). `drawSegment`는 크레파스·붓의 경우 `save/clip/restore` 없이 바로 긋는다. undo·clear·페이지 전환 시 `endStrokeClip()` 호출.
   - 질감 밀도: 패턴 1회 stroke의 투명도 `CRAYON_TEX_ALPHA = 0.7`으로 보정. 같은 빨강 획 밴드의 흰 배경 합성 평균 RGB 실측: 원본 `[255,135.5,135.5]`, 패턴 0.45→`121.2`, 0.6→`129.7`, **0.7→`133.8`**, 0.85→`134.6`, 1.0→`139.7` G값. 화면 확대 비교에서 0.85~1.0은 흰 점이 뭉쳐 얼룩져 보이고 0.7이 입자감·밀도 모두 원본에 가장 가까움.
   - 참고: 원본은 질감 스탬프가 획 중심선 ±20px까지 걸쳐 획 가장자리를 약 6px 넘어 질감이 번졌으나, 패턴 stroke는 선 두께(`lineWidth`) 안에만 질감이 들어가 가장자리가 더 깔끔함(획 내부 픽셀 수 43,896 → 23,318 @같은 25회 이동).
2. **고양이 겹친 영역 제외(색 넘침 차단)** — `regions` 우선순위(앞 = 작은 영역) 그대로 “자기 안에 앞선 영역이 없는 실제 주인 영역”을 **다각형 클립 경로 7개 `CAT_EXCL_D` → `curPic.exclPaths`**로 추가(4× 해상도 래스터화 → `cv2.findContours` → `approxPolyDP`, 총 3,767자, 768 좌표계 경계 오차 < 0.5px, 외곽선 14px 안에 묻힘).
   - 겹침 실측(768² 픽셀): 왼쪽/오른쪽 귀 안쪽∩머리 2,986씩, 머리∩몸 2,654, 방울∩머리 140, 방울∩배 714, 방울∩몸 1,124, 배∩몸 15,900, 몸∩꼬리 865, 삼중 방울∩머리∩몸 420 · 방울∩배∩몸 2,142.
   - 적용: 콕콕 색칠 `pCtx.clip(curPic.exclPaths[idx], "evenodd")`, 크레파스·붓 `beginStrokeClip`에서 `exclPaths[activeRegion]`을 `evenodd` 클립. 원본은 머리(68,714px) 중 6,112px(귀 안쪽 5,972 + 방울 140), 몸(46,724px) 중 18,824px(배 15,900 + 머리 2,654 + 방울 270)이 앞선 영역을 덮어칠 수 있었음 → 패치 후 0(경계 안티에일리어싱 제외).
   - 단순 even-odd(자기 경로 + 앞선 경로들)로는 `방울∩배∩몸` 같은 삼중 겹침에서 오히려 칠해지므로, 실제 소유권 마스크에서 뽑은 다각형으로 정확히 처리.
3. **따라 그리기 판정 안전장치(cat)** — `catPartDone()`: 덮개율 **75%** 이상 + **처음~마지막으로 덮은 점 사이의 연속 미커버 구간(빈틈) ≤ 6점(≈54px)**. 빈틈은 내부 구간만 세고, 아직 그리지 않고 남긴 뒷부분은 75% 비율이 막음(둘을 모두 만족해야 통과). 통과 시 `fillPartGaps()`가 남은 빈틈·뒷부분을 `covered=1`로 채우고 가이드 선을 `traceCanvas`에 이어 그림. `markBetween` 점프 한도 14는 그대로. 다른 그림은 원본 95% 유지.
   - 실측: 머리 121점 중 69%(84점) 미통과 → 76%(92점) 통과·몸통으로 이동. 몸통에서 앞 24점 + 40번 점부터 끝까지(약 82% 덮음, 11점 구멍) 미통과 → 구멍(25~35번 점) 메우면 통과. 통과 직후 손이 안 닿은 뒷부분(점 110·119) `traceCanvas` 알파 255(자동 채움 확인).
4. **화면 기준 터치 반경(cat)** — `getPt()`가 계산한 `viewK = 768 / paintCanvas.getBoundingClientRect().width`(화면 1px 당 768단위)를 이용해 시작 `52 × viewK`(화면 52px), 이동 `40 × viewK`(화면 40px). 원본은 `max(16,92/cam.s)`·`max(13,64/cam.s)`라 390px 폭·확대 2.187배에서 화면 44.3px / 30.8px.
   - 실측(390×844, cam.s 2.187, viewK 0.949 → 패치 시작 49.3 / 이동 38.0 768단위): 시작 — 원본 40px 통과·46px 실패 → 패치 46px 통과·52px 실패. 이동 — 원본 26px 통과·33px 실패 → 패치 36px 통과·42px 실패.
5. **멀티터치 오작동 방지** — `pointerdown`에서 `activePtr !== null`이면 `bucket`·`stamp`를 무시(획 도중 다른 손가락의 채우기·도장 차단). `cat` 외 그림에서도 획 클립이 유지되는 동안 채우기가 끼어들지 않도록 공통 적용. 실측: 획 도중 다른 손가락으로 콕콕 색칠 탭 — 원본은 머리 안쪽이 채워짐(`[255,107,107,255]`) → 패치 차단(`[0,0,0,0]`).
6. **`shadowBlur`** — 지시서대로 손대지 않음(반짝이 펜 전용 `:1384` 그대로).

### 2-C. 원본 대조에서 새로 발견해 처리한 것 (중요)

- **`.swatch::before` inset 보정**: 원래 지시서 예시는 `::after` 히트 확장이었고 `::after`는 하이라이트 장식과 충돌하므로 `::before`로 옮겼는데, 첫 구현 `inset:-2px`는 **버튼의 padding-box 기준**이라 3px 테두리 안쪽에서만 2px 늘어나 버튼 밖으로 **전혀** 나가지 않았음(`elementFromPoint`가 swatch 왼쪽 -1.5px에서 `.palette`를 반환). `inset:-5px`(= 테두리 3px + 바깥 2px)로 고쳐 44px 버튼 → **48×48 히트 박스**가 되었고, 이제 왼쪽·위 -2.5px 지점도 `swatch`로 판정됨. 인접 스와치 간격 7px(중심 간 51px > 48px)라 히트 영역끼리 겹치지 않음. `.swatch::after`(top 6px/left 9px 하이라이트)는 그대로.
- **320px대 보호 쿼리**: 430px 이하에서 아이콘을 48px로 키우자 320px 폭에서 오른쪽 그룹이 22px 넘침(원본은 맞음). `@media(max-width:340px)`에서만 간격을 줄이고 `.icon-btn` 가로 44px(높이 48px 유지)로 낮춰 320px에서도 넘침 없음(실측 오른쪽 끝 314/320).
- **터치 반경 환산 방향**: `viewK`를 곱해야 할 것을 나눗셈으로 먼저 넣어 52px가 57.8px가 되는 실수를 테스트에서 잡아 수정(`52*viewK` / `40*viewK`).
- **`advanceAfterPart` 3단계 소리**: 원본 `startCelebrate`가 `sfxAllWin`을 무조건 재생하므로, cat 3단계 완료 시 `sfxCatStage(3)`과 겹치지 않게 `opts.skipSfx`를 추가.
- **reduced-motion**: 가이드 흐름(`flowT`)을 `prefers-reduced-motion`에서 0으로 고정하는 처리는 가이드 코드를 공유하므로 모든 그림에 적용됨(정지 화살표만 보이고 따라 그리기 동작은 동일).

---

## 3. 검증 결과

**환경**: Linux x86_64 · **Playwright 1.66.1** headless **Chromium 161.0.8219.4 (chrome-headless-shell, SwiftShader)** · viewport 390×844(기본)·360×740·320×568 등 · DPR 2 · touch/mobile 컨텍스트. Playwright Python 패키지와 브라우저는 이 작업에서 로컬 설치(`/workspace/.local`, `/workspace/.cache/ms-playwright`, 라이브러리는 `/workspace/tmp/sysroot`). 페이지 오류·콘솔 오류는 전 테스트에서 **0건**.

| # | 검증 항목 | 결과 |
|---|---|---|
| 1 | 로드·JS 구문/런타임 | 전 테스트 `pageerror` 0, 콘솔 error 0. (Chromium 파싱·실행으로 대체) |
| 2 | cat 1단계 가이드 색 | `guideCanvas` 픽셀: 주황(#FF6B4A 계열) 17,301px · 보라 0 · 연회색 0 |
| 3 | 따라 그리기 판정 | 69% 미통과 / 76% 통과 / 82%+11점 구멍 미통과→메우면 통과 / 3단계 80% 완료 / 자동 채움 확인 |
| 4 | 3단계 완료 → 자동 전환 | tool `bucket`, 토스트 "이제 색칠해요! 콕 눌러 칠해요" 표시 후 1.8초 뒤 숨김, 3별 done |
| 5 | 콕콕 색칠 7영역(서로 다른 색) | 머리(빨강) 후 방울·좌/우 귀·배·몸·꼬리 α=0, 각 영역 채운 뒤 이전 영역 RGB 불변. 모든 영역이 배타 영역에만 채워짐 |
| 6 | 크레파스 겹침 침범 | 머리→왼쪽 귀 안쪽 획: 귀 안쪽 칠해진 픽셀 원본 ≈1,388 → 패치 ≈8(경계 AA) |
| 7 | 멀티터치 | 원본 채우기 실행 → 패치 차단 |
| 8 | 터치 반경 | 위 2-B-4 실측표와 일치 |
| 9 | `#winModal` 3상태 | 1단계만: `btnWinBucket` 숨김·"아직 따라 그릴 부분이 남았어요" / 따라그리기 완료: `btnWinBucket` 58px·보조 56px·간격 12px·"색칠할 곳이 남았어요! 콕 눌러 볼까요?" → 클릭 시 모달 닫힘·bucket·토스트 / 7영역 완성: 자동 모달·`btnWinBucket` 숨김·"저장하거나 다음 그림을 골라요" |
| 10 | 레이아웃 | 360/390/412/430: 가로 넘침 0, `.icon-btn` 48×48(5개), `.tool-btn` 55~57px, `.swatch` 44×44 + `::before` 48×48 히트, 상단 바 겹침 없음. 431/768: 원본 규격(44px). 320: 340px 쿼리로 넘침 0 |
| 11 | 강아지(dog) 회귀 | 가이드 보라 14,509px(원본 14,514) · 주황 0 · 회색 0, `startBadge` 숨김, 80% 미통과·97% 통과 동일 |
| 12 | undo/clear/자유모드 | 크레파스 획 3,063px → undo 0 → 재획 2,532px(클립 복구). 모두 지우기 확인 후 paint 0·tool trace. 빈 종이: 크레파스·붓·반짝이·거울(대칭 2배)·도장·지우개 정상 |
| 13 | 이어하기 | 1단계 60% → 홈 → 다시 cat: trace α 9,392→10,399, 배지·손가락 표시, 이어서 그리면 몸통으로 통과 |

### 크레파스 프레임 비용 (원본 vs 패치)

방법: `cat` 열기 → 크레파스 → 머리 영역 안을 약 48px 간격 지그재그 25개 `pointermove`(원본 크레파스는 이동당 `drawImage` 약 7회) 반복 5회 · 각 이동 직후 `getImageData(0,0,1,1)`로 캔버스 flush를 강제한 뒤 이동당 시간 측정(중앙값).

| 도구 | 원본 (ms/move) | 패치 (ms/move) | 변화 |
|---|---|---|---|
| **크레파스** | 0.204 ~ 0.213 (중앙값 0.208) | **0.108 ~ 0.117 (중앙값 0.113)** | **약 1.85배 빠름(−46%)** |
| 붓 | 0.100 | 0.113 | ±0.013(오차 수준, 클립 1회 전환 이득 미미) |
| 반짝이 펜 | 0.042 | 0.042 | 동일(미변경) |

> 지시서의 참고치(1.1~1.3ms → 0.7~0.85ms)는 다른 기기/측정 방식 기준으로 보이며 이 헤드리스 환경에서는 절대값이 훨씬 작게 나오지만, 같은 방향(약 45% 감소, `drawImage` 호출 수십 회 → 0회)의 개선은 재현됨. 60fps 예산 16.7ms 대비 0.1ms 수준이라 절대값 자체는 양쪽 모두 병목 아님. 실제 안드로이드 폰(특히 WebView)에서 재측정 필요.

### 스크린샷 (390×844, DPR 2 — 실기기 아님)

- `downloads/kids-drawing-app-phase1-cat-01-step1-guide.png` — 1단계 머리 가이드(주황 점선·노랑 화살표·"여기서 시작" 배지·활성 도구 링)
- `downloads/kids-drawing-app-phase1-cat-02-trace-done-toast.png` — 따라 그리기 완료 직후(bucket 자동 전환 + 토스트)
- `downloads/kids-drawing-app-phase1-cat-03-win-modal.png` — 완성 모달(색칠 남음: 주 버튼 "🎨 색칠하러 가기" 58px)
- `downloads/kids-drawing-app-phase1-cat-04-filled.png` — 7영역 다른 색으로 다 칠한 고양이(겹침 침범 없음)
- `downloads/kids-drawing-app-phase1-cat-05-360.png` — 360×740 레이아웃
- 비교용(작업 폴더 `/workspace/tmp/p1/`): `shot_crayon_clip_orig.png`·`shot_crayon_clip_patched.png`(크레파스 침범 비교), `tex_compare.png`(질감 α 비교), `excl_preview.png`(제외 영역 다각형 미리보기)

---

## 4. 남은 위험 · 미확인

1. **안드로이드 폰 실기 미확인** — 이 작업 환경에는 실기기가 없어 헤드리스 Chromium(데스크톱 엔진, SwiftShader)으로만 검증. Android Chrome/WebView에서의 `Path2D` + `ctx.clip(path,"evenodd")` 지원·성능, `createPattern` 질감, CSS `outline` 둥근 모서리 처리는 실기 확인 필요(모두 Chrome 100+ 표준 기능).
2. **크레파스 질감 차이** — 패턴 1회 stroke(alpha 0.7)는 원본(7px 간격 반복 스탬프)과 입자 분포가 완전히 같지는 않음. 평균 밀도는 맞췄고(위 표) 화면 비교로 0.7을 골랐으나, 아이·부모 취향 피드백에 따라 값 조정 여지. 질감이 선 두께 밖으로 6px 번지던 원본 특성은 사라짐(깔끔해짐).
3. **판정 75% + 빈틈 6점의 체감** — 768 좌표 기준 6점 ≈ 54 canvas px, 화면상(~1px/단위 부근) 약 50px. "빈틈"은 처음~마지막 커버 지점 사이만 세는 해석을 택했음(뒷부분은 비율로 막고 통과 시 자동 채움). 최종값은 뮤즈 실기 QA·아이 반응으로 확정 필요.
4. **`startBadge` 텍스트 선명도** — `#camera`의 CSS `scale()` 안에서 4~6.4px로 레이아웃된 글자를 확대 렌더링(Chromium은 합성 레이어에서 스케일 반영해 래스터화). 스크린샷상 읽기 충분하나 일부 Android WebView에서 약간 흐릴 수 있음.
5. **멀티터치 가드는 common** — `bucket`/`stamp` 차단을 cat 외 그림에도 적용(획 클립 상태 보호를 위해 필요). 차단 시 두 번째 손가락 탭은 무시되며 안내는 없음.
6. **320px 미만(예: Galaxy Fold 커버 280dp)** 은 테스트하지 않음(그 폭에서도 넘치지 않을지는 미확인).
7. **`#winModal` CTA 정책** — "색칠하러 가기"는 `cat && allTraceDone && 색칠 남음`일 때만 노출하는 것으로 정함(지시서에 조건 상세 없음). 따라 그리기 전에 `완성했어요`(♥)를 누르면 원본처럼 축하가 시작되고 모달 문구만 "아직 따라 그릴 부분이 남았어요"로 바뀜.
8. **뮤즈 QA·PR 미생성** — 브랜치 푸시만 했고 PR은 만들지 않았음. `STATUS.md`도 피클 본실행에서 갱신 필요.
