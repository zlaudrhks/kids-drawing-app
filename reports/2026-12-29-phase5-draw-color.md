# 2026-12-29 · 피클 · Phase 5 그리기와 색칠하기 · HiDPI 선명 줌인 · 숫자 색칠 대폭 확장

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` (private) |
| 기준 브랜치 | `phase4-polish` `eff9999` (보존) |
| 작업 브랜치 | **`phase5-draw-color`** (`main`·`phase1-cat`·`phase2-landscape`·`phase3-polish`·`phase4-polish` 모두 보존) |
| 수정 파일 | `src/index.html` 3,223줄 → **3,962줄 · 257,205 B** · sha256 `d8aee7c7107397d0cb57091935dbece172f8152f83a5de71e27b9b28b8c0f7e7` |
| 동기화 | `android-capacitor/www/index.html` = 같은 내용(같은 sha256) |
| 단일 테스트 HTML | `/workspace/downloads/kids-drawing-app-phase5.html` (같은 sha256) |
| 스크린샷 | `/workspace/downloads/kids-drawing-app-phase5-screenshots/` 27장 |
| 측정 JSON·스크립트 | `/workspace/tmp/phase5/phase5_a.json` · `phase5_b.json` · `verify_a.py` · `verify_b.py` · `flicker_extra.py` |

사용자 지시 원문(2026-12-29 08:37 KST):
`"그리기와 색칠하기도 추가해줘 그리고 줌인 했을때 화질이 너무 떨어지는것같은데 보완이 되나? 숫자로 색칠하기는 처음에는 전체 모습을 보여줬다가 줌인해서 각 부분 색칠하는것으로 가고 색칠하는 부분이 너무 적어 늘려줘"`

참고 영상: `attachments/2026-12-29/1000049145-7cbb2216f7774d668772f0e4d9a30a46.mp4`(151초, 1280×590) → 프레임 시트 `tmp/bimiboo_vid3/sheet_1~4.jpg` 직접 열람. **UX 흐름만 참고**, 그림·문양·장면은 전부 새로 그린 오리지널 SVG. 외부 의존성·네트워크 호출 0.

---

## 2. ① 그리기와 색칠하기 (`drawcolor` 모드) — 3단계

### 2-1. 허브 타일 · 캐릭터 선택

- 허브 1행 맨 앞에 **`그리기와 색칠하기`** 타일 추가(`renderHub` `:1980` 부근). 미리보기는 새로 그린 **아기 공룡** SVG(파스텔 바탕색 `base` 사용), 배지 `tbadge.drawcolor`(연두 + 점선 위 연필 오리지널 SVG).
- 선택 화면 `openPick("drawcolor")`: 배경을 살구빛으로 바꾸고(`#pickScreen[data-mode="drawcolor"] .pick-bg`) 오리지널 캐릭터 3종 타일(파스텔 완성본 미리보기).
  1. **아기 공룡** `dino` — 7단계: 머리 → 목 → 몸통 → 앞다리 → 뒷다리 → 꼬리 → 무늬 4개(각각 별도 범위 11개) · 색칠 영역 11개 · 피날레 `dino`
  2. **우주 로켓** `drocket` — 7단계: 콧등 → 몸통 → 창문 → 왼 날개 → 오른 날개 → 가운데 날개 → 불꽃(바깥+안쪽) · 색칠 영역 16개 · 피날레 `rocket`
  3. **꽃밭 달팽이** `dsnail` — 7단계: 껍데기 바깥 → 껍데기 나선 → 몸통 → 머리 → 꽃 1·2·3(꽃잎+가운데) · 색칠 영역 13개 · 피날레 `snail`
- 데이터 위치: `src/index.html` Phase 5 데이터 블록(`DINO`·`ROCKET`·`SNAIL` → `DC_PICS`, `PICTURES`에 합류해 기존 `regionPaths`/`owned`/`smoothSteps` 파이프라인을 그대로 탐).
- 타일 썸네일은 `picThumbInner(pic,"base")`(바탕색), `RECENT` 저장/최근 타일(`quickTileHTML`)도 `drawcolor` 지원.

### 2-2. Stage 1 — 자동 줌인 + 무늬 붓 따라 그리기

