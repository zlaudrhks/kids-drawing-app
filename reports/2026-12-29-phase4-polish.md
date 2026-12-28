# 2026-12-29 · 피클 · Phase 4 두께 조절 · 고대비/순차 추적 · 4분할 숫자 색칠 + 마스코트

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` (private) |
| 기준 브랜치 | `phase3-polish` `474a575` (보존) |
| 작업 브랜치 | **`phase4-polish`** (`main`·`phase1-cat`·`phase2-landscape`·`phase3-polish` 보존) |
| 수정 파일 | `src/index.html` 2,827줄 → **3,223줄 · 199,423 B** · sha256 `5bdb79ea17aa5b61b726bf90767eec79bbe66a304e486113dcef36ca79cbca5a` |
| 동기화 | `android-capacitor/www/index.html` = 같은 내용 |
| 단일 테스트 HTML | `/workspace/downloads/kids-drawing-app-phase4.html` (같은 sha256) |
| 스크린샷 | `/workspace/downloads/kids-drawing-app-phase4-screenshots/` 17장 |
| 측정 JSON·스크립트 | `/workspace/tmp/phase4/phase4_metrics.json` · `/workspace/tmp/phase4/verify_phase4.py` |

사용자 지시 원문: `"많이 좋아졌어, 두께를 조절할수 있는 것도 있으면 좋겠고 따라 그릴때 너무 잘안보이고 너무 모든점선을 다 색칠이 되는것같아 녹화영상을 참고해서 이런 내용도 추가할수 있나?"` → 승인 `"위 4가지(두께 조절·점선 가시성·순차 추적·4분할 숫자 색칠 줌인+마스코트 축하)를 phase4-polish 브랜치로 바로 반영해서 테스트 HTML로 줘."`

오리지널 원칙 유지: 비미부 로고·캐릭터(곰돌이)·그림·사운드 복사 없음. 마스코트는 새로 그린 SVG **병아리** 1종. 외부 의존성·네트워크 호출 0. 참고 영상은 `attachments/2026-12-29/1000049143-…mp4`(83초, `tmp/bimiboo_vid2/sheet_00_30.jpg`·`sheet_32_62.jpg`·`sheet_64_80.jpg` 프레임 시트) — UX 원리만 참고.

---

## 2. ① 브러시 두께 조절 (3단계, 글자 없는 젤리 버튼)

- 상수 `BRUSH_SIZES = [0.6 얇게, 1 보통, 1.6 굵게]` (`:1239`), 상태 `S.brushScale` (기본 1, 그림 열 때 1로 초기화).
- 도구 패널(`#toolPanel`, 2×2 도구 그리드 아래 한 줄)에 `.thick-row` 3버튼 추가 (`buildPanels` `:2958~2973`, CSS `#phase4-style` `.thick-btn` `:333~345`).
  - 버튼 내용은 **글자 0개** — 작은 점·중간 점·큰 점 SVG 원(반지름 5.2 / 8.6 / 12.4), `aria-label` 얇게·보통·굵게.
  - 선택 시 패널을 **닫지 않고** 즉시 반영, 활성 버튼은 금색 젤리 + `scale(1.12)` + 흰/초코 이중 테두리 링(`box-shadow … 0 0 0 .72dvh var(--ink)`), 둥근 모양 3D 하이라이트·립은 Phase 3 젤리 계열 그대로.
- 굵기 반영: `onPaintDown`에서 `S.lastWidth = round(base × S.brushScale)` — 크레파스 54 / 마커 52 / 반짝이 46 기준 (`:2424`). 숫자 색칠(`58`, 자동 채움 판정 반경 24)과 따라 그리기 선(별도 `traceWidth`)은 영향 없음.
- 사각사각 마찰음 연동 (`brushAudioMul` `:1376`, `updateScratch`): 굵기별 볼륨 배율 **0.70 / 1.00 / 1.32**, 밴드패스 중심 주파수에 `(scale−1)×420Hz` 가감.
- `localStorage` draft(`kids-drawing-app-phase3:v1:draft`)에 `brushScale` 저장 → 새로고침 후 같은 그림을 열면 두께와 활성 버튼이 함께 복원 (`saveDraftNow` / `restoreDraftFor` + `updateThickUI`).

