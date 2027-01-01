# Phase 7b — 자유 그림그리기(빈 스케치북) 모드 · 학습 숫자 1~10 정확도 강화 · 캐릭터 효과음 16종을 실제 효과음으로 교체

- **날짜**: 2027-01-01
- **작성**: 피클
- **대상**: `projects/kids-drawing-app`, 브랜치 `phase5-draw-color`, 기준 커밋 `d96045e` (Phase 7a 배포 기록)
- **수정 파일**: `src/index.html` = `index.html` (바이트 동일, **685,629B · 6,183줄** · sha256 `1be2664c2dbcb40159f3153e825b5846f53546e9cb5d96ab4a1fddc66cb6c074`)
- **번들 변화**: 710,093B → 685,629B (**-24,464B**). 내역: 내장 효과음 MP3 16개 182,400B(TTS) → **137,576B(SFX)**, base64 221,376자 → **183,456자 (-37,920자)** + 신규 코드/CSS 약 **+13,456B**
- **결론**: 3항목 모두 구현·헤드리스 Chromium(iPad 가로 `1024×768` DPR2 · 폰 가로 `780×360`) 검증 완료, 콘솔/페이지 오류 0. **iPad/갤럭시 실기 확인은 아직 없음**(아래 '남은 위험·미확인').

---

## 1. 캐릭터 효과음 16종 — 사람 목소리(TTS) → 사실적 효과음 교체 (`CHAR_AUDIO_B64`)

### 1.1 무엇을·왜
- 사용자 피드백 **"소리는 사실적으로 안나오나 너무 사람이 내는 소리인데"**.
- Phase 7a에서 넣은 TTS 여성 목소리 16개(`/workspace/downloads/char-audio/*.mp3`, ko-kr-assistant-3, 182,400B)를 **앱에서 완전히 제거**하고, 캐릭터에 어울리는 CC0/무료 효과음 16개로 교체했다. 새 값 16개는 옛 TTS base64 값 16개와 **전부 다름**(옛 값 전체 문자열이 새 파일에 0건; MP3 헤더 앞부분만 동일).
- 기존 엔진(`playCharSound`·`#btnCharSound`·쿨다운 `CHAR_CD_MS=14,000`·진입 0.42초·완성 자동 재생·BGM 덕킹·연타 시 이전 소리 정지)은 **코드 무변경**. `CHAR_AUDIO_B64` 데이터만 교체했다(`src/index.html:2263`).
- 기존 TTS 원본 폴더 `/workspace/downloads/char-audio/`(16개, 166,016B)는 삭제하지 않고 남겨 두었다(앱 참조 0).

### 1.2 출처·파일·길이·용량 (최종 16종, `/workspace/downloads/char-audio-sfx/`, 상세 `SOURCES.json`)

가공: `ffmpeg`로 ① 양끝 무음 트림(-55dB, 앞 30ms·뒤 260ms 여유) ② 최대 2.2초 ③ 8ms 페이드인·130ms 페이드아웃 ④ 피크 -1.5dB 이하·평균 -15dB 근처로 레벨 균형 ⑤ **24kHz 모노 40kbps MP3**(libmp3lame). 목표 1.0~2.2초 → 실측 **1.03~2.20초**, **합계 137,576B (25.88초)**.