- Phase 4의 **순차 추적 엔진을 그대로 공유**(`isTracing()`에 `drawcolor` 포함, `cursorIdx`·`TRACE_CURSOR_AHEAD=3`·`TRACE_RATIO=0.95`·2겹 고대비 점선 `#1C4FD8`+`#FF7A00`·주황 진행 구간·시작 배지·손가락 힌트).
- 캐릭터 외곽선은 **자식이 따라 그린 선이 곧 외곽선**이 된다(참고 영상과 같은 원리): Stage 1·2 모두 `lineSvg`에는 얼굴·디테일만(`dcDetailsMarkup`), 바탕 실루엣(파스텔)은 맨 아래 `checkCanvas`에 `paintDcBase(pic)`로 채움 → 점선 가이드(`guideCanvas`)와 무늬 붓 흔적(`traceCanvas`)이 또렷하게 보임.
- 오른쪽 **컴팩트 무늬 붓 트레이** `#dcBrushTray`(6개 젤리 버튼, 글자 0개·`aria-label`만):
  | 번호 | 이름 | 흔적 |
  |---|---|---|
  | 0 | 초코 붓 | `#3A2A22` 실선 |
  | 1 | 반짝이 붓 | 짙은 보라 실선 + 흰/노랑 4각 반짝이 스탬프 |
  | 2 | 하트 붓 | 분홍 실선 + 하트 스탬프(진분홍/연분홍 교차·흰 테두리) |
  | 3 | 별 붓 | 노랑 실선 + 5각 별 스탬프(주황/노랑 교차) |
  | 4 | 방울 붓 | 하늘 실선 + 파란 링 방울 스탬프 |
  | 5 | 무지개 붓 | 3색 띠(hsl 회전) + 흰 반짝이 점 |
- 점별로 선택한 붓 번호를 `S.coveredStyle[step][i]`에 기록(`advanceCursorTo`) → 구간·단계를 넘어가도 이전 부분의 무늬가 그대로 유지. 빈틈 자동 마무리(`fillPartGaps`)도 현재 붓으로 스타일 런(`styleRunsDraw`)을 다시 그려 일관됨.
- 카메라: `updateCameraTarget()`에서 `drawcolor`만 여백 계수 `0.70`(기존 0.9) → 가장자리 UI(붓 트레이·건너뛰기·뒤로)와 겹치지 않게 조금 더 여유 있게 확대(실측 첫 단계 3.95×, 로켓 3.55×, 달팽이 1.70×).
- **`#tracePips`에 `pointer-events:none`** 추가 — 상단 별 진행도가 캔버스 터치를 가로채던 문제 방지(다음 단계 시작점이 상단 중앙에 올 때 추적이 막히던 버그 수정).
- 상단 별 진행도는 `steps` 수만큼(7개), 건너뛰기(⏩) 버튼 유지(요정·기존과 동일하게 부모 편의용).

### 2-3. Stage 2 — 전체 보기로 줌아웃 + 영역 클립 자유 색칠

- 마지막 부분을 95% 이상 칠하면 `finishTrace()`의 `drawcolor` 분기: **추적한 무늬 선을 지우지 않고 그대로 두며** 카메라를 `(384,384,1)`로 부드럽게 줌아웃, `S.tool="crayon"`·무지개색, 축하 폭죽·꽃가루·`sfxWin`.
- 그때부터 좌하단 되돌리기/휴지통(`.left-pills`) + 우상단 접힘형 도구·색상(`.top-right`) + **초록 3D 젤리 완성(▶) 버튼**(`#drawScreen.mode-drawcolor #btnDone`, 초록 라디얼 그라데이션 + 초록 펄스 `donePulseGreen`, `▶` 아이콘 표시·별 아이콘 숨김)이 열림.
- 도구 패널 `TOOL_DEFS`에 **무늬(pattern)**·**지우개(eraser)** 추가 → 6도구(크레파스·마커·반짝이·무늬·지우개·콕 채우기) + Phase 4 두께 3단계(0.6×·1×·1.6×) 그대로.
  - 무늬 롤러: 기둥 위에 하트·별·동그라미가 번갈아 찍히는 스탬프(`drawPatStamp`), 색상/무지개 연동.
  - 지우개: `destination-out`으로 지우고(구역 클립 없이 어디든), dirty-rect 블릿이 뚫린 투명 픽셀을 그대로 반영하도록 `flushDirty()`에서 dirty 영역만 `clearRect` 후 복사하도록 보완.
