# Phase 11 — 오른쪽 큰 세로 독·56색/도구 대형 팝오버 + 동물원 8종·요정 3종·유니콘 1종 순수 SVG 벡터 추가(총 28종)

- **대상**: 브랜치 `phase5-draw-color`, 기준 커밋 `39814d1`(Phase 10 배포 기록), 수정 파일 `src/index.html` · `index.html`(루트, 바이트 동일)
- **결과 파일**: `src/index.html` = `index.html` = `/workspace/downloads/kids-drawing-app-phase11.html` (**1,879,320 bytes, 6,294줄** · 이전 1,324,377 bytes / 5,971줄, +554,943 bytes)
- **SHA-256**: `aeff7132afc10548d39d219fb9e29760aed1aa1da2367513b268c2e75c0bec27`
- **합격 기준**: ① 부드러운 터치감 ② 점선 따라 그리기 쉬움 ③ 색칠 안 삐져나감 — Phase 11은 ①(30개월 손가락·펜슬로 빗나가지 않는 119px 원형 3버튼 + 56색 큰 타일)·③(새 12종 전 영역 빈틈 없이 채워짐)을 확인하는 작업
- **요청 원문**:
  - `[#38293] 이런식으로 색상, 지우개, 종류 클릭하는곳을 크게해주고 그림 종류도 늘려줘 원숭이, 소, 카멜레온 등 동물원에 있는 동물들로`
  - `[#38305] 요정 종류도 늘려줘`
  - `[#38327] 유니콘, 동물들 키우는 모드도 추가해줘` → **동물 키우기 모드는 파일 충돌 방지를 위해 Phase 12로 분리**, Phase 11에는 **유니콘 1종만** 추가

---

## 1. 오른쪽 큰 세로 독 + 대형 팝오버 UI (자유 색칠 · 그리며 색칠 색칠 단계 · 자유 그리기 공통)

첨부 사진 3장(독 / 56색 팔레트 / 세로 도구 팝오버)을 그대로 레퍼런스로 삼아, 기존 우상단 작은 `도구·색상` 버튼과 좌하단 `되돌리기·휴지통`, 우하단 별 `완성` 버튼을 **하나의 오른쪽 세로 독(`#bigDock`)** 으로 통합했습니다.

### 1.1 독 구성 (`src/index.html` `#bigDock`, `<style id="phase11-style">`)

| 위치 | 버튼 | 내용 |
|---|---|---|
| 상단 작은 행 | `#btnDone` 초록 체크 | 기존 `completeColor()` 그대로 연결. 자유 색칠·자유 그리기·따라그리기 완료·그리며 색칠 색칠 단계에서만 표시. 그리며 색칠에서는 기존처럼 초록 ▶(다음) 아이콘 |
| | `#btnCamSave` 파랑 카메라 | **신규 PNG 저장** — 지금 보이는 그대로(흰 바탕 → 파스텔 바탕 `baseSvg` → 색칠 `paintBuf` → 추적 외곽선 `traceCanvas` → 선화 `lineSvg`)를 1024×1024 PNG로 합성해 `kidz-{그림id}-YYYYMMDD-HHMMSS.png` 로 내려받음 (`captureDrawing()`, `saveDrawingPng()`) |
| 중앙 3원 | `#btnToolPanel` 도구 | 파란 테두리·파란 유광 원, 붓·마커 묶음 SVG. 누르면 세로 도구 팝오버 |
| | `#btnColorPanel` 색상 | 현재 선택 색이 꽉 채워진 유광 원(무지개는 무지개 원). 누르면 56색 팝오버. `::after` 광택 |
| | `#btnEraser` 지우개 | 파란 테두리·파란 유광 원, 지우개 SVG. 누르면 즉시 `S.tool="eraser"` + **노랑 강조 링**(`.active`) + 다른 도구 선택 시 해제 |
| 하단 작은 행 | `#btnUndo` 분홍 되돌리기 | 기존 `doUndo()`·`off/on` 상태 그대로. 되돌릴 게 없으면 회색 |
| | `#btnTrash` 노랑 휴지통 | 기존 전체 지우기 확인 모달 그대로 |