| 키 | 용도 | 출처 · 원제 | 종류 | 라이선스 | 원본 길이 | 최종 길이 | 용량 |
|---|---|---|---|---|---|---|---|
| `cat` | 고양이 야옹 | slapalert.com · Cat meow (녹음: tuberatanka) | **실제 녹음** | CC0 1.0 | 1.40s | **1.28s** | 6,956B |
| `dog` | 강아지 멍멍 | slapalert.com · Dog bark (녹음: LittleBigSounds, "LBS_FX DOG Small Alert Bark001.wav") | **실제 녹음** | CC0 1.0 | 1.20s | **1.03s** | 5,636B |
| `rabbit` | 깡충 보잉 | slapalert.com · Boing ("Made for this page") | CC0 제작(합성·설계) | CC0 1.0 | 1.10s | **1.10s** | 5,996B |
| `dino` | 공룡 으르렁 | otomusu.com · Bear (growl) | AI 생성·편집 | Otomusu License (무료·상업 OK·출처 선택) | 2.70s | **2.01s** | 10,556B |
| `fish` | 물방울 뽀글뽀글 | bigsoundbank.com · Water bubbles (`water-bubbles-s0150`, 녹음: Joseph SARDIN — 빨대로 머그컵 물에 불기) | **실제 녹음** | CC0 1.0 | 26.2s 중 7.2~9.3s | **2.14s** | 11,276B |
| `turtle` | 느릿한 물첨벙 | bigsoundbank.com · Small splash 1 (`splash-small-1-s1529` — 작은 돌을 연못에 던짐) | **실제 녹음** | CC0 1.0 | 2.62s | **1.44s** | 7,676B |
| `jelly` | 물속 방울·둥둥 | otomusu.com · Bubbles | AI 생성·편집 | Otomusu License | 3.43s | **2.20s** | 11,516B |
| `snail` | 잎사귀 바스락 | otomusu.com · Rustling leaves (`rustle`) | AI 생성·편집 | Otomusu License | 4.15s | **2.20s** | 11,516B |
| `car` | 자동차 빵빵 | slapalert.com · Car horn ("Made for this page", 경적 두 번) | CC0 제작(합성·설계) | CC0 1.0 | 1.10s | **1.10s** | 5,996B |
| `rocket` | 로켓 발사 슈우웅 | otomusu.com · Airplane (jet) — 시동 걸며 커지는 제트 굉음 | AI 생성·편집 | Otomusu License | 6.2s (앞 2.2s) | **2.20s** | 11,516B |
| `train` | 기차 칙칙폭폭 | otomusu.com · Train (clickety-clack) (`rail`) | AI 생성·편집 | Otomusu License | 3.40s | **2.20s** | 11,516B |
| `flower` | 새싹 뾰로롱 차임 | slapalert.com · Rising chime ("Made for this page", 벨 3음 상행) | CC0 제작(합성·설계) | CC0 1.0 | 1.05s | **1.05s** | 5,756B |
| `icecream` | 기분 좋은 딩 | slapalert.com · Ding (녹음: 5ro4, "bell ding 1.wav") | **실제 녹음** | CC0 1.0 | 1.05s | **1.03s** | 5,636B |
| `rainbow` | 반짝 아르페지오 | slapalert.com · Level up ("Made for this page", 벨 음 상행 런) | CC0 제작(합성·설계) | CC0 1.0 | 1.10s | **1.10s** | 5,996B |
| `fairy` | 마법 지팡이 띠리링 | slapalert.com · Sparkle ("Made for this page", 작은 종소리 18개가 위로 흩어짐) | CC0 제작(합성·설계) | CC0 1.0 | 1.60s | **1.60s** | 8,516B |
| `butterfly` | 날개 팔랑·반짝 차임 | slapalert.com · Wind chimes ("Made for this page", 금속 풍경) | CC0 제작(합성·설계) | CC0 1.0 | 6.00s (앞 2.2s) | **2.20s** | 11,516B |

- 종류별 집계: **실제 녹음 5종(CC0)** = cat·dog·fish·turtle·icecream / **CC0 제작 효과음 6종** = rabbit·car·flower·rainbow·fairy·butterfly / **Otomusu AI 생성·편집 5종** = dino·jelly·snail·rocket·train.
- **sfxmint.com은 시도했으나 실패**: 후보 페이지·JSON-LD(카탈로그 38개 페이지 파싱)는 정상 조회됐고 `Cartoon Goofy Dinosaur Roar 03`(1.88s, CC0)·`Quick Rocket Launch Whoosh 01`(1.95s, CC0) 등 이상적인 후보를 찾았지만, 다운로드 엔드포인트 `/dl/*.mp3`가 계속 **HTTP 429 `download_limit`**(라이선스 페이지: "3 free downloads a day, counted by sound" — IP 일일 한도 소진, `retry-after` 약 50초 반복)을 돌려줘 한 파일도 받지 못했다. 그래서 브리프에 열거된 다른 무료 소스(slapalert.com) + 확인된 CC0 실녹음 라이브러리(bigsoundbank.com, Joseph Sardin, CC0 1.0) + otomusu.com으로 채웠다.
- Otomusu 라이선스(`https://otomusu.com/en/license/`): 무료·가입 불요·상업 이용 OK·수정 OK·출처 표기 선택, 단 "assets are created with generative AI tools and then selected, edited and adjusted by the owner", 자산 자체의 재배포·판매 금지 → 앱 내장 용도로는 허용 범위.