- 색칠은 기존 `free`와 같은 **영역 클립**(`hitRegion`→`beginClip(owned[region])`), 크레파스 질감·마찰음·되돌리기(최대 6)·휴지통 확인 모달 그대로.
- 그리기와 색칠하기의 영역 우선순위는 `regions` 배열 순서(앞 = 위)이며 `paintDcBase`/`hitRegion`이 같은 순서를 씀(겹침: 머리>무늬>다리>꼬리>배>목>몸통 등).

### 2-4. Stage 3 — 테마 애니메이션 피날레

- 완성(▶) → `completeDrawColor()`: `#dcFinale` 전체 화면 씬(`role=dialog`) 등장.
  - 배경 `#dcFinaleBg`: 캐릭터별 오리지널 SVG 장면 — **공룡**: 노을 하늘·해·화산·능선·야자수(흔들림 `dc-sway`)·반짝이(`dc-tw`); **로켓**: 별밤 우주·성운·별 16개 반짝임·행성(링)·달·구름(둥둥 `dc-float`); **달팽이**: 맑은 하늘·해·구름·언덕·꽃 6송이(흔들림)·반짝이.
  - 캐릭터 `#dcFinaleArtInner`: `checkCanvas`(바탕 실루엣)+`paintBuf`(자식이 칠한 색) 스냅샷(1536×1536) + `traceCanvas`(무늬 붓 외곽선) 스냅샷 + `#dcFinaleSvg`(얼굴·디테일) 3층. **`dcBounce`**(통통 흔들기) + **`dcBlink`**(`#eyesOpen` 눈 깜빡임) + 반짝이. `prefers-reduced-motion`이면 정지.
  - 버튼: 왼쪽 아래 노란 홈(처음으로), 오른쪽 아래 보라 ↻(다시 하기 — 같은 캐릭터를 Stage 1부터 재시작, `clearDraft`).
  - `markDone`·`saveGallery`(갤러리 저장)·중간 저장. `hideDcFinale()`가 다른 그림 열기/뒤로 가기에서 정리.

### 2-5. 원본성·버그 수정 메모

- `excl`(evenodd 제외) 의미 정리: 제외 영역이 **대상 영역 안에 완전히 들어 있을 때만** `excl`을 쓰도록 데이터 수정(부분 겹침은 우선순위 순서로 처리). `__kd.exclAudit()`로 전수 검사 **0건**.
- 숫자 데이터·캐릭터 데이터 모두 `__kd.exclAudit()` 통과. `paintDcBase`/`hitRegion`/썸네일은 겹침 우선순위(역순 그리기)로 깔끔한 실루엣.
- 디버그 훅 `__kd`에 `dcFinale`·`dcBrushShown`·`dcBrushCount`·`dcBrushActive`·`traceStyle`·`numIntro`·`canvasW`·`dcInfo()`·`numInfo()`·`dcScenes()`·`exclAudit()` 추가(모두 읽기 전용).

---

## 3. ② 줌인 화질 보정 — HiDPI 선명 렌더링