- 독: 나무/크림톤 둥근 패널(`linear-gradient(#FBF1DA→#EFD7AA)`, 테두리 `#E2BF86`), `border-radius:17%`, `justify-content:space-evenly`.
- **자리 확보**: `#drawScreen.mode-color` 일 때만 캔버스를 왼쪽(`--dock-left = btn×1.68 + 4.4dvh`, 왼쪽 뒤로·음소거 버튼 오른쪽 끝 + 여유)으로 옮겨 독 자리를 비웁니다.
  - 1024×768: `--dock-w = clamp(96px, 21dvh, 168px)` → **161.3px**, 원 지름 `clamp(60px, 15.5dvh, 120px)` → **119px**, 작은 버튼 56.8px. 독 x 853.5~1014.8, 캔버스 158.1~841.2 → **캔버스–독 간격 12.3px**, 왼쪽 버튼과 겹침 0.
  - 780×360: 독 **96px**, 원 **60px**, 작은 버튼 34px. 캔버스 355×355 그대로, 독 x 679.7~775.7, 잘림·겹침 0.

### 1.2 대형 색상 팝오버 (`#colorPanel`, `.dock-pop`)

- **8열 × 7행 = 56색** `BIG_PALETTE` — 열이 색 계열(빨강·주황·노랑·초록·하늘·파랑·보라·무채색), 행이 진하기(선명한·진한·밝은·연한·파스텔·중간·깊은). 둥근 사각 큰 타일(1024×768 **46.5px**, 780×360 30px).
- 선택된 색 타일은 살짝 커지며 **우상단 흰 원 + 주황 체크 뱃지**(`.csw-check`), 색상 원도 즉시 그 색으로 갱신.
- 열기: `positionPopover()`가 연 버튼 높이에 맞춰 세로 정렬 + **말풍선 꼬리**(`::after` 회전 사각형)를 색상 원 중심에 맞춤. 독 바로 왼쪽(간격 11.5px / 9.0px).
- 닫힘: **색 선택 시 · 지우개 선택 시 · 캔버스(바깥) 탭 시 · 다른 팝오버 열 때** 자동 닫힘.
- 1024×768 패널 446.7×393.8(x 395.3~842, y 187~580.8), 780×360 279.3×246.3(x 391.4~670.7, y 57~303.3) — 화면 안, 독과 겹침 0.

### 1.3 대형 도구 팝오버 (`#toolPanel`)

- **가로 일러스트 SVG 카드 5종**(`viewBox 0 0 120 64`, 1024×768 카드 137×58px, 780×360 96×37px): 크레파스 · 마커 · 반짝이 · 무늬 롤러 · 페인트통(콕 채우기). 지우개는 독의 큰 지우개 원으로 분리했고, 자유 그리기(`sketch`)에서는 기존과 같이 `fill` 카드를 CSS로 숨김.
- 카드 아래 **굵기 3단계**(얇게 0.6 · 보통 1 · 굵게 1.6) — 굵기를 눌러도 팝오버는 열린 채로 유지(`e.stopPropagation()`), 도구 카드를 누르면 선택 후 닫힘 + 지우개 링 해제.
- 1024×768 패널 165.1×408.9(x 676.9~842, y 47~455.9) — 화면 안, 독 겹침 0. 780×360 카드 95.7×37.4px, 패널 화면 안·독 간격 9.0px·독 겹침 0.

### 1.4 그대로 유지한 것

- 따라 그리기(`trace`) 추적 중·그리며 색칠 Stage 1 추적 중에는 독이 뜨지 않고 기존 `>>` 건너뛰기·무늬 붓 트레이·색 트레이·별 진행 표시 그대로(회귀 확인).
- 숫자로 색칠(`number`)·학습(`learn`)은 손대지 않음(독 숨김, 숫자 칩 트레이·학습 화면 그대로).
- `DRAFT_V = 3` 유지(그림 추가로 좌표계·초안 형식 변경 없음 → 기존 초안 보존). 초안 색 복원 검증만 `BIG_PALETTE` 색까지 허용하도록 한 줄 확장.
- 기존 `TOOL_DEFS` id(`crayon·marker·glitter·pattern·eraser·fill`)·`S.tool`·`S.color`·되돌리기 스택·`done`·`charSound` 로직은 이름만 재사용하고 그대로 동작.

---

## 2. 새 그림 12종 — Phase 8 `ART8` 순수 SVG 벡터 파이프라인 (16 → 28종)

### 2.1 원화 생성 (`downloads/svg-redesign-samples/`, `images` 명령 → `read_file` 직접 눈 검수)