### 1.3 검증 (`test_char_audio.py`, `char_sfx_result.json`)
- **내장·디코딩**: `charAudioInfo()` keys 16 · b64Len **183,456자**. 새 훅 `__kd.charAudioSelftest()`가 실제 앱 경로(`charGetBuffer → learnDecodeAudio`)로 16개 전부 디코딩 → **ok:true, decoded:16**, AudioContext(44.1kHz) 버퍼 길이 1.028~2.201초(위 표와 일치), 전부 모노.
- **재생 로직 회귀 없음** (free `fairy`):
  - 첫 진입 0.42초 뒤: `lastEvt "enter"`, `lastKey "fairy"`, `started 1`, `enterPlays 1`, `playing true`, `audioState "running"`, BGM 덕킹 `duck 0.22`.
  - `#btnCharSound` 탭: `calls 2`, `started 2`, `lastEvt "button"`, `bounce true`, `shown true`, `buttonPlays 1`, `duck 0.226` → 끝나고 `playing false`, `duck 0.99`.
  - 40ms 연타 2회: `calls 4`, `started 4`(이전 소리 즉시 정지 후 새 재생), `playing true`.
  - `#btnDone`: `completePlays 1`, `lastEvt "complete:color"`, 950ms 뒤 `winOverlay true`.
- **자유 그리기(sketch)**: `charAudioInfo().button.shown false`, `currentKey null`, 재생 호출 0 (`calls 5` 유지).
- Chromium은 MP3를 컨텍스트 샘플레이트(44.1kHz)로 리샘플해 디코딩하지만, 파일 자체는 24kHz 모노 40kbps(ffprobe: codec mp3, 42~44kbps, 24,000Hz, 1ch)임을 확인.

---

## 2. 자유 그림그리기(빈 스케치북) 모드 추가 — `sketch`

### 2.1 홈 화면 6타일 3×2 그리드
- `MODES.sketch = {name:"자유 그리기"}`, `BADGE_SVG.sketch`(크레파스+낙서), `sketchThumbInner()`(`src/index.html:2734`) — 빈 스케치북(스프링 제본·무지개 낙서·별·크레파스) SVG, `renderHub()`에 6번째 타일로 추가(`:2765`). 파스텔 `#FFF0C2` 배지.
- CSS `#phase7b-style`(`:692`): `#hubRow1`을 `display:grid; grid-template-columns:repeat(3,auto)`로 바꾸고 타일 높이를 `--hub-h = min(2행 높이 제한, 3열 폭 제한)`으로 계산해 **잘림·스크롤 없이** 3×2 배치. (`flex` 1줄 스크롤 CSS는 `#hubRow1`에 한해 덮어씀; 피커 타일은 무변경.)

| 뷰포트 | 타일 수 | 타일 크기 | 배치(좌상 x,y) | 겹침 | 화면 밖 잘림 | 이름 말줄임 | 스크롤(행 scroll==client) |
|---|---|---|---|---|---|---|---|
| `1024×768` | 6 | **310.6×330.4px** | cols x=30.7 / 356.7 / 682.7 · rows y=47.8 / 389.8 | 0쌍 | 0 | 0 | 1024×691 == 1024×691 (없음) |
| `780×360` | 6 | **154.8×164.7px** | cols x=150.6 / 312.6 / 474.6 · rows y=12.6 / 182.7 | 0쌍 | 0 | 0 | 780×343 == 780×343 (없음) |