- 원인: 기존 `SIZE=768` 캔버스(paint/trace/guide/fx/check/paintBuf)를 768×768 내부 해상도로 두고 카메라 CSS 확대(최대 5.5×)를 걸어, 안드로이드 DPR 2.5~3 화면에서 크게 뭉개짐.
- 수정:
  - **`const BUF_SCALE = 2, BUF_PX = SIZE*BUF_SCALE`**(1536) 도입. **논리 좌표계는 `SIZE=768` 그대로** → 모든 레벨 좌표·마스크·히트테스트·가이드·트레이스 엔진 100% 호환.
  - 5개 레이어 캔버스 + 오프스크린 `paintBuf` 내부 해상도 **1536×1536**, 각 컨텍스트 `setTransform(BUF_SCALE,0,0,BUF_SCALE,0,0)` → 코드의 모든 좌표·`clearRect`·선 굵기·그라데이션이 논리 단위로 동일하게 동작(이중 스케일 없음).
  - `flushDirty()`: 원본(paintBuf) 사각형만 ×`BUF_SCALE`, 대상은 논리 좌표로 `drawImage`(dirty 영역 `clearRect` 후 복사 — 지우개 반영). `blitAll()`·`pushUndo()`·`doUndo()`·`restoreDraftFor()` 이미지 복원은 원본/대상 픽셀 수를 명시해 이중 스케일 제거.
  - CSS: `#camera.zooming{will-change:auto}`(기존 `will-change:transform`이 확대 중 레이어를 1× 비트맵으로 고정 → 제거), `#lineSvg,.thumb-svg,#dcFinaleSvg{shape-rendering:geometricPrecision}`, `lineSvg` 속성에도 `shape-rendering="geometricPrecision"`.
- 측정(844×390, DPR 3, 스테이지 CSS 384.5px):
  - `paintC.width === 1536`, `paintBuf.width === 1536`, trace/guide/fx/check 모두 **1536**.
  - 내부 픽셀 밀도 **3.99 px / CSS px**(DPR 3 초과 → 1× 확대에서도 다운샘플 선명, 2× 구역 확대에서도 2.0 px/CSS px).
  - 2.25× 확대 추적 상태에서 무늬 붓 획 가장자리 알파 전이 **2 device px(=1 논리 px)** — 업스케일 블러 없음.
  - 확대 중 `#camera` `will-change` = `auto`, `lineSvg` `shape-rendering` = `geometricprecision`.
- Phase 2 안티플리커 구조 유지: `pointermove` 중 전체 `clearRect` **0회**, `#camera` style/class 변경 **0회**(1812회 pointermove 크레파스 획 측정).

---

## 4. ③ 숫자로 색칠하기 — 전체 보기 인트로 → 줌인

- `openNumber()` 재작성: 열면 **전체 그림 `(384,384,1.0)`**을 먼저 보여 줌(카메라 즉시 스냅, 칩 트레이 숨김·체커보드 없음·번호 라벨 전체 보임).
- `NUM_INTRO_MS = 1400` — 1.4초 뒤 `endNumIntro()`가 `gotoQuadrant(0,…,true)`로 **좌상 구역(2.0×)으로 부드럽게 줌인**하며 첫 번호 체커보드 시작(카메라 기존 0.12/frame 보간).
- **인트로 중 캔버스 탭 → `endNumIntro()` 즉시 실행**(오탭 색칠 없음: `numberDown` 대신 스킵만). 줌·패닝 중(`numBusy`) 터치는 기존대로 무시.
- 중간 저장본이 있으면 인트로 없이 저장 구역으로 바로 복원. ↻ 다시 하기·새로 열기 모두 인트로부터 다시.
- 측정(nfish, 844×390): **t=0.18초 cam.s = 1.000, numIntro=true, 칩 트레이 숨김** → **t=2.08초 cam=(192,192,2.000), quadIdx 0, 칩 `["1:active","2","3","6"]`**. ↻ 직후 220ms 인트로 재시작 → 중앙 탭 120ms 뒤 `numIntro=false`, `numDoneQ` 4구역 모두 빈 값, **paint 픽셀 0**(오탭 없음) → 1.2초 뒤 `cam=(192,192,2)`·`activeNum 1`. 915×412에서도 `introS=1.0` → `(192,192,2)`.

---

## 5. ④ 숫자로 색칠하기 — 색칠 영역 대폭 확장

| 그림 | 영역 수(기존→Phase 5) | 색 번호 | 구역별 번호 칩 (좌상→우상→우하→좌하) | 라벨 |
|---|---|---|---|---|
| `nfish` 물고기 | 8 → **16** | 3 → **6** | `[1,2,3,6]` · `[2,3,5]` · `[1,4,5]` · `[1,4,6]` | 16 |
| `nrocket` 로켓 | 8 → **16** | 3 → **6** | `[1,2,4,5]` · `[1,2,4,5]` · `[3,4,5,6]` · `[2,3,4,6]` | 16 |
| `nbutterfly` 나비 | 10 → **21** | 4 → **7** | `[1,2,3,7]` · `[1,2,4,7]` · `[4,5,6,7]` · `[3,5,7]` | 21 |