- 기존 승인 원화·Phase 8 13종과 같은 그림체(순백 배경, 균일 `#4A3728` 굵은 외곽선, 플랫 파스텔, 큰 반짝이는 갈색 눈·흰 하이라이트·핑크 볼터치·미소)로 12장 생성·직접 검수(재생성 필요 없음).
- 파일: `monkey-ref.png`(원숭이·바나나), `cow-ref.png`(소·방울), `chameleon-ref.png`(**첨부 사진처럼 돌 위에서 둥근 소용돌이 꼬리·줄무늬·볼록 눈**), `lion-ref.png`, `elephant-ref.png`, `giraffe-ref.png`, `panda-ref.png`(대나무), `penguin-ref.png`(파란 목도리), `fairy_flower-ref.png`(꽃잎 드레스·꽃 화관·작은 요정 날개·튤립 지팡이), `fairy_star-ref.png`(별 머리띠·별 무늬 드레스·별 마법봉·노란 날개), `fairy_butterfly-ref.png`(알록달록 큰 나비 날개·나비 리본·꽃), `unicorn-ref.png`(무지개 갈기·황금 뿔·분홍 발굽).

### 2.2 벡터 변환 (`/workspace/tmp-phase11/final_gen.py` — Phase 8 `vec2.py`·`gen.py`·`final_gen.py` 계승)

Phase 8과 동일한 OpenCV contour → approxPolyDP → 중점 2차 베지어 `Q` 닫힌 패스(768 좌표계 정수), 겹치지 않는 소유권 분할(`evenodd`), `#4A3728` 선화 레이어, 정적 디테일, 따라그리기 3단계. 12종에만 적용한 개선 3가지:

1. **어두운 먹색 채움 분리** (`vec2._classify_dark_aware`): 판다·펭귄은 검은 털(`#2C2C2C`대)과 갈색 선화(`#4A3728`대)가 둘 다 어두워 한 클래스로 뭉치던 문제를, 어두운 픽셀 2-means로 나눠 더 어두운(<50) 큰 클러스터를 별도 **채움 색**으로 분리해 해결(판다 7→15영역, 펭귄 9→12영역, 검은 털도 색칠 가능).
2. **무채색 클러스터 병합** (`palette`): 흰색·크림·연회색처럼 채도<0.12인 색은 hue가 불안정해 같은 흰 계열이 갈라지던 문제를 색상차 대신 채도·밝기로 병합(유니콘 흰 몸+연분홍 음영 정리, 카멜레온 21→16영역).
3. **디테일 필터**: 두께 2px 미만 안티에일리어싱 띠, 그리고 아주 옅은 미색 음영 잔재(명도≥224·채도 0.008~0.11, 순백 `#FFFFFF` 하이라이트는 유지)는 정적 디테일로 굽지 않음 → 색칠 시 밝은 얼룩 방지(유니콘 디테일 79→23패스).

### 2.3 12종 요약 (전부 `free` 모드, 따라그리기 3단계 보유)

| key | 이름 | 분류 | 색칠 영역 | step(경로 수) | path 수(면+선화+디테일) | 데이터 char |
|---|---|---|---|---|---|---|
| monkey | 원숭이 | zoo 동물원 | 22 | 3(1·2·4) | 34 (22+1+11) | 40,515 |
| cow | 소 | zoo 동물원 | 23 | 3(1·2·4) | 32 (23+1+8) | 31,619 |
| chameleon | 카멜레온 | zoo 동물원 | 16 | 3(1·2·4) | 22 | 32,251 |
| lion | 사자 | zoo 동물원 | 18 | 3(1·2·4) | 25 | 35,402 |
| elephant | 코끼리 | zoo 동물원 | 13 | 3(1·2·4) | 19 | 26,614 |
| giraffe | 기린 | zoo 동물원 | 28 | 3(1·1·4) | 35 | 28,997 |
| panda | 판다 | zoo 동물원 | 15 | 3(1·2·4) | 22 | 26,278 |
| penguin | 펭귄 | zoo 동물원 | 12 | 3(1·3·4) | 17 | 26,449 |
| fairy_flower | 꽃요정 | fairy 요정·유니콘 | 42 | 3(1·3·4) | 67 | 64,209 |
| fairy_star | 별요정 | fairy 요정·유니콘 | 37 | 3(1·2·4) | 47 | 44,369 |
| fairy_butterfly | 나비요정 | fairy 요정·유니콘 | 52 | 3(1·4·4) | 72 | 67,836 |
| unicorn | 유니콘 | fairy 요정·유니콘 | 52 | 3(1·2·4) | 76 | 53,985 |