- 타일 순서: `drawcolor(그리기와 색칠하기) · trace(따라 그리기) · free(자유 색칠하기)` / `number(숫자로 색칠하기) · learn(배우기) · sketch(자유 그리기)`.
- `__kd.state.hubTiles` = `["drawcolor","trace","free","number","learn","sketch"]` (모두 `#hubRow1` 안에 있어 기존 훅 그대로 6개).

### 2.2 동작 (`openSketch`, `src/index.html:3195` / 진입 `onTileClick :5089`)
- 홈 타일 탭 → **피커 없이 곧바로** `sketch` 모드 빈 크림색 스케치북(`#stageWrap` `#FFFDF6` + 종이결 `#paperTex`, `.mode-sketch` 골드 테두리)으로 진입. 타일→캔버스 줌인 연출(`playTileZoom`) 유지.
- `S.mode="sketch"`, `S.pic=null`, `S.allTraceDone=true`, 기본 도구 크레파스·무지개색, 굵기 보통(1×).
- **그리기**: `onPaintDown`(`:4229`)에서 `sketch`는 `hitRegion`·`beginClip`을 건너뛰고 캔버스 어디든 `drawPaintSeg`로 그림(테두리 마스킹/클리핑 없음). 좌우 코너(45~250, 520~730 등)에 그린 획 모두 `paintCanvas` 알파 255 확인.
- **재사용 UI**: 우측 도구 패널(크레파스·마커·반짝이·무늬·지우개 — 콕 채우기는 영역이 없어 CSS로 숨겨 **5종** 표시), 색상 패널(10색+무지개 = 11스와치), 좌하 되돌리기(최대 6스텝)·전체 지우기(확인 모달), 우하 ★ 완성 버튼. 굵기 3단계. `updateDrawChrome`에서 `mode-color`·`mode-sketch` 토글.
- **캐릭터 소리 버튼**: `.mode-sketch #btnCharSound{display:none !important}` + `charSoundKeyNow()`가 sketch에서 `null` → 버튼 숨김·소리 0.
- **완성**: `completeColor()` sketch 분기(`:4697`) — `sfxWin`, 별 반짝(`celebrating`), 불꽃 3곳·종이 꽃가루 32, 640ms 뒤 `winOverlay`(홈·다시하기). 다시하기(`btnWinReplay`)는 빈 스케치북으로 재진입, 뒤로(`btnBack`)는 피커 없이 홈으로.
- **저장 구조 보존**: `sketch`에서는 `scheduleDraftSave()`를 타지 않고(`:2503`), `clearPaintOnly()`도 `DRAFT_KEY`를 지우지 않음. 미리 심어 둔 `free/fairy` 초안(DRAFT_V=2)이 그리기·전체 지우기·완성·다시하기·뒤로 내내 **바이트 그대로** 남아 있음을 확인. `DRAFT_V` 2 유지.
- `window.__kd.sketchInfo()` 추가(`:6110`) + `__kd.state.mode === "sketch"`.

### 2.3 검증 (`test_sketch.py`, `sketch_result.json` — 1024×768·780×360 동일 결과, 오류 0)

| 항목 | 1024×768 | 780×360 |
|---|---|---|
| 진입 상태 | mode `sketch`, hasPic false, doneShown true, charBtnShown **false**, toolCount **5**, colorCount **11**, drawClasses `["mode-color","mode-sketch"]` | 동일 |
| 빈 캔버스 픽셀 수 | 0 | 0 |
| 크레파스 무지개 획 1개 | 칠해진 픽셀 172,709 (`(384,190)` 알파 255), undoOn true | 172,789 |
| 마커 빨강 `#FF6B6B` | `(380,320)` = rgb(255,107,107,255) | 동일 |
| 자유도(코너 낙서) | 좌상 `(150,75)` 알파 255 · 우하 `(630,665)` 알파 255 · 총 599,658px | 알파 255·255 · 601,473px |
| 지우개 | `(384,190)` 알파 **255→0** | 255→0 |
| 되돌리기 | 알파 **0→255** 복원, undoLen 5 | 복원 |
| 전체 지우기(휴지통 ✓) | 픽셀 **0**, undoLen 0, 심어 둔 타 모드 초안 **그대로** | 동일 |
| 완성 ★ | `celebrating true`, `particles 98` → 640ms 뒤 `winOverlay true`, 캐릭터 소리 호출 0 | 동일 |
| 다시하기 | `mode sketch`, 빈 캔버스 0, overlay false | 동일 |
| 뒤로 | `screen hub`, 타일 6개, 초안 그대로 | 동일 |

