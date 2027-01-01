# Phase 9 — 한글 ㄱ~ㅎ · 영어 A~Z 학습 + 유아용 버튼·색상 확대

- **대상**: 브랜치 `phase5-draw-color`, 기준 커밋 `a6ea475`(Phase 8 배포 기록), 수정 파일 `src/index.html` · `index.html`(루트, 바이트 동일)
- **요청**: `"아 한글 영어도 바로 작업해줘 그리고 붓스타일, 색상 선택 등 사이즈를 좀 키워줘 너무 작아서 아이가 보기 어려운 부분이 있어 다 조치하고 업데이트 해줘"`
- **결과 파일**: `src/index.html` = `index.html` = `/workspace/downloads/kids-drawing-app-phase9.html` (**1,271,665 bytes, 5,907줄** · 이전 1,085,829 bytes / 5,677줄, +185,836 bytes)
- **SHA-256**: `862e4bc6338b7b6eb8c18da2493b0faf51c8e1c597cc82c9d088b588caf5c5fc`
- **합격 기준**: ① 부드러운 터치감 ② 점선 따라 그리기 쉬움 ③ 색칠 안 삐져나감 — Phase 9는 새 학습 글자 40종이 ②(좁은 허용 폭 순차 따라쓰기)를 그대로 통과하는지, 확대한 버튼이 ①(큰 터치 영역·겹침 0)을 해치지 않는지 확인하는 작업

---

## 1. 한글 자음 ㄱ~ㅎ 14자 (`src/index.html:4851` `LEARN_KO_DEFS`)

- 탭 `한글`(`data-tab="ko"`)이 `준비 중` 배지·안내 패널 없이 **정식 활성화**됐습니다(`:979` 탭 마크업, `learn-soon-panel` 제거).
- **표준 필순**(교육부 초등 국어 필순 기준, `LEARN_KO_DEFS` 주석 `:4840~4846`): ㄱ1 ㄴ1 ㄷ2 ㄹ3 ㅁ3 ㅂ4 ㅅ2 ㅇ1 ㅈ2 ㅊ3 ㅋ2 ㅌ3 ㅍ4 ㅎ3 — 합계 34획.
  - ㄷ은 ① 위 가로획 → ② 왼쪽을 내려 꺾어 오른쪽(ㄴ 모양), ㅌ도 ① 위 ② 가운데 ③ ㄴ 모양.
  - ㅈ은 2획(① 가로획에서 떼지 않고 왼쪽 아래로 꺾어 내리는 획 ② 오른쪽 아래로 내리는 획), ㅊ은 3획(① 위 꼭지 ②③ ㅈ과 같은 차례) — 요청서의 획수와 일치하며 국어 필순 자료(교육부 기준 획순표·ELIO EDU)로 확인했습니다.
  - ㅇ은 위 중앙에서 시작해 **시계 반대 방향** 한 바퀴 — `learnOvalPathCCW`(`:4847`) 신규.
- **획 데이터**: viewBox `0 0 100 100`, 둥근 비율의 `M/L/C` 패스(예: ㄱ `M 24 20 L 78 20 L 71 84`, ㅇ `learnOvalPathCCW(50,50,27,33)`). 기존 `learnBuildDense`가 높이 53·가로 최대 62 단위로 정규화하므로 숫자 1~10과 같은 크기·굵기(7단위≈43px)로 표시됩니다.
- **음성 14개**: `downloads/learn-audio-ko/ko-*.mp3`(42,904B)를 `LEARN_AUDIO_B64`에 `ko-g`…`ko-h` 키로 base64 내장(57,224자). 각 글자 진입·완성·`기역 🔊` 칩에서 재생되고, 시작 키가 `ko-g`처럼 단일 키입니다.
- **왼쪽 읽기 카드**: 큰 글자 `ㄱ` + 칩 `기역 🔊` 하나만 표시(숫자의 2칩 `하나/일`과 달리 `learnReadBtn`을 숨김, `:5379~5386`). 카드 테마는 민트(`learn-read[data-tab="ko"]`).
- **완료 기록**: `kd_learn_v1`에 `"ko:g": true` … `"ko:h": true` 저장. 마지막 글자 `ㅎ` 다음 `다음 →`은 한글 피커로 복귀하며 완성한 14개 카드에 별이 표시됩니다.

## 2. 영어 대문자 A~Z 26자 (`src/index.html:4867` `LEARN_EN_DEFS`)