- `nfish`: 머리·볼터치·가슴지느러미·방울 4개·등지느러미·꼬리지느러미·윗몸통/가운데 줄무늬/아랫몸통·배지느러미·해초·산호·불가사리.
- `nrocket`: 창 유리·창 테두리·가운데 날개·바깥/안쪽 불꽃·왼/오른 날개·별 3개·행성·달·구름·콧등·윗몸통·아랫몸통.
- `nbutterfly`: 날개 무늬 6개·꽃 4송이(꽃잎+가운데=8영역)·머리·가슴·배·왼/오른 위 날개·왼/오른 아래 날개.
- 구역별 칩 **3~4개**(전 구역 2~4 조건 충족). 각 구역은 번호마다 화면에 보이는 표본으로 72% 자동 채움(기존 로직 그대로), 체커보드 원형 확산·구역 완료 꽃가루/패닝·최종 줌아웃 + 병아리 마스코트 + 보라 ↻ 유지.
- 주요 보완: 꽃잎 라벨을 꽃잎 가장자리로 수동 배치(`label:[x,y]`), 물고기 줄무늬 경계를 y=384 선에 맞춰 구역 간 번호 누출 제거, 로켓 몸통 분할선을 y=384로 정리, 창 테두리·꽃잎 등 완전 포함 관계만 `excl` 유지.
- **nfish 4구역 완주 검증**: quad0 `[1,2,3,6]` → quad1 `[2,3,5]` → quad2 `[1,4,5]` → quad3 `[1,4,6]` 각각 자동 채움·마킹 성공, 최종 `numDoneQ=[[1,2,3,6],[2,3,5],[1,4,5],[1,4,6]]`, `numAllDone=true`, cam `(384,384,1)`, `mascotShown=true`, `numReplayShown=true`, `winOverlay=false`, 구역 꽃가루 18개, 갤러리 1장. `nrocket`·`nbutterfly`는 인트로·구역 칩·첫 번호 자동 채움까지 확인.

---

## 6. 회귀 검증 · 불변 조건 (Playwright, 844×390 DPR 3 / 915×412 DPR 2.5)