- 12종 `ART8` 데이터 합계 약 478.5k char. `ART8_PIC_DEF` 25종(자유 색칠) + `ART8_DC_DEF` 3종 = `PICTURES` **28종**(기존 16종 데이터·좌표는 한 글자도 바꾸지 않음).
- `FREE_IDS` 25종 = 기존 13 + 동물원 8 + 요정 3 + 유니콘 1. `TRACE_IDS`는 기존 10종 유지.
- `<img>`/`<image>` 0개(전부 `<path>`), 원화 12장은 `downloads/svg-redesign-samples/*-ref.png`.

### 2.4 자유 색칠 피커 — 카테고리 탭 (`#pickTabs`, `PICK_TABS`)

`free` 모드 피커 상단에 **전체 / 동물원 / 요정·유니콘 / 동물 / 바다 / 탈것 / 자연·간식** 7개 탭을 두었습니다(다른 모드는 기존 피커 그대로, 탭 숨김).

| 탭 | 그림 수 | 1024×768 배치·크기 | 780×360 배치·크기 |
|---|---|---|---|
| 전체 | 25 | 두 줄 13+12, 가로 스크롤(`fit=false`, 기존 드래그·화살표 그대로) | 두 줄, 카드 146×155px, 무스크롤 아님(스크롤) |
| 동물원 | 8 | **4×2 · 카드 252×237px**, 전 카드 화면 안 | **4×2 · 카드 146×155px**, 전 카드 화면 안 |
| 요정·유니콘 | 5 | 3×2 · 카드 312×293px | 3×2 · 146px |
| 동물 / 바다 / 탈것 / 자연·간식 | 3씩 | 2×2 · 카드 312×293px | 2×2 · 146px |

- 탭 알약 높이 54px(iPad)·30px(폰), 780×360에서도 7탭 모두 화면 안(탭 잘림 0)·뒤로 버튼 겹침 없음. 탭 줄에 맞춰 타일 높이를 `50dvh-9.4dvh`로 낮춰 탭과 카드가 겹치지 않게 했습니다.
- 썸네일은 전부 벡터(탭별 `img` 0, 타일당 path 다수).

### 2.5 새 12종 효과음 (`CHAR_AUDIO_B64` 16 → 21키, `CHAR_SOUND_KEY`)

| 그림 | 매핑 | 종류 |
|---|---|---|
| monkey | `monkey` **신규** | CC0 실녹음(AntumDeluge, slapalert.com/sounds/monkey) 1.29s |
| cow | `cow` **신규** | CC0 실녹음(JarredGibb, cow-moo) 1.93s |
| lion | `lion` **신규** | CC0 실녹음(Filmscore, lion-roar) 1.40s |
| elephant | `elephant` **신규** | CC0 실녹음(ikbenraar, elephant-trumpet) 1.05s |
| unicorn | `unicorn` **신규** | CC0 실녹음(shadoWisp, horse-neigh) 1.39s — 말 울음(히힝) |
| chameleon | `snail` 기존 재사용 | Otomusu 부스럭 소리(조용히 기어가는 느낌) |
| giraffe | `flower` 기존 재사용 | CC0 상승 차임 |
| panda | `rabbit` 기존 재사용 | CC0 보잉(귀여운 튀는 소리) |
| penguin | `turtle` 기존 재사용 | CC0 작은 물첨벙 |
| fairy_flower / fairy_star / fairy_butterfly | `fairy` 기존 재사용 | CC0 반짝이(sparkle) 3종 모두 요정 반짝이 |

- 신규 5종은 Phase 7b와 같은 규격으로 처리(앞뒤 무음 트림·페이드·피크 −1.5dB/RMS −15dB 균형·24kHz 모노 MP3 40kbps, 합 37,900B) → `downloads/char-audio-sfx/{monkey,cow,lion,elephant,unicorn}.mp3`, `SOURCES.json`에 항목 5개·`phase11Mappings` 추가.
- `CHAR_AUDIO_B64` 21키로 base64 내장(오프라인·단일 HTML·APK 모두 재생), 나머지 동물은 라이선스가 애매한 파일을 받지 않고 안전하게 기존 내장 CC0/Otomusu 소리를 매핑했습니다.