- 탭 `영어`(`data-tab="en"`) 활성화. 카드 글자 아래에는 한글 이름을 병기합니다(예: `A` / `에이`, `W` / `더블유`, `Z` / `제트`).
- **표준 필순**: A3 B3 C1 D2 E4 F3 G2 H3 I1 J1 K3 L1 M4 N3 O1 P2 Q2 R3 S1 T2 U1 V1 W4 X2 Y3 Z1 — 합계 57획. O·Q의 동그라미는 시계 반대 방향(`learnOvalPathCCW`).
  - I는 한 글자 I를 획 하나(세로획)로, Q는 O 뒤 꼬리 획, J는 아래로 내려 왼쪽으로 고리, G는 C 곡선 뒤 안쪽 가로획, Y는 왼쪽 빗금·오른쪽 빗금·세로획 3획으로 구성했습니다.
- **음성 26개**: `downloads/learn-audio-en/en-*.mp3`(82,096B)를 `en-a`…`en-z` 키로 base64 내장(109,496자).
- **왼쪽 읽기 카드**: 큰 글자 `A` + 칩 `A 🔊` 하나(요청 양식). 카드 테마는 라벤더/핑크(`learn-read[data-tab="en"]`), 완료 기록은 `"en:a": true` … `"en:z": true`. 마지막 `Z` 다음 `다음 →`은 영어 피커 복귀.

## 3. 학습 피커 — 탭별 카테고리 컬러 + 최적 그리드 자동 선택 (`:5160` `learnPickCandidates`, `:5189` `layoutLearnPick`)

| 탭 | 카테고리 컬러 | 1024×768 (iPad 가로) | 780×360 (폰 가로) |
|---|---|---|---|
| 숫자 1~10 | 따뜻한 노랑(탭·배경) / 카드 크림 | **5×2** · 카드 186.4×246.0px | **5×2** · 카드 138.1×143.7px |
| 한글 ㄱ~ㅎ | 민트·초록(탭·배경·카드 `#F4FFF9→#D2F7E6`) | **5×3** · 카드 186.4×206.0px | **7×2** · 카드 102.1×134.8px |
| 영어 A~Z | 라벤더·핑크(탭 `#FBF3FF→#D3B4FF`·배경 `#D9C6FF→#C6A8FF`·카드 `#FAF5FF→#EADBFF`) | **7×4** · 카드 129.2×151.0px | **9×3** · 카드 77.6×93.1px |

- `layoutLearnPick`이 탭별 후보 배치(한글 5×3·7×2, 영어 7×4·9×3) 중 **카드 면적이 가장 큰 배치**를 계산해 `--cols/--rows/--card-w/--card-h`를 설정하고, 글자 크기(`--card-font = w×0.5`)·읽기 라벨(`--card-read`)도 카드 폭에 비례해 키웁니다. 그래서 iPad에서는 넓은 카드(한글 5×3), 폰 가로에서는 7×2·9×3으로 한 화면에 무스크롤로 들어갑니다.
- 카드 색: 한글은 민트/초록 7색, 영어는 라벤더/핑크 7색 순환(`LEARN_KO_COLORS`·`LEARN_EN_COLORS`), 숫자는 기존 항목별 색 유지. 탭 배경 `#learnPickScreen[data-tab]`도 카테고리 색으로 바뀝니다(`:725~731`).
- **무스크롤 실측**(`learnPickInfo()`): 두 해상도·세 탭 모두 `scrollHeight == clientHeight`, `scrollWidth == clientWidth`, 화면 밖 카드 0, 탭 3개(`준비 중` 배지 0개) 모두 뷰포트 안.

## 4. 기존 학습 엔진 100% 재사용

- `LEARN_SETS = { num, ko, en }`·`LEARN_ALL_DEFS`(50자, `:4895`)로 묶어 `learnBuildDense`, `learnLoadDone`, `openLearnNumber`, `renderLearnAll`, 포인터 엔진(`onLearnDown/Move/Up`)은 **변경 없이** 그대로 씁니다.
- 변경점은 탭/목록 전환(`setLearnTab` `:5224`, `openLearnNumber` `:5361`)·음성 키 선택(`learnVoiceOpenKeys` `:5125` — 숫자만 `[고유어, 한자어]` 체인, 한글·영어는 `[audioKey]`)·다음 버튼(`L.list` 기준)뿐입니다.
- 정확도 상수는 숫자와 동일: `LEARN_START_R 6`, `LEARN_MOVE_TOL 5.2`, `LEARN_COVER_R 1.8`, `LEARN_STEP_PTS 3`, `LEARN_AHEAD_PTS 4`, `LEARN_JUMP_MAX 24`, `LEARN_STROKE_RATIO 0.9`, 빨간 X 없음, `#learnNextRing` 반짝 안내.
- `DRAFT_V = 3` 무변, 숫자 음성 20개(`num-1..10`, `num-kor-1..10`)·`CHAR_AUDIO_B64` 16종·BGM 204이벤트 무변.