---

## 3. 학습 모드(숫자 1~10) 따라쓰기 정확도 강화

### 3.1 왜 느슨했나 — Phase 7a 파라미터(수정 전)와 원인
스테이지 613px(`1024×768`) → **1단위 = 6.13px**, 가이드 선 굵기 `LEARN_STROKE_W=7`(중심선 ±3.5단위 = **±21.5px**).

| 상수 | 수정 전(7a) | 실크기(613px) | 문제 |
|---|---|---|---|
| `LEARN_START_R` | 12 | **73.6px** | 시작점에서 70px 떨어진 곳을 눌러도 새 획이 시작됨 |
| `LEARN_MOVE_TOL` | 11 | **67.4px** | 가이드 선(±21.5px)에서 60px 넘게 벗어난 손가락도 추적으로 인정 |
| `LEARN_COVER_R` | 2.6 | ≈16px(점 반경 rad=3) | 손가락 주변 3점(약 15px)을 한 번에 메워 넓게 채워짐 |
| 앞선 점 허용 | 없음 | — | 손가락 최근접점 `nr.best`가 커서보다 40~50점 앞(루프·윗획 등 다른 구간)이어도 이벤트마다 `min(cur+3, best+rad)`로 3점씩 전진 → **멀리서 다시 닿기만 해도 채워짐** |

실측(옛 빌드 `base_d96045e.html`, `test_learn_old.py`): **1~10 전부**, 선에서 40px 옆(또는 60px 옆) 평행 경로를 그리기만 해도(선 위를 한 번도 따라가지 않음) 첫 획이 **85.1~100% 채워져 완주**(단일 획 숫자 1·2·3·5·6·7·9는 완성, 4·8·10은 첫 획 100% 후 2획 대기).

### 3.2 바꾼 것 (`src/index.html:5204~5212`, `learnPlaceMarkers :5627`, `onLearnMove :5876`)

| 상수 | 7a | **7b** | 실크기(613px) | 의미 |
|---|---|---|---|---|
| `LEARN_START_R` | 12 | **6** | **36.8px** | 시작점 근처(±37px)에서만 새 획 시작 |
| `LEARN_MOVE_TOL` | 11 | **5.2** | **31.9px** | 가이드 선(±21.5px)을 감싸는 1.5배 폭 안에서만 추적 인정. **40px(6.5단위)·60px(9.8단위) 벗어나면 진행 0** |
| `LEARN_COVER_R` | 2.6 (rad 3) | **1.8 (rad 2)** | ≈11px | 손가락 한 점이 메우는 폭 축소 |
| `LEARN_AHEAD_PTS` (신규) | 없음 | **4점** | ≈20px(선 길이) | 손가락 최근접점이 커서보다 4점 이상 앞이면 다른 구간(루프·윗획)으로 간주 |
| `LEARN_JUMP_MAX` (신규) | 없음 | **24점** | ≈117px/이벤트 | 직전에도 커서 근처였고 한 이벤트 이동이 24점 이하인 **연속 빠른 따라쓰기**만 커서를 손가락까지 따라 붙임(빠른 손가락 스와이프 허용) |
| `LEARN_PT_STEP` · `DOWN_PTS` · `STEP_PTS` · `STROKE_RATIO` | 0.8 · 2 · 3 · 0.9 | 동일(7a 유지) | — | 순차 전진·탭 방지·90% 완성 유지 |