---

## 3. 검증 (`/workspace/tmp-phase11/test_phase11.py`, 결과 `phase11_result.json` — 콘솔/페이지 오류 **0**)

헤드리스 Chromium Playwright, `1024×768` 및 `780×360`, `device_scale_factor 2`, `has_touch`. 테스트 파일은 `src/index.html`을 직접 열어 검증했습니다.

### 3.1 허브·피커
- **허브**: 6타일(`drawcolor·trace·free·number·learn·sketch`) 잘림 0, `picCount 28 / numCount 3 / dcCount 3 / DRAFT_V 3`.
- **자유 색칠 피커 탭**: 7탭 모두 뷰포트 안·뒤로 버튼 겹침 없음, `img` 0. 탭별 그림 수 `전체 25 / 동물원 8 / 요정·유니콘 5 / 동물 3 / 바다 3 / 탈것 3 / 자연·간식 3` 정확. 동물원·요정·동물·바다·탈것·자연 탭은 `fit=true`(무스크롤)로 전 카드 화면 안(1024: 동물원 카드 최소 251.9×236.8px, 나머지 311.8×293.1px; 780: 동물원 8장 146.2px, 화면 밖 0). `전체`는 13+12열 가로 스크롤 정상.

### 3.2 오른쪽 독 기하 검사 (`dockInfo()` 실측 — getBoundingClientRect)
- 자유 색칠·자유 그리기·그리며 색칠 Stage 2·따라그리기 완료 4개 상태 × (1024×768, 780×360): **독 안 버튼 7개 전부 독 안, 화면 밖 0, 서로 겹침 0, 독–캔버스 겹침 0, 왼쪽 뒤로·음소거·캐릭터 소리 버튼–캔버스 겹침 0 → 문제 0건**.
- 1024×768: 독 161.3×749.6(x 853.5~1014.8), 캔버스 683.1×683.1(x 158.1~841.2), 원 119px, 독–캔버스 간격 12.3px. 780×360: 독 96×351.4(x 679.7~775.7), 캔버스 355×355(x 206~561), 원 60px.
- 따라 그리기 추적 중·그리며 색칠 Stage 1 추적 중: `dockShown=false`·`skipShown=true`·무늬 붓 트레이 표시(기존 UI 유지). 숫자 모드: `dockShown=false`·`chipTrayShown=true`.
- 그리며 색칠 Stage 2: 초록 버튼은 ▶(`doneCheckShown=false`)로 바뀌고 피날레(`dcFinale=true`) 정상.

### 3.3 팝오버·지우개·되돌리기·휴지통·카메라
- **색상 팝오버**: 56개·8열, 1024×768 타일 46.5px·패널 446.7×393.8(화면 안, 독 간격 11.5px, 독 겹침 없음), 780×360 279.3×246.3(화면 안, 간격 9.0px). 색 선택(`#FF8A3D`) → `S.color` 반영·팝오버 닫힘·선택 타일 `active`+체크 뱃지 표시. 색상 팝오버를 연 상태에서 **지우개 원 탭 → 팝오버 닫힘 + `tool=eraser` + 강조 링**. 캔버스 탭 → 팝오버 닫힘.
- **도구 팝오버**: 카드 5종(`crayon·marker·glitter·pattern·fill`), 1024 카드 137.2×58.4·패널 165.1×408.9(화면 안, 독 겹침 없음), 780 카드 95.7×37.4·화면 안·독 겹침 없음. 굵기 `1.6` 탭 → `brushScale=1.6`·팝오버 열린 채 유지·해당 버튼 active. `fill` 카드 탭 → `tool=fill`·팝오버 닫힘·`eraserActive=false`. 자유 그리기에서는 `fill` 카드 숨김(4종만 표시), 자유 그리기의 `glitter` 실제 드래그 → `undoLen 1`·픽셀 `[88,200,78,255]`(780×360).
- **지우개 실제 동작**: 영역을 `#3D7BFF`로 채운 픽셀 `[61,123,255,255]` → 지우개 드래그 → `[0,0,0,0]`(지워짐).
- **되돌리기**: 채운 뒤 `undoOn=true·undoLen 1`; 크레파스 획 추가 후 `undoLen 2`. **휴지통**: 모달 열림 → 확인 → 모달 닫힘·`undoOn=false`(전체 지워짐).
- **카메라 PNG 저장**(앵커 클릭 가로채 실제 `data:image/png` 디코드·1024×1024 확인):
  - 자유 색칠 원숭이(1영역 채움): `kidz-monkey-…png`, 194KB 데이터, 비백색 2,259표본·선화 1,767·채색 174.
  - 자유 그리기(마커 2획): `kidz-sketch-…png`, 비백색 1,504(전부 색획).
  - 그리며 색칠 공룡(23/23 영역 채움): `kidz-dino-…png`, 비백색 7,264·선화 1,899·채색 5,275 — 파스텔 바탕·추적 외곽선·색칠·선화가 모두 합성됨.
  - 780×360 카멜레온: `kidz-chameleon-…png` 정상.