## 5. 붓 스타일 · 색상 선택 · 굵기 · 도구 버튼 확대 (`src/index.html:722` `<style id="phase9-style">`)

기존 Phase 1~7b 스타일은 건드리지 않고 **뒤에 덧붙인 `phase9-style`에서 덮어쓰는 방식**이라 회귀 위험을 최소화했습니다. 크기는 모두 `clamp(최소px, dvh, 최대px)`로 iPad(768px 높이)와 폰 가로(360px)에 맞춰 변합니다.

| 요소 | 이전 1024×768 | 이후 1024×768 | 변화 | 이전 780×360 | 이후 780×360 |
|---|---|---|---|---|---|
| 색상 스와치 `.swatch` | 57.6×57.6 | **76.7×76.7** | **+33.2%** | 35.7 | **45.9 (+28.5%)** |
| 붓 스타일 `.tool-opt` | 72.4×72.4 | **93.9×93.9** | **+29.7%** | 44.9 | **79.6 (+77%)** |
| 굵기 `.thick-btn` | 72.4×53.2 | **60.9×61.9** (최소변 53.2→60.9, +16%) | 3등분 정사각형 | 44.9×33.0 | **52.1×51.8 (+57% 높이)** |
| 무늬 붓 `.dc-brush` | 52×52 | **66×66** | **+26.9%** | 32 | **38 (+19%)** |
| 따라그리기 색 `.tcolor` | 40×40 | **56×56** | **+40%** | 24 | **38 (+58%)** |
| 도구·색상 열기 `.rt-btn` | 74×74 | **80×80** | +8.1% | 46 | **52 (+13%)** |
| 숫자 색 칩 `.chip` | 78.6×69.3(비활성)·87×77 선언 | 동일(유지) | 이미 큼 | 48.8×43 | 동일(유지) |

- 스와치/도구/굵기/트레이 간격도 함께 넓혔습니다(`#colorPanel gap 8.4→12.3px`, `#toolPanel gap 9.2px`, `.thick-row gap 7.7px`, `.tcolor gap 6.1px`). 활성 배율은 `.swatch 1.14`·`.thick-btn 1.08`로 낮춰 활성 버튼이 이웃을 덮지 않게 했습니다.
- 굵기 원 크기(`buildPanels` `:4492`): r `5.2/8.6/12.4` → **`4.4/8.8/13.4`**, 아이콘 62%→78% → 원 지름 비율 20%/40%/61%(이전 24%/39%/56%)로 3단계 차이가 뚜렷해졌습니다.
- 패널 위치: `.panel{right:calc(1.8dvh + var(--rt) + 1.7dvh)}`로 커진 `.rt-btn`(80px)에 맞춰 조정. 숫자 칩 트레이 `.chip`은 이미 87×77px(비활성 78.6px)로 기준(52~60px)을 크게 넘고 7색(나비) 세로 배치 여유가 없어 **유지**했습니다.
- **780×360 겹침 수정**: 색 트레이(`traceColorTray`)를 `top:57%`로 내려 좌상단 캐릭터 소리 버튼과 겹치지 않게 했고(`@media (max-height:430px)`), 무늬 붓 트레이는 `top:46%`로 올려 우하단 `>>` 건너뛰기 위에 두었습니다. 덕분에 이전에 있던 폰 가로 tcolor 이웃 겹침(기본 색×무지개 색 9.6px²)도 0이 됐습니다.

### 5.1 겹침·잘림·캔버스 가림 실측 (`/workspace/tmp-phase9/ui_measure.json`)

`getBoundingClientRect()`(활성 transform 포함) 기준으로 ① 화면 밖 잘림 ② 같은 그룹 이웃 겹침 ③ 컨테이너끼리·우상단 버튼·건너뛰기·캐릭터 소리 버튼과의 겹침 ④ 패널 밖으로 버튼 삐져나옴 ⑤ 패널 안 버튼의 컨테이너 이탈을 자동 검사했습니다.