## 3. ② 따라 그리기 점선 가시성 — 2겹 고대비 가이드

`drawGuide(t)` 전면 재작성 (`:2133~2226`). 화면 1px당 논리 단위 `K = SIZE/(stageWidth×cam.s)`로 줌과 무관하게 **화면 기준 두께**를 고정.

| 요소 | Phase 3 | Phase 4 |
|---|---|---|
| 받침선(halo) | 주황 반투명 24px (배경과 섞임) | **넓은 흰 반투명 받침선 28px** (`rgba(255,255,255,.93)`) — 그림·배경과 분리 |
| 점선 | `#FF6B4A` 9px, dash 12·18 | **진한 파랑 `#1C4FD8` 12px**, dash 13·9 흐르는 애니메이션 + 점선 가운데 얇은 흰 반짝임 3.2px |
| 현재 진행 구간 | 없음(전체 경로 동일) | **커서부터 앞쪽 6점(≈54px)** 을 밝은 주황 `#FF7A00` 14px + 흰 받침 23px로 숨쉬듯 강조 |
| 화살표 | 22px, 노랑 | 약 **35px** 주황 화살표 + 흰 외곽선, 앞 구간을 따라 흐름 |
| 시작/현재 커서 배지 | 50px 노란 링 | **62px**(맥박 0.9~1.12배) 흰·연노랑 원판 + 주황 6px 링 + 중앙 주황 점 + 흰/주황 글로우 |
| 손가락 힌트 | 56px | **74px** (`74/cam.s`), 그림자 추가 |
| 지나간 구간 | 가이드가 덮어 traced 선이 가려짐 | 가이드는 **남은 구간(커서 다음 점~끝)에만** 그려 traced 잉크가 그대로 보임 |

측정 (`guideCanvas` 픽셀, 844×390): 파랑 점선 8,960px · 흰 받침 15,458px(2겹 확인) · 주황 강조 818px · 평균 점선 색 `rgb(31,82,217)` → 흰색 대비 **6.45:1** (WCAG AA 4.5:1↑) · 배지 56~69px · 손가락 74px.

## 4. ③ "한꺼번에 다 칠해짐" 수정 → 엄격한 순차 추적 (`cursorIdx`)

원인: Phase 3 `traceMove`가 `markNear(±4점 ≈ 36px)` + `markBetween(최대 16점)` + 이동 반경 42px로, 가까운 곳만 스쳐도 앞뒤 점선이 한꺼번에 채워졌다.

해결 (`:1935~1978`, `traceDown`/`traceMove` `:2082~2131`, `checkAdvance` `:2024~2033`):

- 상태 `S.cursorIdx` = 현재 구간(range)에서 **순차적으로 칠해진 마지막 점**. 시작은 `range.start`, 구간/단계가 넘어가면 새 range.start로 초기화.
- `nearestNearCursor(pt)`: 현재 **커서 바로 앞 좁은 윈도우 `[cursorIdx−1, cursorIdx+3]`(≈27px)** 안에서만 가장 가까운 점을 찾는다. 윈도우 밖(중간·끝부분)은 후보에 없음 → 멀리 있는 점선은 어떤 경우에도 칠해지지 않는다.
- `advanceCursorTo(idx)`: 커서는 **앞으로만** 최대 3점 전진, `covered[prev..target]=1` 후 그 구간만 `traceCanvas`에 잉크로 잇는다(별도 tail 보간 없음).
- `traceDown`도 같은 윈도우 + 손가락 반경 46px 안일 때만 시작. 벗어나면 `guideBoost=1`(가이드가 두꺼워져 주의 환기)만.
- `checkAdvance`: `TRACE_RATIO = 0.95` 유지 + **끝점 도달 시**(`cursorIdx ≥ range.end−1`) 남은 1~2점을 자연스럽게 마무리. 통과 시 `fillPartGaps`→ 다음 구간/단계.
- 중간 저장 복원 시 `covered`의 연속 prefix로 `cursorIdx` 재계산.