| 항목 | 측정값 | 판정 |
|---|---|---|
| 콘솔 오류 | 844×390 **0건** · 915×412 **0건** | ✅ |
| 캔버스 해상도 | paint/buf/trace/guide/fx/check 전부 **1536×1536** (`BUF_SCALE 2`) | ✅ |
| 확대 선명도 | 무늬 붓 획 가장자리 알파 전이 **2 device px**, `#camera` will-change `auto` | ✅ |
| 크레파스 깜빡임(자유 색칠 요정, pointermove **1,812회**) | 전체 `clearRect(≥700²)` **0회** · `#camera` 변경 **0회** · dirty-rect 소형 clear 3,629회 · `scratchOn` 유지 | ✅ |
| 그리기와 색칠 Stage 1(공룡) | 첫 단계 확대 **3.95×**, 하트 붓으로 머리 완주(`stepDone[0]=true`, style 2), 별 붓으로 목 55% 진행(`marks[1]=[[3]]`), 추적 픽셀 2,797 | ✅ |
| Stage 1 → 2 전환 | 건너뛰기 9회로 나머지 마무리 → `allTraceDone=true`, cam `(384,384,1)`, 좌하단/우상단/완성 버튼 표시, 붓 트레이 숨김, 완성 버튼 초록(`rgb(244,255,208)→rgb(94,..)`)+▶ 표시·별 숨김, 무늬 기록 `[[2]],[[3,4]],[[4]]×5,[[4]]×4` | ✅ |
| Stage 2 도구 | 도구 6종(`crayon,marker,glitter,pattern,eraser,fill`) + 두께 3단계, 패널 156×197(뷰포트 안) | ✅ |
| Stage 2 색칠·도구 | 빨강 크레파스 몸통 107점 획 → 픽셀 14,143(깜빡임 0회), 무늬 롤러 → 17,113(+2,970), 지우개 → 14,240(−2,873), 되돌리기 동작, 두께 1.6 선택 후 노란 획 → 17,790, 추적선 12,794 | ✅ |
| Stage 3 피날레(공룡/로켓/달팽이) | `dcFinale` 표시, 배경 노드 33/38/75개, 디테일 패스 8/6/7개, `dcBounce`·`dcBlink` 애니메이션, 반짝이 4+, 버튼 `btnDcHome`·`btnDcReplay`, 갤러리 1장, `done=["dino"]`, 스냅샷 1536×1536 | ✅ |
| 중간 저장 복원(그리기와 색칠) | Stage 1 부분(하트, 머리 완료): 새로고침 후 최근 타일로 복원 → `tracing=true`, `stepIdx=1`, `stepDone[0]=true`, `traceStyle=2`, 활성 붓 2, 추적 픽셀 566, cam 2.25×. Stage 2: `allTraceDone=true`, cam 1.0, 픽셀 18,546·추적 10,336 복원 | ✅ |
| 915×412 그리기와 색칠 | 붓 트레이 뷰포트 안(45×245, right 907.6 ≤ 915), 문서 넘침 0 | ✅ |
| 회귀: 따라 그리기(고양이) | 중간 50번 탭 0점 · 끝 90% 탭 0점 · 끝점 탭 1점(시작점) · 순차 90% → coverage 0.90·미통과 · 95%(96번째 점)에서 `stepIdx 1` 통과 · 건너뛰기로 완주 → `allTraceDone`, traceCanvas 비움(0), 도구 크레파스, 완성 버튼 표시 | ✅ |
| 회귀: 두께 3단계 | 0.6→**36.0** · 1.0→**61.0** · 1.6→**97.0** 논리 px, 마찰음 `scratchOn` 유지 | ✅ |
| 숫자 인트로/탭 스킵 | 0.18초 `s=1.000` → 2.08초 `(192,192,2)` · 탭 스킵 시 오탭 0 | ✅ |
| 숫자 nfish 4구역 완주 | §5 표 참조 · 모든 구역 자동 채움·마킹, 최종 마스코트·↻·줌아웃 | ✅ |
| `exclAudit()` | NUM_PICS·DC_PICS 부분 겹침 제외 **0건** | ✅ |
| 레이아웃 | 844×390·915×412 문서 넘침 0, 세로 회전 안내 유지 | ✅ |

### 스크린샷 (`/workspace/downloads/kids-drawing-app-phase5-screenshots/`)