### 3.4 새 12종 전 영역 `__kd` 스윕 (자유 색칠, 56색 팔레트 색으로 콕 채우기)

각 그림의 모든 색칠 영역을 안쪽 대표점에서 콕 채워 **채우기 전 빈 상태(α=0) → 채운 뒤 해당 팔레트 색(α≥200, RGB ±8)** 을 확인했습니다(영역 소유권 분할이 겹치지 않아 이웃·얼굴로 번지지 않음).

| 그림 | 영역 | 채움 | 실패 | 색 불일치 | 채우기 전 빈 상태 |
|---|---|---|---|---|---|
| monkey | 22 | 22/22 | 0 | 0 | ✓ |
| cow | 23 | 23/23 | 0 | 0 | ✓ |
| chameleon | 16 | 16/16 | 0 | 0 | ✓ |
| lion | 18 | 18/18 | 0 | 0 | ✓ |
| elephant | 13 | 13/13 | 0 | 0 | ✓ |
| giraffe | 28 | 28/28 | 0 | 0 | ✓ |
| panda | 15 | 15/15 | 0 | 0 | ✓ |
| penguin | 12 | 12/12 | 0 | 0 | ✓ |
| fairy_flower | 42 | 42/42 | 0 | 0 | ✓ |
| fairy_star | 37 | 37/37 | 0 | 0 | ✓ |
| fairy_butterfly | 52 | 52/52 | 0 | 0 | ✓ |
| unicorn | 52 | 52/52 | 0 | 0 | ✓ |

- 전부 `hasInk=true`, `steps=3`. 780×360에서도 펭귄 12/12·별요정 37/37 통과.

### 3.5 회귀 (기존 기능)
- **허브 6타일**·`picCount 28` 정상.
- **따라 그리기(고양이)**: 추적 중 독 숨김·건너뛰기 정상 → `allTraceDone=true` → 독 표시 → 색칠 후 `#btnDone` → `winOverlay=true·celebrating=true`.
- **그리며 색칠(아기 공룡)**: Stage 1 추적·건너뛰기 → Stage 2 독 표시 → 23/23 영역 채움 → 카메라 PNG → `#btnDone` → `dcFinale=true`.
- **숫자로 색칠**: 피커 `nfish·nrocket·nbutterfly` 3종 유지, `nfish` 진입(`mode=number`, 독 숨김, 칩 트레이 표시).
- **학습**: 탭 3개 — 숫자 10·한글 14·영어 26 카드, 숫자 `1` 완주(`done ["num:1"]`), 영어 `Aa` 완주(`done ["num:1","en:a"]`), 오류 0.
- **780×360 허브** 잘림 0. 테스트 전체 콘솔/페이지 오류 **0**.

---

## 4. 스크린샷 (`/workspace/tmp-phase11/`, 37장)

**독·팝오버·동작**
- `p11_free_monkey_start_1024x768.png` (오른쪽 독 기본)
- `p11_color_popover_1024x768.png` / `p11_color_popover_780x360.png` (56색 팔레트 + 말풍선 꼬리)
- `p11_tool_popover_1024x768.png` / `p11_tool_popover_780x360.png` (가로 일러스트 카드 5종 + 굵기 3단계)
- `p11_eraser_active_1024x768.png` (지우개 강조 링)
- `p11_trash_modal_1024x768.png`, `p11_camera_after_1024x768.png`
- `p11_sketch_tool_popover_1024x768.png`, `p11_sketch_drawn_1024x768.png`, `p11_sketch_780x360.png`
- `p11_drawcolor_dino_stage2_dock_1024x768.png`, `p11_drawcolor_dino_colored_1024x768.png`, `p11_drawcolor_dsnail_dock_780x360.png`
- `p11_trace_cat_tracing_1024x768.png`, `p11_trace_cat_done_dock_1024x768.png`