### 순차 추적 수치 검증 (고양이 1단계 = 점 100개, 844×390)

| 시나리오 | cursorIdx | 칠해진 점 | coverage | 결과 |
|---|---|---|---|---|
| 시작 직후 | 0 | 0 | 0 | — |
| **중간(50번 점)만 콕 찍기** | 0 | **0** | 0 | ❌ 통과 없음 · 점프 없음 |
| **끝 90% 지점만 탭** | 0 | **0** | 0 | ❌ 점프 없음 |
| **끝점(index 99 = 시작점과 같은 닫힌 루프 위치)만 탭** | 0 | **1**(시작점 1개) | 0.01 | ❌ 그 1점만, 점프 없음 |
| **시작점에서 살짝 긋기(0→6)** | 6 | 7 | 0.07 | 미통과 (`stepIdx 0`) |
| 커서에서 누른 채 **한 번에 60번 점으로 점프 시도** | 6 | **7** | 0.07 | 점프 없음 |
| **순서대로 90%까지**(0→89) | 89 | 90 | **0.90** | 미통과 (`stepIdx 0, subIdx 0`) |
| 이어서 **순서대로 완주** | 94에서 통과 | 95 | **0.95** | ✅ `stepIdx 1` (95/100) |
| 1단계(몸통, 열린 경로 65점) **끝부분 −6점만 탭** | 0 | **0** | 0 | ❌ 거부 |
| 1단계 순서대로 완주 | 61에서 통과 | 62 | **0.954** | ✅ `stepIdx 2` |
| 2단계(꼬리) 완주 | — | — | — | ✅ `allTraceDone=true`, `stepDone [true,true,true]`, 축하 파티클 117 |

## 5. ④ 83초 녹화 기반 4분할(2×2) 숫자 색칠 줌인 + 오리지널 마스코트 축하

### 5-1. 4구역 줌인 · 구역별 칩 · 패닝

- 상수 `NUM_QUADS = [좌상(0), 우상(1), 우하(2), 좌하(3)]`(`:1242`), `NUM_QUAD_S = 2.0`(구역 384px가 무대 768을 꽉 채움), `quadOfPoint`(`:1248`) 0 LT · 1 RT · 2 RB · 3 LB.
- `ensureNumSamples(np)`(`:2487~2523`): 기존 전역 표본 `_samples`는 유지하고, 표본을 구역별 `_quads.samples[q][n]`로 1회 분할. `_quads.nums[q]` = 그 구역에 표본이 1개 이상 있는 **영역의 번호만**.
- `openNumber`: 타일 줌인(0.56)에서 이어서 **좌상 구역(배율 2.0, 192,192)으로 부드럽게 줌인**. 구역 전환은 기존 카메라 보간(지수 0.12/frame, `S.camMoving`) 그대로 ~0.8s 패닝, 완료 후 transform 고정.
- `renderQuadChips()`(`:2514`): 오른쪽 금테 트레이에 **현재 구역의 아직 안 칠한 번호 칩만** 표시(다른 구역 번호는 안 보임).
- 색칠은 구역 안쪽만: `numberDown`이 현재 구역 rect 밖 터치를 무시, `beginNumClip`이 `rect(구역) ∩ unionByNum[n]`으로 클립, 72% 판정은 `_quads.samples[q][n]`(구역 안 표본) 기준 → `AUTO_FILL_RATIO = 0.72` 유지. `drawChecker`도 구역 rect로 클립, `updateNumLabels`는 구역별로 완료된 라벨만 숨김.
- 번호 완료 → `finishNumber`가 그 구역 몫만 채우고 `numDoneQ[q].add(n)`, 칩 팝 제거, 다음 번호 활성(430ms).
- 구역의 번호를 모두 칠하면 `completeQuadrant`(`:2682`): **작은 종이 꽃가루 18장**(현재 카메라 시야 안에서 터짐, `spawnViewPaperConfetti`) + 마림바 → 700ms 뒤 `gotoQuadrant(q+1)`로 **부드럽게 패닝**, 도착(560ms) 후 다음 구역 첫 번호 체커보드 활성.
- `nfish`는 4구역 모두 `[1,2,3]` 영역이 있어 구역마다 3번호(합 12회), `nrocket`은 `[[1,2],[1,2],[1,2,3],[1,3]]`, `nbutterfly`는 `[[1,2,4],[1,2,4],[1,3,4],[1,3,4]]` — 구역별로 실제 다른 칩 구성.