| 화면 | 이전 문제 수 | 이후 문제 수 |
|---|---|---|
| 1024×768 자유 색칠(도구 패널) | 0 | **0** |
| 1024×768 자유 색칠(색상 패널, 활성 스와치 포함) | 0 | **0** |
| 1024×768 따라 그리기(무늬 붓 6 + 색 12) | 0 | **0** |
| 1024×768 그리기와 색칠하기(무늬 붓 6 + 색 12) | 0 | **0** |
| 1024×768 숫자로 색칠하기(칩) | 0 | **0** |
| 1024×768 자유 그리기(도구 5 + 굵기) | 0 | **0** |
| 780×360 자유 색칠(도구/색상)·따라 그리기·숫자 | 2 (tcolor 겹침) | **0** |

- 그림 영역(`#stageWrap`)과 패널의 겹침 면적 비율: 도구 패널 13.1%→14.0%, 색상 패널 9.5%→17.0%, 무늬 붓 트레이 0%→0%, 따라그리기 색 트레이 0.9%→3.8%, 숫자 칩 트레이 0%→0%(1024). 780×360: 도구 0.1%→9.0%, 색상 1.3%→9.6%, 트레이 0%. 패널은 선택 즉시 닫히므로 상시 가림이 아니며, 스테이지 자체의 위치·크기·잘림은 변하지 않았습니다(스테이지 뷰포트 안 100%).

## 6. 검증 (헤드리스 Chromium 125, 콘솔·페이지 오류 0)

스크립트 `/workspace/tmp-phase9/test_phase9.py`(부 `koen`·`num`·`p780`·`persist`·`reg`), 결과 JSON `phase9_koen.json`·`phase9_num.json`·`phase9_p780.json`·`phase9_persist.json`·`phase9_reg.json`, UI 실측 `measure_ui.py`→`ui_measure.json`. 1024×768·780×360 모두 `device_scale_factor 2, has_touch`.

### 6.1 한글 14자 — 전 글자 실제 선 위 드래그 완주
- 피커: 14자 5×3(1024) / 7×2(780), 무스크롤·잘림 0, 카드 `ㄱ 기역` … `ㅎ 히읗`, 배경 민트.
- 14자 **전부** `trace_precise`(획 시작점→중심선을 점마다 실제 마우스 이동)로 `completed true`, 모든 획 `strokeCoverage 1`:

| 글자 | 획(점) | 완주 | 글자 | 획(점) | 완주 |
|---|---|---|---|---|---|
| ㄱ | 1(124) | ✓ | ㅅ | 2(74,74) | ✓ |
| ㄴ | 1(122) | ✓ | ㅇ | 1(191) | ✓ |
| ㄷ | 2(57,123) | ✓ | ㅈ | 2(167,68) | ✓ |
| ㄹ | 3(88,57,92) | ✓ | ㅊ | 3(16,137,54) | ✓ |
| ㅁ | 3(67,117,51) | ✓ | ㅋ | 2(126,56) | ✓ |
| ㅂ | 4(67,67,53,53) | ✓ | ㅌ | 3(57,57,123) | ✓ |
| | | | ㅍ | 4(76,67,67,76) | ✓ |
| | | | ㅎ | 3(16,55,139) | ✓ |

- **선 밖 40px 차단**(`offset_drag`): ㄱ·ㄹ·ㅂ·ㅎ에서 시작점을 톡 누른 뒤 선과 평행하게 40px 밖으로 끝까지 드래그 → `completed false`, 커버리지는 시작점 `pointerdown`이 채운 2점뿐(ㄱ 0.016, ㄹ 0.023, ㅂ 0.030, ㅎ 0.125 — ㅎ의 첫 획은 짧은 꼭지 16점이라 2/16). 선 밖에서만 드래그(`start_on_line=False`)는 모두 **0.000**. 도중 `offTrack true`·`#learnNextRing.nudge true`(빨간 X 없음) 확인.
- **음성**: 14자 모두 진입 시 `startedKeys ["ko-g"]`…`["ko-h"]`, `lastKey ko-*`, 14개 mp3 모두 디코딩(`audioDecoded` 1→14). 완성 시 `voiceEvt complete`·`startedKeys ["ko-g"]`. 좌측 칩 `기역 🔊`(`aria-label "기역 듣기"`, 두 번째 칩 숨김).
- 완료 후 `kd_learn_v1`에 `ko:g`…`ko:h` 저장, `ㅎ` 완성 뒤 `다음 →` → `learnPick`·`tab ko`·14장 전부 별 표시.

