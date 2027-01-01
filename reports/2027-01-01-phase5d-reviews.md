# 2027-01-01 · 피클 · Phase 5d 뮤즈 QA 재검증 · 클로드 재검토 → Phase 5e 보완

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` |
| 기준 브랜치 | `phase5-draw-color` `bc90dd4` (Phase 5d) → Phase 5e 커밋 |
| 수정 파일 | `src/index.html` · `index.html` (바이트 동일) 4,580 → 4,648줄 · 293,858 → 297,831 B · sha256 `0dedcd1c3d198f3a75d20105bdb9ed3a458c810977363468cf9ab5b2654452ea` |
| 추가 파일 | `reports/2027-01-01-phase5d-reviews.md`(이 문서) |
| 검증 스크립트 | `/workspace/tmp-phase5e/repro_wheel.py` · `test_phase5e_v2.py` · `test_snail.py` · `crop_snail.py` · `test_sweep.py` · `test_touch_*.py` |
| 스크린샷 | `/workspace/tmp-phase5e/free_wheel_end_1024x600.png` · `free_wheel_end_780x360.png` · `trace_picker_780x360.png` · `trace_picker_1024x600.png` · `dsnail_stage2.png` · `dsnail_stage2_1024x600.png` · `dsnail_shell_crop.png` · `dsnail_finale.png` |
| 로그 | `/workspace/tmp-phase5e/logs_test_picker.log` · `logs_test_snail.log` |

사용자가 Phase 5d(`bc90dd4`)에 대한 **뮤즈 QA 재검증 결과**와 **클로드 코드 검토**를 보내왔다.

## 2. 검토 결과 요약

### 뮤즈 QA 재검증
| # | 항목 | 결과 |
|---|---|---|
| ① | 완성 화면 회색 곡선 잔류·1px 틈 | 통과 |
| ② | 자유 색칠하기 피커 스크롤 | **미통과** — 드래그·화살표는 끝 카드까지 이동하지만 **마우스 휠이 무반응** |
| ③ | 활성 선택 링 | 통과 |
| ④ | BGM | 통과 |

### 클로드 재검토 — 실제 코드 확인
| 항목 | 판정 | 조치 |
|---|---|---|
| `tap vs drag 6px` 임계값, 이동 후 `setPointerCapture`, `fit` 모드에서만 `justify-content:center`, `onPaintUp`의 `pointerId` 가드(`end`/`cancel`/`lostpointercapture`), `pagehide` 핸들러 | `bc90dd4`에 이미 정상 구현 | 변경 없음 |
| ① 피커 휠 무반응 | 재현됨 | 수정 (아래 3-A) |
| ② `pickRow1`(7장) vs `pickRow2`(6장) 스크롤 동기화 엣지케이스 | 재현됨 | 수정 (아래 3-B) |
| ③ 달팽이 껍데기 소용돌이 선 굵기 18% 얇아짐 | 확인됨 | 수정 (아래 3-C) |

## 3. 원인 분석과 수정 내역

### A. 자유 색칠하기 피커 휠 무반응 — **CSS `scroll-snap-type:x proximity`가 작은 휠 델타를 카드로 되돌림**
- `openPick`의 `wheel` 핸들러는 `scrollPickerTo(pickRow1.scrollLeft + d, false)`로 `scrollLeft`를 직접 옮겼지만, `.tile-row`에 걸린 `scroll-snap-type:x proximity`(기본 CSS `:37`)가 **프로그램적 `scrollLeft` 이동 직후 Chromium이 가장 가까운 스냅 지점으로 되감아** 버렸다.
- 카드 간격(pitch)은 1024×600에서 260.6px(카드 250.4 + 간격 10.2), 스냅 반경은 약 절반(≈130px). 실제 마우스 휠 한 칸(≈100px)은 늘 0번 카드로 스냅백 → 아무리 굴려도 `scrollLeft`가 0에 머물러 **무반응**으로 보였다. `deltaMode=1`(줄 단위, `deltaY=3`)도 같은 이유로 0.
- 재현(수정 전 `bc90dd4`, `repro_wheel.py`): 1024×600 자유 모드에서 `mouse.wheel(0,100)` 12회 연속 → `scrollLeft [0,0]` 12회 모두 그대로. `deltaMode=1, deltaY=3` 5회 → `[0,0]`. 단일 큰 델타 400만 521로 이동.
- **수정**: `<style id="phase5e-style">`(`src/index.html:526`)에서 `#pickScreen .tile-row{scroll-snap-type:none}`로 피커 두 줄의 CSS 스냅을 끄고, JS가 직접 스냅·동기화한다(`src/index.html:2259–2407`).
  - 휠: `deltaMode` 보정(줄=×32, 페이지=×화면 폭), `Ctrl+휠`(핀치 줌)은 브라우저에 양보. 작은 델타도 누적해 그대로 이동하고 **휠은 멈춘 자리에 그대로 둔다**(한 칸=100px도 바로 반응, 스냅백 없음).
  - 드래그·터치 스와이프·좌우 화살표만 가장 가까운 카드 시작 위치로 스냅(`pickSnapTargetAt`, `scroll-padding-left` 반영, `src/index.html:2319`). 화살표는 목표 위치를 먼저 카드 경계로 스냅한 뒤 부드럽게 이동.
  - 터치 스와이프는 기존처럼 브라우저 기본 가로 팬을 쓰고, 스크롤이 멈추면 160ms 뒤 JS 스냅.