- **정확도 피드백(빨간 X 없음)**: 따라 쓰는 동안 커서(다음 미커버 점) 위치에 **`#learnNextRing` 반짝 링**을 항상 표시. 손가락이 `LEARN_MOVE_TOL` 밖으로 벗어나거나 다른 구간에 닿으면 `L.offTrack=true` → 링이 커지고(1.2→1.5배) 주황빛으로 부드럽게 숨쉬듯 깜빡이며(`lgRingNudge`) 방향 화살표(`.learn-arrow`)도 함께 떠서 "여기 선 위로 와~"를 직관적으로 안내. 선 위로 돌아오면 즉시 잠잠해짐. 따라 그린 선은 예전처럼 가이드 중심선(dense 점) 위에 같은 굵기로 그려져 깔끔하게 안착.
- 기존 Phase 7a 수정(앞으로 나아갈 때만 전진, 탭만으로 안 채워짐, `learnCover` 역구간 무시) 유지.

### 3.3 실측 — 수정 전(옛 빌드) vs 수정 후(새 빌드), `1024×768`, `test_learn_accuracy.py` / `test_learn_old.py`

| 숫자 | ① 선 밖 40px 평행 드래그(시작점 미터치) | ② 시작점만 톡 누른 뒤 40px 평행 | ② 시작점만 톡 누른 뒤 60px 평행 | ③ 선 위 정확히 따라쓰기(새) | 선 위 ±14px 흔들며 따라쓰기(새) |
|---|---|---|---|---|---|
| 1 | 옛 **100% 완주** → 새 **0%** | 옛 100% 완주 → 새 **2.2%** 미완 | 옛 100% 완주 → 새 **2.2%** | **완주 100%** | 완주 |
| 2 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.1%** 미완 | 옛 100% 완주 → 새 **1.1%** | **완주 100%** | 완주 |
| 3 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.1%** 미완 | 옛 100% 완주 → 새 **1.1%** | **완주 100%** | 완주 |
| 4 | 옛 첫 획 100% → 새 **0%** | 옛 첫 획 100% → 새 **1.8%** 미완 | 옛 100% → 새 **1.8%** | **완주 100%** (획별 [1,1]) | 완주 |
| 5 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.0%** 미완 | 옛 100% 완주 → 새 **1.0%** | **완주 100%** | 완주 |
| 6 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.0%** 미완 | 옛 85.1% → 새 **1.0%** | **완주 100%** | 완주 |
| 7 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.6%** 미완 | 옛 100% 완주 → 새 **1.6%** | **완주 100%** | 완주 |
| 8 | 옛 첫 획 100% → 새 **0%** | 옛 첫 획 100% → 새 **1.7%** 미완 | 옛 100% → 새 **1.7%** | **완주 100%** (획별 [1,1]) | 완주 |
| 9 | 옛 100% 완주 → 새 **0%** | 옛 100% 완주 → 새 **1.0%** 미완 | 옛 100% 완주 → 새 **1.0%** | **완주 100%** | 완주 |
| 10 | 옛 첫 획 100% → 새 **0%** | 옛 첫 획 100% → 새 **2.3%** 미완 | 옛 100% → 새 **2.3%** | **완주 100%** (획별 [1,1]) | 완주 |