1. `phase5-01-hub-drawcolor-tile.png` — 허브: `그리기와 색칠하기` 타일(아기 공룡 미리보기) + 기존 모드
2. `phase5-02-drawcolor-picker.png` — 그리기와 색칠하기 캐릭터 3종(아기 공룡·우주 로켓·꽃밭 달팽이)
3. `phase5-03-dc-dino-stage1-pattern-trace.png` — **Stage 1 확대 무늬 붓 추적**(하트 머리 완료 + 별 목 진행 중 + 파랑 점선 가이드·주황 커서·오른쪽 붓 트레이)
4. `phase5-04-dc-dino-stage2-zoomed-out.png` — Stage 2 전체 보기 줌아웃 직후(우하단 초록 ▶·좌하단 되돌리기/휴지통·우상단 도구/색상)
5. `phase5-05-dc-dino-stage2-toolpanel.png` — 도구 패널(6도구 + 두께 3단계)
5b. `phase5-05b-dc-dino-stage2-colorpanel.png` — 색상 패널
6. `phase5-06-dc-dino-stage2-colored.png` — 몸통 빨강 크레파스·배 노랑 굵게·무늬 롤러 등으로 색칠한 모습
7. `phase5-07-dc-dino-finale.png` — **Stage 3 피날레(공룡)** 노을 하늘·야자수 장면 속 흔들·깜빡임
8. `phase5-08-dc-dino-restored-stage2.png` — 새로고침 후 Stage 2 중간 저장 복원
9. `phase5-09-dc-snail-stage2.png` — 달팽이 Stage 2(무지개 외곽선)
10. `phase5-10-dc-rocket-finale.png` · `phase5-10-dc-snail-finale.png` — 로켓(우주)·달팽이(정원) 피날레
11. `phase5-11-dc-dino-915x412.png` — 915×412 그리기와 색칠 Stage 1
12. `phase5-12-number-pick.png` — 숫자로 색칠하기 선택(확장된 물고기·로켓·나비)
13. `phase5-13-number-fish-intro-fullview.png` — **숫자 색칠 인트로: 전체 그림 1.0×**(t≈0.18초)
14. `phase5-14-number-fish-quad0.png` — 구역 0(좌상) 2.0× + 칩 `[1,2,3,6]`
15. `phase5-15-number-fish-quad1.png` · `16`(quad2) · `17`(quad3) — 구역 1~3 패닝 후
16. `phase5-18-number-fish-final-mascot-replay.png` — 물고기 완성: 전체 줌아웃 + 병아리 마스코트 + 보라 ↻ + 꽃가루
17. `phase5-19-number-rocket-quad0.png` · `phase5-20-number-butterfly-quad0.png` — 로켓·나비 구역 0(확장 영역)
18. `phase5-21-trace-cat-sequential.png` — 회귀: 고양이 순차 추적
19. `phase5-22-thick-1.6-fairy.png` — 회귀: 두께 1.6× 크레파스(HiDPI)
20. `phase5-23-dc-dino-stage1-restored.png` — Stage 1 부분 저장 복원(하트 머리 유지)
21. `phase5-24-number-915x412-quad0.png` — 915×412 숫자 색칠 구역 0
22. `phase5-25-number-intro-tap-skip.png` — ↻ 후 인트로 → 탭 스킵 → 구역 0(오탭 없음)

---

## 7. 남은 위험 · 미확인 / 다음 액션

1. **안드로이드 실기 확인 대기** — 1536×1536 캔버스 6장(약 56MB 메모리) + SVG·캔버스 혼합 레이어가 S24+ WebView에서 60fps 유지되는지, 붓 트레이 6버튼(33~44px) 터치 크기, `dcBounce`/`dcBlink` CSS 애니메이션 성능, 실제 손가락으로 무늬 붓 따라 그리기 체감.
2. **그리기와 색칠 Stage 1 카메라 여백 0.70** — 가장자리 UI 겹침을 줄이려고 기존 0.9보다 조금 더 멀리 잡았다(확대 배율 약 22% 낮아짐). 실기에서 더 큰 확대를 원하면 0.78 정도로 올릴 수 있음(붓 트레이·스킵 버튼과 겹칠 위험 증가).
3. **무늬 붓 6종 스탬프 밀도** — 짧은 범위를 여러 번 오갈 때 스탬프가 겹쳐 밀집될 수 있음(테스트의 짧은 지그재그에서 확인). 실기 반응 후 간격(`w*1.3~1.8`)·크기 조정 여지.
4. **숫자 물고기 좌상 구역 구성** — 물고기 머리 라벨(`1`)은 자동 배치상 좌하 구역에 있어, 좌상 구역(2.0×)에서는 체커보드와 칩이 활성 번호를 안내한다(Phase 4와 동일한 방식). 거슬리면 물고기 구도를 위로 40~50px 올리는 조정 가능.
5. **색칠 영역 클립의 우선순위 겹침** — DC 캐릭터는 겹치는 영역(목-몸통 등)을 우선순위로 처리하므로, 낮은 우선순위 영역을 칠할 때 높은 우선순위 영역 아래 겹친 부분까지 칠해질 수 있음(나중에 위 영역을 칠하면 덮임). 실기에서 눈에 띄면 영역별 inset 클립으로 보완 가능.
6. **Phase 3 APK 빌드 대기 그대로** — `.github/workflows/build-android-apk.yml`은 GitHub App `workflows` 권한 제한으로 로컬 보관(인덱스 제외). 워크플로의 트리거 브랜치(`phase3-polish`)도 Phase 5 반영 시 조정 필요.
7. **기존 `docs/BIMIBOO-SPEC.md` 미갱신** — 151초 3차 녹화(그리기와 색칠하기) 분석은 이 보고서 §2로 대체.