### B. 두 줄 스크롤 동기화 — **절대값 동기 → 비율 동기**
- 1024×600에서 `pickRow1`(7장) `scrollWidth` 1,989 → `max 965`, `pickRow2`(6장) 1,729 → `max 705`. 기존 절대값 동기(`other.scrollLeft = row.scrollLeft`)에서는 `pickRow2`가 705에서 막혀 `pickRow1`의 7번째 카드(필요 `scrollLeft 965`)까지 도달할 수 없었고, 휠로 705를 넘기면 `pickRow2`의 scroll 이벤트가 `pickRow1`을 705로 되끌었다.
- **수정**: `syncPickFollower`(`src/index.html:2284`)가 주도한 줄의 진행 비율(`scrollLeft / max`)을 다른 줄의 최대 스크롤 폭에 곱해 옮긴다. 우리가 옮긴 줄의 에코 scroll 이벤트는 `pickEchoRow/pickEchoX`로 구분해 무시. 어느 줄을 드래그·스와이프해도 두 줄이 함께 끝까지 도달한다.

### C. 달팽이 소용돌이 선 굵기 보정
- `SNAIL.details`의 `<g transform="translate(28.56 70.68) scale(0.82)">` 안 `stroke-width="9"`/`"8"`이 실제로는 `7.38`/`6.56`로 18% 얇게 렌더됐다.
- **수정**(`src/index.html:1383–1384`): `stroke-width="11"` / `"9.8"`로 보정(0.82 곱한 유효 굵기 `9.02` / `8.04`). `vector-effect="non-scaling-stroke"`는 쓰지 않았다 — 메인 SVG가 `viewBox 768`을 화면에 맞춰 축소(1024×600에서 `ctmScale 0.641`, 780×360에서 `0.382`)하므로 다른 획(굵기 5~7)과 달리 화면 px 고정 9px이 되어 훨씬 두꺼워진다.
- 유효 굵기(1024×600, CSS px): 소용돌이 `7.05` / `6.28`(수정 전 `4.73` / `4.21`). 안쪽 껍데기 타원(rx94·ry90) 대비 소용돌이 최외곽 정규반경 0.819 → 타원 경계까지 약 12 world unit 여유, 껍데기 밖으로 넘치지 않음.

## 4. 검증 결과 (Playwright 헤드리스 Chromium)

### 4-1. 자유 색칠하기(`free`, 7+6장) 휠 — 실제 `mouse.wheel`
| 뷰포트 | 시작 | 휠 1칸(Δ100) 후 600ms | Δ100 ×14틱(70ms 간격) | 끝 상태 | 7번째 카드 완전 노출 | 두 줄 비율(r2/r1) |
|---|---|---|---|---|---|---|
| 1024×600 dpr1 | `[0,0]` | `[100,73]`(그대로 유지) | 100→200→…→900→`[965,705]` | `[965,705]` = max 965 | `lastRight 936.7 ≤ rowRight 1024` · `lastFullyVisible true` · `nextOff true` | 0.7306 = 기대 705/965 |
| 780×360 dpr2 | `[0,0]` | `[50,32]` | 50→…→400→`[423,267]` | `[423,267]` = max 423 | `lastRight 722.9 ≤ 780` · `lastFullyVisible true` · `nextOff true` | 0.6312 = 기대 267/423 |

- `deltaMode=1, deltaY=3` ×5: 1024 `[96,192,288,384,480]`, 780 `[96,192,288,384,423]` (수정 전 `[0,0,0,0,0]`).
- 가로 휠 `deltaX=120` 1회 후 500ms: 1024 `[120,88]`, 780 `[60,38]` (스냅백 없음).
- 휠 역방향 `Δ-100` ×6: 1024 `965→365`, 780 `423→123` (누적 정상).
- 화살표(`#pickNext`/`#pickPrev`, 850ms 대기): 1024 `0→[782,571]→[965,705]` · 역방향 `[261,191]→[0,0]`; 780 `0→[423,267]` · 역방향 `[0,0]`. 카드 경계에 정확히 스냅.
- 행2(`pickRow2`, 6장) 마우스 드래그 −1200px → `[965,705]`, `lastFullyVisible [true,true]` (7번째 카드 도달). 행1 −300px 드래그 → `[261,191]` 스냅.
- 카드 클릭(`fairy`) → `screen draw, mode free, pic fairy` 정상. 콘솔 오류 0.