### 5-2. 최종 줌아웃 · 마스코트 · 보라 젤리 다시 하기(↻)

- 4구역 완성 → `completeNumber`(`:2711`): 칩 트레이 숨김, **전체 그림(384,384,1)으로 줌아웃**, `celebratePic(true)`(그림 들썩임·눈웃음·눈 깜빡임) + 마림바 완성음 + `markDone`·`saveGallery`.
- 560ms 뒤 줌아웃이 끝나갈 때 **불꽃 3발 + 종이 꽃가루 32장**, 전체 완성 화면이 그대로 축하 화면(Phase 3의 별 모달 `winOverlay`는 숫자 색칠에서 띄우지 않음 — 영상 72~80초처럼 완성 그림+마스코트+↻가 보이게).
- **오른쪽 상단 `#btnNumReplay`**(`:502`): 보라색 3D 젤리(라디얼 그라데이션 + 흰 inset 하이라이트 + `0 .5dvh 0 #5B33C0` 립 + `replayPop` 등장). 누르면 `clearDraft()` 후 같은 숫자 그림을 처음(좌상 구역)부터 다시 시작.
- **왼쪽 하단 `#numMascot`**(`:508`): 새로 그린 **오리지널 병아리 SVG**(둥근 노란 달걀 몸·머리깃·주황 부리·볼터치·파란 리본·날개) + CSS 애니메이션 — `mascotSway`(몸 흔들림), `mascotBlink`(눈 깜빡임 1.75s), `mascotWingL/R`(날개 퍼덕), `mascotHeart ×3`(하트 상승), `mascotSpark ×4`(반짝이), `mascotIn`(통통 등장). `prefers-reduced-motion`이면 전부 정지. `shadowBlur`·`backdrop-filter` 미사용.
- 떠날 때/다른 그림 열 때 `hideNumFinale()`로 숨김. `__kd.state`에 `mascotShown`·`numReplayShown` 노출.
- 중간 저장: draft에 `numDoneQ`(구역별 완료 번호 배열 4개)·`quadIdx` 추가(+구버전 `numDone` 호환). 복원 시 구역별 채운 색을 다시 칠하고, 남은 번호가 있는 구역으로 카메라를 스냅, 끝까지 완료된 저장본이면 최종(줌아웃+마스코트+↻) 상태로 복원.

### 5-3. 숫자 색칠 검증 (Playwright, 844×390 · nfish / 915×412 · nrocket)