### 6.2 영어 26자 — 전 글자 완주 + A·M·Z 선 밖 차단
- 피커: 26자 7×4(1024) / 9×3(780), 무스크롤·잘림 0, `A 에이` … `Z 제트`, 배경 라벤더.
- 26자 **전부** `completed true`, 획별 `strokeCoverage 1`(획 수: A3 B3 C1 D2 E4 F3 G2 H3 I1 J1 K3 L1 M4 N3 O1 P2 Q2 R3 S1 T2 U1 V1 W4 X2 Y3 Z1, 점 수 67~280).
- **선 밖 40px**: A 0.027, M 0.030, Z 0.010(모두 `pointerdown` 2점), 이후 전진 0·`completed false`·`nudge true`. 선 밖만 0.000.
- **음성**: A~Z 모두 `startedKeys ["en-a"]`…`["en-z"]`, 40개 mp3 디코딩(`audioDecoded` 15→40). 칩 `A 🔊`·`aria-label "알파벳 읽기"`.
- 완료 `kd_learn_v1`에 `en:a`…`en:z`, `Z` 다음 `다음 →` → 영어 피커 복귀·26장 별.

### 6.3 숫자 1~10 회귀
- 피커 5×2(1024 186.4×246.0 / 780 138.1×143.7) 무스크롤. 10자 모두 완주, 칩 2개(`하나`,`일`) 유지, 음성 `num-kor-*`→`num-*` 체인 유지(진입 시 첫 키 `num-kor-N` 시작, `lastKey num-N`; 1번은 대기 950ms에 `["num-kor-1","num-1"]` 두 키 모두 시작 확인). `10` 다음 → 숫자 피커 복귀·10장 별.

### 6.4 저장·복원
- 완료 기록에 `num:1`,`ko:g`,`ko:h`,`en:a`,`en:z`를 심고 새로고침 → `learnInfo.done`에 정확히 5개만 복원(알 수 없는 `bogus:1`은 무시), 각 탭 카드 별 표시(`koStars [ko:g, ko:h]`, `enStars [en:a, en:z]`, `numStars [num:1]`). `audioCount 60`, `audioB64Len 270,576`, `DRAFT_V 3`.

### 6.5 780×360 학습 화면
- 한글 탭 ㄱ 열기: 스테이지 349×349px(왼쪽 215.5·위 5.5, 뷰포트 안), 읽기 카드 `ㄱ`/`기역`(두 번째 칩 숨김), 완주 ✓. 영어 탭 A 열기·완주 ✓. 오류 0.

### 6.6 그리기 엔진 회귀 (1024×768)
- **허브**: 6타일 `drawcolor·trace·free·number·learn·sketch`, 잘림 0, `picCount 16 / numCount 3 / dcCount 3 / DRAFT_V 3`.
- **자유 색칠 고양이**: 영역 17/17 채움(채우기 전 모두 `alpha 0` → 번짐 0), 크레파스 클립: 안쪽 `[139,203,255,250]`·바깥 `(24,24)` `[0,0,0,0]`·상단 `(384,20)` `[0,0,0,0]`, 완성 → `winOverlay true`. **요정** 19/19 채움.
- **따라 그리기 고양이**: 첫 구간(321점) 드래그 → `stepDone [true,false,false]`, 건너뛰기로 `allTraceDone true`, 완성 → `winOverlay true`, `celebrating true`.
- **그리기와 색칠하기 공룡**: `steps 6 / regions 23`, 첫 구간(487점) 완주 → 6단계 모두 완료, `콕 채우기` 23/23, `▶` → `dcFinale true`.
- **숫자로 색칠하기 물고기**: 라벨 16개(활성 사분면 6개 표시), 칩 `1·2·3·6`.
- **자유 그리기**: 2획 → `undoLen 2`, `hasPic false`, 도구 5종·색 11종, 완성 → `winOverlay true`.
- **오디오 무변**: `CHAR_AUDIO_B64` 16키(`cat…butterfly`, `b64Len 183,456`), `bgmEvents 204`.

## 7. 스크린샷 (`/workspace/tmp-phase9/`)