### 4-2. 따라그리기(`trace`, 5+5장) 무잘림 회귀
| 뷰포트 | fit | 카드 수 | tile | `lastRight ≤ rowRight` | `lastFullyVisible` | nav | 오류 |
|---|---|---|---|---|---|---|---|
| 780×360 dpr2 | true | 5+5 | 147×156.4 | 769.7 ≤ 780 | `[true,true]` | 숨김 | 0 |
| 1024×600 dpr1 | true | 5+5 | 190.4×202.6 | 1008.4 ≤ 1024 | `[true,true]` | 숨김 | 0 |

- 뷰포트 스윕(`test_sweep.py`): 640×360, 780×360, 844×390, 915×412, 1024×600, 1024×768, 1280×800 모두 trace `fit=true`·양 줄 `lastFullyVisible=true`; free는 휠로 끝까지(`max 563/423/452/451/965/1492/1334`) 도달 후 양 줄 `lastFullyVisible=true`, `nextOff=true`, 오류 0.

### 4-3. 달팽이(`drawcolor`) 완성(stage2)
- 780×360 dpr2 추적 스킵 후 `stage2` 캡처: 소용돌이 유효 굵기 `9.02`/`8.04` world unit(화면 CSS px `4.20`/`3.74`, 수정 전 `2.82`/`2.50`). 콘솔 오류 0.
- 육안 확인(`dsnail_stage2.png`, `dsnail_shell_crop.png`): 소용돌이 굵어짐, 안쪽 노란 껍데기 안에 머물고 외곽/내곽 원 밖으로 삐져나온 부분 없음, 회색 잔류선 없음. 피날레(`dsnail_finale.png`)도 동일.

### 4-4. 터치(CDP `Input.dispatchTouchEvent`) — CSS 스냅 제거 후 회귀 확인
- 780×360 dpr2에서 `pickRow1` 375px 터치 드래그: 수정 전 `[423,267]` / 수정 후 `[423,267]` (동일하게 끝 도달).
- 짧은 터치 드래그 −120px: 전 `[156,156]` / 후 `[156,98]` (둘 다 카드1 경계 스냅, 후자는 비율 동기), −260px: 전 `[423,267]` / 후 `[313,198]`(카드2 경계).
- 참고: `Input.synthesizeScrollGesture`는 헤드리스에서 수정 전후 모두 0으로 실기 터치 스크롤 검증으로는 못 씀.

### 4-5. 기존 회귀 테스트(`/workspace/tmp-phase5d`)
- `test_regression.py`: `REGRESSION OK; errors: []`
- `test_hardening.py`: 오디오/BGM 정지·재개·리셋 정상, `errors: []`
- `test_active.py`: 활성 선택 링 스타일 정상, `errors: []`
- `test_pointer_draft.py`: 드래프트 v1/v2·포인터 가드 정상, `ERRORS: []`

## 5. 기기 확인

- 헤드리스 Chromium(`chromium_headless_shell-1260`, Playwright Python) — 데스크톱 1024×600(dpr1)·1280×800, 모바일 가로 에뮬레이션 780×360·640×360·844×390·915×412·1024×768(dpr2).
- 이번 라운드에서 **실제 안드로이드 폰·실제 마우스 휠 기기 확인은 하지 못했다**(원격 세션). 실기(데스크톱 브라우저 휠, 안드로이드 WebView 터치)는 사용자 확인이 필요하다.

## 6. 남은 위험·미확인

- 실제 데스크톱 브라우저의 휠 감도(트랙패드 관성 스크롤)는 헤드리스 `mouse.wheel`과 속도 특성이 달라 체감 확인 필요. 휠은 자유 스크롤이라 카드 중간에 멈출 수 있다(의도).
- 비율 동기 때문에 중간 스크롤 위치에서 두 줄의 카드 열이 수직으로 딱 맞지는 않는다(맨 앞·맨 끝에서는 양쪽 다 정렬). 7번째 카드 도달 보장을 우선한 선택.
- `vector-effect` 대신 `stroke-width` 보정을 택했으므로 다른 그림의 details 굵기 기준(scale 1)과 동일한 시각 굵기가 유지된다.
- 드래그·터치 스냅은 JS 스냅으로 바뀌어, 손을 뗀 뒤 가장 가까운 카드로 부드럽게 이동한다(기존 CSS proximity 스냅과 동일한 위치).