| 항목 | 측정값 | 판정 |
|---|---|---|
| 진입 줌인 | 200ms 시점 타일 클론→캔버스 전환 중, 1.5s 뒤 `cam (192,192,2.0)` = `quadTarget(0)` | ✅ |
| 구역0 칩 | `["1:active","2","3"]` (= `numQuadNums[0]`), 트레이 표시 | ✅ |
| 구역0 유휴 0.7s 카메라 변경 | **0회**, 첫 번호 칠하는 동안 **0회** | ✅ |
| 구역0 번호1 자동 채움 | 커버리지 72% 자동 채움 → `numDoneQ[0]=[1]`, 칩 `["2:active","3"]` | ✅ |
| 구역0 완료 | `numDoneQ[0]=[1,2,3]`, 종이 꽃가루 **18개**, 약 0.7s 뒤 구역1로 패닝 | ✅ |
| 구역1 진입 | `cam (576,192,2.0)`=target, 칩 `["1:active","2","3"]`, `numDoneQ[0]=[1,2,3]` 유지 | ✅ |
| 구역2 진입 | `cam (576,576,2.0)`, 완료 후 `numDoneQ=[[1,2,3],[1,2,3],[],[],]` | ✅ |
| 구역3 진입 | `cam (192,576,2.0)`, 칩 `["1:active","2","3"]` | ✅ |
| 최종(마지막 번호 직후) | `numAllDone=true`, `celebrating=true`, `mascotShown=true`, `numReplayShown=true`, 칩 트레이 숨김, 카메라 줌아웃 중(1.41→) | ✅ |
| 최종(1.4s 뒤) | `cam (384,384,1)`, 마스코트 97.5px 좌하단(10,287) 표시·애니 6종, ↻ 53px 우상단(783,7) 표시, `winOverlay=false`, 갤러리 `["물고기","고양이"]`, done `["cat","nfish"]` | ✅ |
| ↻ 다시 하기 | 클릭 1.4s 뒤 `quadIdx 0`, `numDoneQ` 4구역 빈 값, `activeNum 1`, 칩 `["1:active","2","3"]`, 마스코트·↻ 숨김, `cam (192,192,2)` | ✅ |
| 중간 저장 복원 | 첫 번호 완료 후 새로고침 → 최근 타일 `nfish` → `quadIdx 0`, `numDoneQ [[1],[],[],[]]`, `activeNum 2`, 칩 `["2:active","3"]`, `cam (192,192,2)`, 페인트 6,017→6,278 | ✅ |
| 915×412 `nrocket` | 트레이 칩 구역0 `["1:active","2"]`(3 없음 — 필터링), 구역0 완료 후 구역1 진입 시 `["1:active","2"]` | ✅ |

---

## 6. 불변 조건 · 회귀 검증

| 항목 | 측정값 | 판정 |
|---|---|---|
| 콘솔 오류 | `844×390` **0건** · `915×412` **0건** | ✅ |
| 크레파스 깜빡임 회귀 (고양이 머리, pointermove **361회**) | 전체 `clearRect(≥700²)` **0회** · paintCanvas/offscreen clearRect **0회** · `#camera` style/class 변경 **0회** · 머리 영역 밖 누출 **0** (inside 14,484 / edgeAA 127 / leak 0) · 마찰음 `scratchOn` 유지 | ✅ |
| 두께별 실제 선 굵기(논리 px) | 0.6 → **36** · 1.0 → **62** · 1.6 → **98** (0.58 : 1 : 1.58) | ✅ |
| 두께 선택 UI | 버튼 3개·글자 `""`·`aria-label` 얇게/보통/굵게·활성 `scale 1.12` + 이중 링 · 선택 후 패널 열림 유지 · 패널 크기 156×147(844) / 161×152(915, 뷰포트 안) | ✅ |
| 두께 → 마찰음 | 최대 게인 **0.0290 / 0.0415 / 0.0548** (0.70 : 1 : 1.32) · 밴드패스 주파수 1,907 / 2,075 / 2,327 Hz (+168 / +252 = ±420×Δscale) | ✅ |
| 두께 → 중간 저장 | 저장본 `brushScale 1.6` → 새로고침 복원 `brushScale 1.6`, 활성 버튼 `1.6` | ✅ |
| 따라 그리기 가이드 대비 | 흰 대비 **6.45:1**, 2겹(halo 15,458px + 파랑 8,960px) | ✅ |
| 순차 추적 | §4 표 참조 — 중간/끝 탭 0점, 점프 시도 무효, 90% 미통과, 95% 통과 | ✅ |
| 유휴 rAF | 그리기 완료·대기 상태에서 파티클/카메라 정지 시 rAF 작업 0 (Phase 3 구조 유지), `shadowBlur`/`backdrop-filter` 신규 0 | ✅ |
| 레이아웃 | 915×412 문서 넘침 없음(915×412), 도구 패널 뷰포트 안, 세로 회전 `#rotateOverlay grid`/`#app none` | ✅ |

### 스크린샷 (`/workspace/downloads/kids-drawing-app-phase4-screenshots/`)