- ②의 1.0~2.3%는 시작점을 톡 누를 때 실제로 닿은 **2점(그 손가락이 누른 자리)**뿐이고, 그 뒤 40/60px 평행 드래그로는 **1점도 더 안 채워짐**. ①은 시작점도 안 닿아 **10/10 전부 0%**.
- 오프트랙 안내: ② 40px·60px 실험 중 마우스를 누른 채 확인한 `learnInfo().offTrack=true`, `nextRing.nudge=true` **10/10**. 선 위 추적 중(num 6 45% 지점)은 `offTrack=false`, `nextRing.show=true`, `nudge=false`.
- 탭·제자리 흔들기·끝점 점프(회귀): 시작점 탭만 1.0~2.3%, 제자리 ±1.6px 흔들기 1.0~3.5%, 시작→끝 점프 1.0~2.3% (모두 미완성, 옛 7a와 동등하게 차단).
- ±14px 흔들며 따라쓰기(가이드 선 ±21.5px 안쪽)는 **10/10 완주** — 30개월 아이의 손가락 오차는 허용.
- `780×360`(`test_learn_small.py`): 스테이지 349px → 1단위 3.49px, `startRPx 20.9`, `moveTolPx 18.1`, `guideHalfPx 12.2`. num 3·8: ① 0%, ② 1.1~1.7% 미완, nudge true, ③ 선 위 추적 **완주**(획별 [1], [1,1]). 오류 0.
- 참고: 숫자 6처럼 가는 고리(루프)가 있는 획은 40px 안쪽 평행 경로가 고리의 반대쪽 선을 스치고 지나가는 기하학적 구간이 있어, 그 순간에는 손가락이 실제로 선 위를 지나간 것으로 판정된다(그래도 새 가드 덕에 1.0%에서 더 진행하지 않음). 손가락이 실제로 선을 가로지르지 않는 한 채워지지 않는다.

---

## 4. 회귀 검증 (`test_regression.py`, `test_small_780.py` — 모두 오류 0)

- **자유 색칠 `fairy`**: 목(384,410)·왼어깨(318,402)·오른어깨(450,402) 세 곳 모두 `paintGen` 증가·칠해짐(알파 206~253), 진입 `enter`·`fairy`, `#btnDone` → `complete:color`·`winOverlay`.
- **따라 그리기 `cat`**: 첫 획 추적 → `stepIdx 0→1` 진행, `#btnSkip`으로 완주 `allTraceDone`, `complete:trace` → 색칠 → `#btnDone` → `winOverlay`·`complete:color`.
- **그리기와 색칠하기 `dino`**: Stage1 완주 `complete:trace` → Stage2 → `#btnDone` → `dcFinale true`·`complete:finale`.
- **그리기와 색칠하기 `drocket`**: 위 몸통→창 유리 횡단 획 → 유리 중심 `[0,0,0,0]`(안 칠해짐)·몸통 칠해짐·창 테두리 `[0,0,0,0]` (Phase 7a excl 수정 유지).
- **번호 색칠 `nrocket` 2번**: `numDone [2]`, 유리 중심 `[0,0,0,0]`, 몸통 `rgb(56,189,248,255)`.
- **학습 `num:1`**: 새 엔진으로 정밀 추적 → `completed true`, `voice.evt "complete"`, `startedKeys ["num-kor-1","num-1"]`, 덕킹 복귀 `duckAfter 1`, `done ["num:1"]`, `kd_learn_v1 = {"num:1":true}`.
- **`780×360` 전 모드**: free(소리 버튼 46×46 표시)·trace·drawcolor·number(인트로 후 quad0)·learn(스테이지 349px)·sketch(캐릭터 버튼 숨김·완성 버튼 표시) → 뒤로 홈, 타일 6개.
- `DRAFT_V` 2 유지, `src/index.html` == `index.html` (sha256 동일).

---

## 5. 스크린샷·로그 (`/workspace/tmp-phase7b/`)
- 홈 6타일 3×2: `hub_6tiles_1024x768.png`, `hub_6tiles_780x360.png`
- 자유 그리기: `sketch_drawn_1024x768.png`(크레파스 무지개·빨강 마커·하늘 반짝이·노랑 무늬 4획), `sketch_done_1024x768.png`(★ 완성 축하 카드+꽃가루), `sketch_drawn_780x360.png`, `sketch_done_780x360.png`
- 학습 정확도: `learn_accuracy_1024x768.png`(num 6 선 위 46% 추적 중—다음 점 반짝 링), `learn_offtrack_nudge_1024x768.png`(num 6 선 밖 40px 평행 중—링 확대·발광 + 방향 화살표), `learn_completed_num4_1024x768.png`(4 완성), `learn_accuracy_780x360.png`(8 완성)
- 효과음: `char_sfx_winoverlay_1024x768.png`
- 회귀: `regression_dino_finale_1024x768.png`
- 결과 JSON: `hub_result.json`, `sketch_result.json`, `learn_acc_result.json`, `learn_old_result.json`, `learn_small_result.json`, `char_sfx_result.json`, `regression_result.json`, `small_780_result.json`, `proc_report.json` / 효과음 출처 `downloads/char-audio-sfx/SOURCES.json`
- 테스트 스크립트: `test_hub.py`, `test_sketch.py`, `test_learn_accuracy.py`, `test_learn_old.py`, `test_learn_small.py`, `learn_lib.py`, `test_char_audio.py`, `test_regression.py`, `test_small_780.py`, `make_sfx.py` (모든 실행 `errors: []`)