- `learn_ko_picker_1024x768.png` · `learn_ko_trace_1024x768.png`(ㄱ 진입, `기역 🔊` 칩·민트 테마)
- `learn_en_picker_1024x768.png` · `learn_en_trace_1024x768.png`(A 진입, `A 🔊` 칩·라벤더/핑크 테마)
- `ui_enlarged_free_1024x768.png`(자유 색칠·색상 패널) · `ui_enlarged_free_tools_1024x768.png`(도구·굵기 패널)
- `ui_enlarged_drawcolor_1024x768.png` · `ui_enlarged_trace_1024x768.png` · `ui_enlarged_number_1024x768.png`
- `ui_enlarged_780x360.png`(자유 색칠·색상 패널) · `ui_enlarged_trace_780x360.png` · `ui_enlarged_free_tools_780x360.png`
- `learn_ko_picker_780x360.png` · `learn_en_picker_780x360.png`
- 전/후 비교: `compare_free_tools_1024x768.png`, `compare_free_color_1024x768.png`, `compare_trace_1024x768.png`, `compare_free_color_780x360.png` (`before/` 기준 커밋 a6ea475)
- 글자 50종 검수 시트: `sheet_ko.png`, `sheet_en.png`, `sheet_num.png` + `glyphs/*.png`

## 8. 남은 위험 · 미확인

- **실기기 미확인**: 헤드리스 Chromium만 검증. 갤럭시 S24+ / 아이패드 실기·APK WebView에서 확대 버튼의 촉감, 새 한글·영어 음성(ko-kr-assistant-3·Aoede)의 실제 음량·발음은 다음 확인이 필요합니다.
- **영어 음성**: `en-*.mp3`는 짧은 대문자 이름("A!", "I!") 녹음이라, I("아이")·W("더블유")처럼 길이 차이가 있는 글자는 다른 글자보다 음성이 길게 들릴 수 있습니다.
- **I 필순**: 대문자 I는 한글 차트처럼 세로획 1획으로 정의했습니다(세리프 있는 3획 교재도 있음). 카드 폰트의 `I`와 일치합니다.
- **ㅈ·ㅊ 획1**: 표준 2획(ㅈ)·3획(ㅊ)을 지키면서 "가로획을 긋고 떼지 않고 왼쪽 아래로 꺾어 내리는" 필순을 한 패스로 표현하므로, 가로획 오른쪽 끝에서 왼쪽 빗금 위쪽(중심)까지 짧은 연결 곡선이 들어가 있습니다(글자 모양·따라쓰기 완주에는 문제 없음; `glyphs/ko_08.png`, `ko_09.png` 참고).
- **굵기 버튼 가로 폭**: 세로 53.2→61.9px로 커졌지만 가로는 72.4→60.9px로 패널 폭 안 3등분에 맞춰 조금 줄었습니다(면적은 거의 동일, 정사각형). 780×360에서는 44.9×33.0→52.1×51.8로 커졌습니다.
- **패널이 그림을 가리는 면적**: 색상 패널이 9.5%→17.0%(1024), 780×360에서는 도구 9.0%·색상 9.6%로 늘었습니다. 패널은 색/도구 선택 즉시 닫히며, 카드 상단·우상단 여백 안에 완전히 들어옵니다(잘림 0).
- **숫자 칩 `.chip`**: 780×360에서는 비활성 48.8×43px(활성 62×54)로 52px 기준에 조금 못 미치지만, 세로 7색(나비) 트레이가 화면 높이를 거의 채워 더 키우지 않았습니다.

## 9. 배포 기록 (2027-01-01)

- **커밋**: `734a775` (`feat: Phase 9 — 한글 ㄱ~ㅎ·영어 A~Z 학습 모드 + 유아용 버튼·색상 확대…`) → `phase5-draw-color` 푸시 완료 (`a6ea475..734a775`)
- **GitHub Actions**
  - Pages build & deployment: run **53149290845** — completed **success** (2027-01-01T14:06:36Z 무렵)
  - Build Android APK (Phase 5b): run **53149292361** — `Capacitor 6 · Gradle assembleDebug` 18단계 전부 success, completed **success**
- **APK**: 릴리스 `phase5b-apk` 자산 `kids-drawing-app-phase5b.apk` — **4,384,689 bytes (약 4.18MB)**, 갱신 2027-01-01T14:07:46Z (Phase 8 4,266,558 bytes → +118,131)
- **라이브 Pages**: `https://zlaudrhks.github.io/kids-drawing-app/index.html` — 1,271,665 bytes, SHA-256 `862e4bc6338b7b6eb8c18da2493b0faf51c8e1c597cc82c9d088b588caf5c5fc` = 커밋 `734a775`의 `src/index.html`·`/workspace/downloads/kids-drawing-app-phase9.html`과 **일치**
- **사본**: `/workspace/downloads/kids-drawing-app-phase9.html` (동일 SHA-256)