1. `phase4-01-tool-panel-thickness.png` — 도구 패널 + 글자 없는 두께 3단계 젤리 버튼(보통 활성)
2. `phase4-02-thick-1.6-stroke.png` — 굵게(1.6×) 무지개 크레파스 획(선 굵기 98)
3. `phase4-03-trace-guide-contrast.png` — 고대비 2겹 점선 가이드 + 주황 진행 구간 + 큰 배지·손가락
4. `phase4-04-trace-sequential-mid.png` — 순차 추적 진행 중(커서 주변 주황 구간, 앞쪽은 파랑 점선 유지)
5. `phase4-05-trace-complete-celebrate.png` — 따라 그리기 완주 축하
6. `phase4-06-number-zooming.png` — 숫자 색칠 진입 줌인 전환
7. `phase4-07-number-quad0.png` — 구역0(좌상) 확대 + 구역 번호 칩 [1,2,3]
8. `phase4-08-number-quad0-next.png` — 구역0 1번 완료 → 2번 체커보드·칩 [2:active,3]
9. `phase4-09-number-quad1.png` — 구역1(우상) 패닝 후
10. `phase4-10-number-quad2.png` — 구역2(우하)
11. `phase4-11-number-final-zoomout-confetti.png` — 최종 줌아웃 + 꽃가루·마스코트·↻ 등장
12. `phase4-12-number-final-mascot-replay.png` — 완성 화면(병아리 마스코트 + 보라 ↻ 버튼)
13. `phase4-13-number-restored.png` — 새로고침 후 중간 저장 복원(구역0, 2번 체커보드)
14. `phase4-14-hub-915x412.png` — 915×412 허브
15. `phase4-15-dog-trace-915x412.png` — 915×412 강아지 따라 그리기 가이드
16. `phase4-16-tool-panel-thickness-915x412.png` — 915×412 도구 패널(두께 버튼 포함)
17. `phase4-17-nrocket-quad0-915x412.png` — 915×412 로켓 구역0, 칩 [1,2]만(3 필터링)

---

## 7. 남은 위험 · 미확인 / 다음 액션

1. **실기기(안드로이드 폰) 미확인** — 새 두께 버튼 45×33px(터치 세로 33px은 48dp 미만 → 부모/아이 손가락에는 누르기 쉬운 넓은 버튼이지만 실기 확인 필요), 마찰음 음량 차이(0.7~1.32배) 체감, 4분할 패닝의 30개월 아동 반응, 마스코트 CSS 애니메이션 WebView 성능.
2. **무대 둥근 모서리(5dvh)와 구역 가장자리** — 배율 2.0에서 구역의 바깥 모서리 약 19px는 무대 라운드 코너에 잘려 보이지 않는다(그 부분은 터치도 되지 않음). 72% 자동 채움이라 구역 완료에는 지장 없음(실측: 구역당 표본 100여 개 중 0~1개 클리핑). 거슬리면 다음 단계에서 `NUM_QUAD_S` 1.9 + 약간의 마진으로 조정 가능.
3. **구역별 같은 번호 반복** — 물고기처럼 번호가 4구역 모두에 걸친 그림은 구역마다 1·2·3을 다시 칠한다(합 12회). 영상의 반복 번호 칩과 같은 원리지만 아이에게는 다소 많을 수 있어 실기 반응 후 구역별 번호 축소 여지.
4. **Phase 3의 APK 빌드 대기 그대로** — `.github/workflows/build-android-apk.yml`은 여전히 GitHub App `workflows` 권한 차단으로 푸시 불가(로컬 보관, 인덱스 제외). 사용자가 GitHub 웹에서 커밋하거나 App에 Workflows 권한을 주면 Actions가 돌아 `phase3-apk` 프리릴리스·Artifact로 APK 생성(워크플로는 `phase3-polish` 트리거 기준이므로 Phase 4 반영 빌드는 트리거 브랜치 조정 필요).
5. **기존 `docs/BIMIBOO-SPEC.md` 미갱신** — 83초 2차 녹화(4분할·마스코트) 분석은 이 보고서 §5로 대체. `STATUS.md`·`reports/README.md`는 이 보고서와 함께 갱신.