---

## 6. 남은 위험·미확인
- **실기 iPad/갤럭시 미확인**: 새 효과음 16종이 iPad Safari·Android WebView 스피커에서 실제로 자연스럽게 들리는지(특히 Otomusu 5종의 음색·dB 균형, `rocket`으로 쓴 제트기 굉음이 로켓으로 들리는지, `dino`로 쓴 곰 으르렁이 공룡으로 들리는지)는 실기 청감이 필요하다. 필요하면 해당 키만 교체하면 된다(`CHAR_AUDIO_B64` 한 줄).
- **Otomusu 5종은 CC0가 아님**: 무료·상업 이용 가능·출처 선택이나 AI 생성·편집 자산(재배포 금지)이다. "전부 CC0"가 꼭 필요하면 dino·jelly·snail·rocket·train 5개를 이후 CC0 라이브러리(예: sfxmint 일일 한도 회복 후 `dinosaur-roar-03`, `magic-scifi-rocket-01`, `water-bubble`, `plant-growth`, `steam-train-motion` 등)로 바꾸면 된다 — 나머지 11종은 CC0(실녹음 5 + 제작 6).
- **자유 그리기 저장 없음(의도)**: 브라우저를 새로 고치거나 앱을 닫으면 그린 그림이 사라진다(초안 `DRAFT_KEY`를 공유하지 않기 위함). 원하면 별도 `kd_sketch_v1` 키로 이어 그리기를 붙일 수 있다.
- **자유 그리기의 '콕 채우기'**: 영역이 없어 도구 패널에서 숨겼다(표시 도구 5종). 채우기 도구를 넣으려면 배경 채우기 동작을 새로 정의해야 한다.
- **학습 빠른 스와이프**: 연속 이동이 한 이벤트 24점(≈117px)을 넘거나 커서보다 4점 이상 앞서면 커서가 손가락을 기다린다(막 채워지지 않고 반짝 링이 커서 위치를 안내). 120Hz 코얼레스드 터치에서 체감 확인 권장.
- **소리 길이/루프**: 일부 효과음은 2.2초 상한에서 잘라 페이드아웃했다(jelly·snail·rocket·train·butterfly). 실기에서 너무 길거나 끊겨 들리면 1.5~2.0초로 더 줄일 수 있다.

---

## 7. 배포 기록 (2027-01-01)
- 커밋 **`5dcb3ac`** → `phase5-draw-color` 푸시 완료 (기준 `d96045e`).
- **GitHub Pages** run **`53127422806`** **success** — 라이브 `https://zlaudrhks.github.io/kids-drawing-app/index.html` 내려받은 파일 **685,629B · sha256 `1be2664c2dbcb40159f3153e825b5846f53546e9cb5d96ab4a1fddc66cb6c074`** = 저장소 `index.html`과 일치 확인(`tmp-phase7b/live_pages_index_7b.html`).
- **Android APK** run **`53127424827`** **success** — artifact `kids-drawing-app-phase5b-apk`/prerelease `phase5b-apk`, 자산 `kids-drawing-app-phase5b.apk` **4,089,368B** (2027-01-01T10:46:41Z 갱신; Phase 7a 4,122,978B보다 -33,610B — 효과음 교체로 번들 축소).
- 단일 HTML 사본: `/workspace/downloads/kids-drawing-app-phase7b.html` (685,629B, 저장소 `index.html`과 동일).