**피커**
- `p11_free_picker_all_1024x768.png`, `p11_free_picker_zoo_1024x768.png`
- `p11_free_picker_all_780x360.png`, `p11_free_picker_zoo_780x360.png`

**새 그림 12종(채색 완료)**: `p11_free_{monkey,cow,chameleon,lion,elephant,giraffe,panda,penguin,fairy_flower,fairy_star,fairy_butterfly,unicorn}_colored_1024x768.png`, `p11_free_chameleon_780x360.png`, `p11_free_{penguin,fairy_star}_colored_780x360.png`
**기타**: `p11_hub_1024x768.png`, `p11_learn_en_A_1024x768.png`
**원화 12장**: `/workspace/downloads/svg-redesign-samples/{key}-ref.png`
**벡터 검수 자료**: `pv_zoo1.png`, `pv_zoo2.png`, `pv_fairy.png`, `pv_fix1.png`(원화 vs 파스텔 벡터 vs 라인 비교)

---

## 5. 남은 위험 · 미확인

- **실기기 미확인**: 헤드리스 Chromium(1024×768·780×360, dsf 2)만 검증. 아이패드 Safari·갤럭시 APK WebView 실기 터치감(독 원 119px/60px, 56색 타일, 팝오버 꼬리 위치) 확인 권장. 아이패드 홈 화면 앱은 완전히 닫았다 다시 열어야 새 버전이 열립니다.
- **PNG 저장 방식**: `<a download>` 방식이라 iPadOS Safari에서는 파일 앱으로 내려받거나 새 탭에 열릴 수 있음(실기 확인 필요). 저장 파일명은 `kidz-{id}-YYYYMMDD-HHMMSS.png`.
- **따라 그리기 목록**: `TRACE_IDS`는 기존 10종 유지 — 새 12종은 자유 색칠에만 추가됨(원하면 다음 단계에서 확장 가능).
- **카멜레온·유니콘 자동 평탄화**: 부드러운 명암이 있던 원화라 영역 경계에 1~2px 흰 이음선이 보일 수 있음(Phase 8 기존 그림과 동일한 스무딩 특성). 유니콘은 옅은 음영 정리를 위해 영역 52개로 조각이 조금 많음.
- **효과음 7종은 기존 소리 재사용**: 카멜레온·기린·판다·펭귄·요정 3종은 CC0 실녹음을 새로 받지 않고 기존 내장 소리 매핑(보고서 2.5 표 참고).
- **Phase 12 (동물 키우기 모드)**: 사용자 추가 요청(`[#38327] 동물들 키우는 모드`)은 파일 충돌 방지를 위해 Phase 11 완료 후 별도 단계로 이관 — 이번 작업에 포함되지 않음.
- GitHub Actions **Pages**·**Android APK** 빌드는 푸시 후 아래 6절에 기록.

## 6. 배포 기록 (2027-01-02)

- **커밋**: `e8cbd7d` (`feat: Phase 11 — 오른쪽 큰 세로 독·56색/도구 대형 팝오버 + 동물원 8종·요정 3종·유니콘 1종 순수 SVG 벡터(총 28종) + 카테고리 탭 피커 + CC0 효과음 5종`) → `phase5-draw-color` 푸시 완료 (`39814d1..e8cbd7d`)
- **GitHub Actions**
  - Pages build & deployment: run **53237535180** — `completed success`
  - Build Android APK (Phase 5b): run **53237536452** — `Capacitor 6 · Gradle assembleDebug` → `success` (completed success)
- **APK**: 릴리스 `phase5b-apk` 자산 `kids-drawing-app-phase5b.apk` — **4,658,178 bytes (약 4.44MB)**, 갱신 2027-01-02T02:45:36Z
- **라이브 Pages**: `https://zlaudrhks.github.io/kids-drawing-app/index.html` — 1,879,320 bytes, SHA-256 `aeff7132afc10548d39d219fb9e29760aed1aa1da2367513b268c2e75c0bec27` = 커밋 `e8cbd7d`의 `src/index.html`과 **일치**
- **사본**: `/workspace/downloads/kids-drawing-app-phase11.html` (동일 SHA-256)
