# Phase 10 — 따라 그리기·숫자로 색칠하기 퀄리티 업그레이드 + 영어 알파벳 한국어 발음(에이·비·씨…) + 대소문자 함께 쓰기(Aa~Zz)

- **대상**: 브랜치 `phase5-draw-color`, 기준 커밋 `8e9b0d9`(Phase 9 배포 기록), 수정 파일 `src/index.html` · `index.html`(루트, 바이트 동일)
- **요청**: `"따라 그리기 이미지도 퀄리티 다른거와 비슷하게 해주고 / 영어는 a의 경우 에이 라고 해야하는데 아 라고 발음해 에이 비 씨 디 이런식으로 하게 끔 해주고 소문자도 같이 쓰게 해줘"` (2027-01-02 09:42 KST)
- **결과 파일**: `src/index.html` = `index.html` = `/workspace/downloads/kids-drawing-app-phase10.html` (**1,324,377 bytes, 5,971줄** · 이전 1,271,665 bytes / 5,907줄, +52,712 bytes)
- **SHA-256**: `ce9327301d101f96699fc8bf2919f978273edadbaae5f80cde0fcd7520b33fac`
- **합격 기준**: ① 부드러운 터치감 ② 점선 따라 그리기 쉬움 ③ 색칠 안 삐져나감 — Phase 10은 ① 따라 그리기·숫자 색칠 그림 품질을 다른 모드(Phase 8 ART8 원화)와 같게, ② 영어 26자가 **대문자→소문자 자동 전환**으로 계속 따라 쓰이며 정확도 규칙 유지, ③ 숫자 색칠이 ART8 원화로 바뀐 뒤에도 번호·라벨·채움이 영역 밖으로 새지 않는지 확인하는 작업입니다.

---

## 1. 숫자로 색칠하기 — Phase 8 `ART8` 벡터 원화로 전면 교체 (`src/index.html:1290` `NUM_PICS`)

기존 `nfish·nrocket·nbutterfly`는 Phase 8에서 빠져 있던 손그림 도형 SVG(`starD`/`CL`/`pd`/`flowerPts`)였습니다. 이를 Phase 8 `ART8` 원화의 **파스텔 면 분할(regions) + `#4A3728` 벡터 선화(ink) + 디테일**로 교체했습니다(래스터 `<img>`/`<image>` 0). `nfish`·`nrocket`은 기존 ART8(물고기·로켓) 그대로, `nbutterfly`는 Phase 8 생성 파이프라인(`/workspace/tmp-phase8/final_gen.py "butterfly:free:nbutterfly"`, 참고 이미지 `downloads/svg-redesign-samples/butterfly-ref.png`)으로 새로 만든 ART8 원화(영역 21·따라그리기 3단계)입니다.

| 그림 | 영역 | 번호(색) | 팔레트 | 라벨(사분면×번호) | 작은 라벨(21px) | 썸네일 라벨 |
|---|---|---|---|---|---|---|
| `nfish` 물고기 | 17 | 1~4 | 1 `#38BDF8` 몸통·방울 / 2 `#FB7185` 지느러미·뺨·입 / 3 `#FBBF24` 배 / 4 `#8B5CF6` 무늬 | **11** | 0 | 4 (`fs` 46·46·46·35) |
| `nrocket` 로켓 | 18 | 1~5 | 1 `#38BDF8` 몸통 / 2 `#FB7185` 콧등·날개·뺨 / 3 `#FB923C` 창 테두리·겉불꽃 / 4 `#FACC15` 속불꽃·별 / 5 `#8B5CF6` 창 유리·점 | **14** | 1 | 5 |
| `nbutterfly` 나비 | 21 | 1~5 | 1 `#A78BFA` 윗날개 / 2 `#2DD4BF` 아랫날개 / 3 `#FB923C` 더듬이·몸통 / 4 `#FB7185` 무늬·뺨 / 5 `#FACC15` 아랫날개 무늬 | **16** | 2 | 5 |

- **번호 영역 선정**: 눈 흰자·하이라이트 같은 흰색 전용 조각(물고기 3개, 로켓 창 반짝임 1개)은 번호에서 제외해 종이 흰색으로 남깁니다. 물고기 눈 흰자·로켓 눈·뺨은 그대로 디테일 레이어로 살아 있습니다.
- **렌더링**(`:2605` `numLineMarkup`, `:2203` `numThumbInner`): `np.ink`가 있으면 ① 선화 `path.inkLayer`(`fill=#4A3728`, `fill-rule=evenodd`) ② `g.detail` ③ 번호 라벨(`class="num-label"`/`num-label sm`)을 그립니다. 구형 그림은 예전 코드 경로 그대로라 다른 숫자 데이터를 건드려도 호환됩니다.
- **썸네일**: 허브 타일·빠른 시작 타일(`opts.color`)은 번호 팔레트 색 + 번호, **숫자 피커**(`color:false`)는 원화 파스텔 바탕색 + 벡터 선화로 자유 색칠·따라 그리기 피커와 같은 밝고 선명한 그림이 됐습니다. 라벨은 `thumbLabels`(번호당 1개, `fs`는 영역 여유에 맞춘 30~46px).
- **번호 라벨 preset** (`labelsPreset`, 생성 스크립트 `/workspace/tmp-phase10/gen_num_pics.py` → `num_labels_plan.json`): 사분면(lt/rt/rb/lb)×번호마다 해당 구역 안쪽 표본의 최대 여유(EDT) 지점에 라벨을 미리 계산해 박았습니다. 아주 작은 조각(면적 < 400 단위², 예: 로켓의 작은 보라 점·창 테두리 얇은 슬리버)은 라벨을 두지 않습니다(체커보드·색 칩이 안내). 서로 겹치지 않도록 EDT 여유 6.5 이상인 후보만, 7~11 단위로 좁은 곳은 `sm`(21px).
  - **겹침 0 실측**: 나타난 모든 라벨의 `getBBox()`(글리프 외곽)에 획 두께 반(헤일로)까지 부풀려 쌍별 교차를 계산 → 3종 모두 **0쌍** (헤일로 없이도 0쌍). 최소 라벨 간격: 물고기 15.7 · 로켓 19.3 · 나비 26.7 단위.
  - **활성 사분면 라벨만 표시**: 구역 q 진행 중 보이는 라벨은 모두 `data-q = q`인 것뿐(실측: 물고기 q0~q3 2/3/3/3개, 로켓 3/4/4/4개, 나비 3/3/5/5개 — 각 구역의 색 칩 번호와 일치). 예외는 로켓 q2의 5번(작은 보라 점이 q2에 걸침)으로 라벨은 q1의 큰 라벨을 쓰므로 확대 시 화면 밖에 있고, 체커보드·칩으로만 안내돼도 완성에 지장이 없음을 아래 완성 검수로 확인했습니다.
- **완성 검수(실제 터치로 3종 끝까지)**: 구역별 활성 번호의 표본을 손가락으로 훑어 칠하는 방식으로 3종 모두 `numAllDone true`·마스코트·`↻ 다시 하기` 표시. 완성 후 페인트 버퍼 픽셀 검사(`__kd.numPaintAudit`, `:5925`)에서 번호별 영역 표본이 팔레트 색으로 칠해진 비율:

| 그림 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| `nfish` | 0.994 | 0.996 | 1.0 | 1.0 | — |
| `nrocket` | 0.996 | 1.0 | 0.982 | 0.964 | 0.919 |
| `nbutterfly` | 0.994 | 0.992 | 1.0 | 1.0 | 1.0 |

(남는 1~8%는 선화 외곽선·경계 픽셀 표본 — 종이 위로 새어 나간 색은 없음)

## 2. 따라 그리기 — 다른 모드와 같은 원화 품질로 (`:2705`, `:3046~3062`, `:4422`, `:515`)

- **파스텔 바탕 원화 위에서 추적**: `openPicture`에서 `mode === "trace"`이면 `paintDcBase(pic)`로 `#baseSvg`에 Phase 8 원화의 파스텔 면을 깐 뒤 그 위에 `#4A3728` 선화(`#lineSvg`)와 점선 가이드를 올립니다. 이전처럼 흰 바탕에 갈색 선만 있는 모습 → 자유 색칠·그리며 색칠처럼 색이 살아있는 그림 위에서 따라 그립니다. 완성하면 `allTraceDone`과 함께 파스텔 색이 그대로 남은 벡터 원화가 되고, 크레파스·콕 채우기·완성 오버레이까지 기존 그대로 이어집니다.
- **귀여운 디테일을 추적 중에도 또렷하게**(`:4422` `updateDetailOpacity`): 따라 그리기 중 디테일(눈 반짝임·뺨·하이라이트) 투명도 `0.5/0.15` → **`0.9/0.6`**, 완성 후 `1`.
- **매끄러운 곡선**: 9px 추적점을 `lineTo`로 그대로 이어 모서리가 각져 보이던 가이드(파란 점선+흰 헤일로)·강조 구간·추적 중인 획·보조 획을 **중간점을 지나는 2차 곡선**(`traceCurveDense` `:3046`, `traceCurvePts` `:3054`)으로 그립니다. 점 배열·판정 로직·`DRAFT_V = 3`·저장 초안 형식은 **변경 없음**(`TRACE_IDS` 10종 저장 호환 유지).
- **피커 썸네일**: 따라 그리기 피커 10종은 이미 `picThumbInner(...,"pastel")` ART8 파스텔 썸네일(래스터 0) — 자유 색칠 피커와 동일 스타일임을 재확인했습니다.

## 3. 영어 26자 음성 — 한국어 발음(에이·비·씨·디…)으로 전면 재생성

- 문제: 기존 `en-*.mp3`는 `speech_text "A!"`, voice `Aoede`(영어) → `"아!"`(0.36s 감탄사)처럼 들렸습니다.
- 새 음성: `speech` 명령, voice **`ko-kr-assistant-3`**(숫자 `num-1..10`, `num-kor-1..10`, 한글 `ko-*`와 같은 밝은 목소리)로 한글 발음을 그대로 읽혔습니다.

| 글자 | 음성 | 글자 | 음성 | 글자 | 음성 | 글자 | 음성 | 글자 | 음성 | 글자 | 음성 | 글자 | 음성 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | 에이 | E | 이 | I | 아이 | M | 엠 | Q | 큐 | U | 유 | Y | 와이 |
| B | 비 | F | 에프 | J | 제이 | N | 엔 | R | 알 | V | 브이 | Z | 제트 |
| C | 씨 | G | 지 | K | 케이 | O | 오 | S | 에스 | W | 더블유 | | |
| D | 디 | H | 에이치 | L | 엘 | P | 피 | T | 티 | X | 엑스 | | |

- **후처리**: 무음 트림(librosa `top_db=35`) → 앞 30ms·뒤 120ms 패드 → 페이드 5/15ms → 피크 −1.5 dBFS 정규화 → **24kHz 모노 40kbps MP3**(libmp3lame) — 기존 파이프라인과 동일(`/workspace/tmp-phase10/build_en_audio.py`).
- **파일**: `/workspace/downloads/learn-audio-en/en-{a..z}.mp3` 26개, 합계 **71,896 bytes**(이전 82,096), 총 11.61초, 평균 0.447초, 최소 0.21(B)·최대 0.88(A). `MANIFEST-en.json` 갱신(`voice ko-kr-assistant-3`, `kind english-alphabet-korean-phonetic`, 파일별 bytes/sha256/duration).
  - 길이: a 0.88 · b 0.21 · c 0.51 · d 0.23 · e 0.34 · f 0.44 · g 0.23 · h 0.86 · i 0.70 · j 0.47 · k 0.35 · l 0.50 · m 0.32 · n 0.35 · o 0.36 · p 0.45 · q 0.32 · r 0.32 · s 0.50 · t 0.29 · u 0.34 · v 0.76 · w 0.62 · x 0.34 · y 0.55 · z 0.37
- **검증**: 26개 최종 파일을 이어 붙여 Whisper(faster-whisper small, `HF_HUB_OFFLINE=1`)로 전사 → `"에이 비 씨 디 이 에프 지 에이치 아이 제이 케이 엘 엔 오 피 큐 알 에스 티 유 브이 더블유 엑스 와이 제트"` (26개 중 25개 그대로, M만 동음 인식 "엔" — 원본 발화·최종 파일 상호상관 0.9926·lag 0으로 같은 오디오). 짧은 단음절(m/n)은 단독 전사가 불안정해 이어 붙인 몽타주로 확인했습니다(`tmp-phase10/whisper_montage_final.txt`).
- **내장**: `LEARN_AUDIO_B64`(`:4756`)의 `en-a`…`en-z` 26키를 새 base64로 교체. 60키 합계 **256,976자**(이전 270,576자, −13,600자). 앱의 `en-*` 재생 경로(`learnVoiceOpenKeys`: 진입 시 1회, 완성 시 1회)는 수정 없이 그대로 새 음성을 씁니다.

## 4. 영어 학습 — 대소문자 함께 쓰기(`Aa~Zz`)

### 4.1 데이터 (`LEARN_EN_DEFS`, `:4868` / 생성 `/workspace/tmp-phase10/gen_learn_en.py`)

- 26항목 `label: "Aa"`…`"Zz"`, `vb:[200,100]`, `desc:true`(g·j·p·q·y). `strokes = [대문자 획들…, 소문자 획들…]` — **한 배열 순서 그대로 추적하면 대문자 완성 후 자동으로 소문자 첫 획으로 커서가 넘어갑니다**(별도 상태·로직 추가 없음).
- **200×100 필기 프레임**(단위는 기존과 같은 개념, viewBox만 가로 2배):
  - 필기선: 위쪽 선 y=20(대문자·올라가는 글자 꼭대기), 가운데 선 y=42(소문자 속높이), 밑선 y=80(굵게 실선), 내림선 y=96(**g·j·p·q·y에만** 소문자 쪽에 점선).
  - 대문자: 중심 x=48, 위 23.5~밑 76.5(획 두께 7의 시각 높이 20~80 = 필기선과 정확히 맞닿음), 가로 최대 68. 기존 대문자 26자 획을 이 상자에 맞춰 균일 변환(비율 유지).
  - 소문자: 중심 x=150. 속높이 글자(a c e m n o r s u v w x z) 45.5~76.5, 올라가는 글자(b d f h k l) 23.5~76.5, t는 29~76.5(아래 훅), 내려가는 글자(g j p q y)는 92.5까지. 가로 124~176 이내.
  - 소문자 필순(교육부 초등 영어 필순 관행): a·d·g·q = ① 동그라미(시계 반대, 위에서 시작) ② 세로획, b·p = ① 세로획 ② 오른쪽 볼, c·o·e = 한 획 곡선(반시계), f·t = ① 세로(훅) ② 가로획, h·n·m = ① 세로 ②(③) 아치, i·j = ① 세로(훅) ② 점, k = ① 세로 ② 위 대각 ③ 아래 대각, r = ① 세로 ② 어깨 곡선, s = 한 획 S 곡선, u = ① 밑 U 곡선 ② 오른쪽 세로, v·w = 한 획, x = ① ↘ ② ↙, y = ① 왼 빗금(밑선까지) ② 긴 오른 빗금(내림선까지), z = 한 획 지그재그, l = 한 획.
  - 점(i·j)은 길이 2.6 단위 짧은 획 → 둥근 캡 두께 7과 합쳐져 동그란 점으로 보입니다(4점).
- **정규화 예외**: `learnBuildDense`(`:4959`)에 `item.vb` 분기 추가 — 200×100 좌표를 그대로 쓰고(`_xform {s:1,tx:0,ty:0}`, `_sw=7`), 다른 모드(숫자·한글)는 기존 정규화 그대로 `_vb {100,100}`.

### 4.2 화면 — 2:1 가로 스테이지, 대문자 왼쪽 · 소문자 오른쪽 (`:515` `phase10-style`, `:5368` `layoutLearnWrite`)

| 화면 | 스테이지(실측) | 단위 px | 읽기 카드 | 버튼 |
|---|---|---|---|---|
| 1024×768 (iPad 가로) | **990×495** (좌 17·상 136.5 원점) | 4.95 (글자 높이 53단위≈262px) | 좌상단(뒤로 버튼 오른쪽) `Aa` + `에이 🔊` 가로 칩 | 우상단 `다시 쓰기` / 완성 후 `다음 →` 나란히 |
| 780×360 (폰 가로) | **698×349** (좌 41·상 5.5) | 3.49 (글자 높이≈185px — Phase 9와 동일) | 좌상단 `Aa` + `에이 🔊` | 우상단 `다시 쓰기` / `다음 →` |

- `#learnScreen[data-tab="en"]`일 때만 `.learn-wrap`을 자유 배치로 바꾸고 `.learn-left/.learn-right`를 스테이지 위 모서리 공간(글자 영역 위쪽 띠)에 띄웁니다. 스테이지는 `min(availW, availH×2)`로 화면을 최대한 채우도록 매번 계산합니다.
- `renderLearnAll`이 글리프 SVG와 방향 화살표 SVG의 `viewBox`를 항목의 `_vb`로 바꿔 주고, 좌표 변환(`learnPt` `:5531`, `renderLearnCanvas`, `learnPlaceMarkers`, `learnInfoReadOnly`)이 모두 `_vb` 기준으로 px↔단위를 환산합니다.
- **가이드 선 그림**: `learnGlyphMarkup`이 영어 항목이면 `learnGuideMarkup`(`:5255`)으로 위·가운데·밑선(내림 글자는 +내림선)을 먼저 넣습니다. 위·가운데 `#C9B8F0` 점선 6·5, 밑선 `#A98BE8` 실선 2.2, 내림선 `#D3C4F6` 점선 3·5.
- **읽기 카드**: 큰 글자 `Aa`, 칩 `에이 🔊`(Phase 9의 `A 🔊` → 한국어 발음 표시, `openLearnNumber` `:5425`), 칩 `aria-label "에이 듣기"`. 피커 카드도 `Aa` / `에이` … `Zz` / `제트`.
- **피커**: 영어 26장 라벨이 두 글자가 되어 `--card-font = w×0.40`(`layoutLearnPick` `:5230`). 1024×768 **7×4** 카드 129.2×151.0px, 780×360 **9×3** 카드 77.6×93.1px — 둘 다 스크롤 없음·화면 밖 카드 0·라벨 넘침 0.
- **정확도 규칙 유지**: `LEARN_START_R 6`, `LEARN_MOVE_TOL 5.2`, `LEARN_COVER_R 1.8`, `LEARN_STEP_PTS 3`, `LEARN_AHEAD_PTS 4`, `LEARN_JUMP_MAX 24`, `LEARN_STROKE_RATIO 0.9`, 빨간 X 없음·반짝 링 안내만. `kd_learn_v1` 키(`en:a`…)와 `DRAFT_V 3` 무변.

## 5. 검증 (헤드리스 Chromium 125 · 1024×768 & 780×360 · `device_scale_factor 2` · 콘솔/페이지 오류 **0**)

스크립트 `/workspace/tmp-phase10/test_phase10.py`(부 `num`·`trace`·`en`·`reg`·`p780`, 라이브러리 `learn_lib10.py`), 결과 JSON `phase10_num.json`·`phase10_trace.json`·`phase10_en.json`·`phase10_reg.json`·`phase10_p780.json`. 테스트 대상 = 최종 `src/index.html`과 바이트 동일한 `tmp-phase10/index_test.html`.

### 5.1 숫자로 색칠하기 (`num`)
- 피커 3장(물고기·로켓·나비) 파스텔 ART8, 래스터 요소 0. 허브 타일도 ART8 번호 원화로 통일.
- 라벨: 11 / 14(작은 라벨 1) / 16(작은 라벨 2), **겹침 0쌍(헤일로 포함·제외 모두)**.
- 구역별 표시: 활성 구역 라벨만(위 1번 표 참조), 색 칩과 번호 일치, 첫 구역에서 체커보드가 해당 번호 합집합(물고기 방울 포함)을 덮음.
- 실제 터치로 3종 끝까지 완성: `numAllDone true`, `mascotShown true`, `numReplayShown true`, 채움 비율 0.92~1.0. 콘솔 오류 0.

### 5.2 따라 그리기 (`trace`) — cat·dog·rocket
| 항목 | cat | dog | rocket |
|---|---|---|---|
| 파스텔 바탕 경로(`baseSvgPaths`) | 17 | 19 | 19 |
| 선화 `path.inkLayer` | 1 | 1 | 1 |
| 디테일 투명도(추적 중 → 완성) | 0.9 → 1 | 0.9 → 1 | 0.9 → 1 |
| 첫 구간 절반 실제 드래그 → `coverage` | 0.5 | 0.5 | 0.5 |
| 건너뛰기로 완성 → `allTraceDone` / `celebrating` / `tool` | true / true / crayon | true / true / crayon | true / true / crayon |
| 래스터 `<img>/<image>` | 0 | 0 | 0 |

### 5.3 영어 26쌍 `Aa~Zz` — 전부 실제 획 위 드래그로 완주 (`en`)
- `trace_precise`(획 시작점→중심선 점마다 실제 마우스 이동)로 26쌍 **모두 `completed true`**, 모든 획 `strokeCoverage 1`.
- **대문자 → 소문자 자동 전환**: 각 획을 시작한 점의 x좌표를 기록 — 26쌍 전부 `대문자(x<100)…` 뒤에 `소문자(x>100)…` 순서(예: Aa `UUULL`, Ee `UUUUL`, Mm `UUUULLL`, Kk `UUULLL`, Zz `UL`). 대문자 마지막 획이 끝나면 커서·방향 화살표가 곧바로 소문자 첫 획으로 넘어가고, 소문자 마지막 획에서 완성(별 팝·색종이·`에이!` 재생·`다음 →` 표시)으로 이어집니다.
- **획 수**: Aa5 Bb5 Cc2 Dd4 Ee5 Ff5 Gg4 Hh5 Ii3 Jj3 Kk6 Ll2 Mm7 Nn5 Oo2 Pp4 Qq4 Rr5 Ss2 Tt4 Uu3 Vv2 Ww5 Xx4 Yy5 Zz2 — 합계 **104획**(대문자 57 + 소문자 47), 전 학습 합계 `allTotalStrokes 150`.
- **탭은 완성하지 않음**: a·b·g·i·j·m·q·w·y·z에서 시작점만 톡 → `completed false`, `curCoverage 0.011~0.049`(내려놓은 2점뿐). i·j의 **점 획**도 톡(2/4점=0.5)으로는 완성되지 않고 선을 그어야 완성됩니다.
- **선 밖 40px 차단**: a·m·w·z·g에서 시작점을 누른 뒤 선과 40px 평행 이동 → `completed false`, 커버리지 시작점 2점뿐(0.010~0.030), 도중 `offTrack true`·`nextRing.nudge true`(빨간 X 없음). 선 밖에서만 드래그는 0.000.
- **음성**: 26쌍 모두 진입 시 `["en-x"]` 시작 → 완성 시 `"complete"`·`["en-x"]` 다시 시작, mp3 26개 모두 디코딩. 읽기 카드 `Aa` / 칩 `에이 🔊`.
- **저장**: 완료 후 `kd_learn_v1`에 `en:a`…`en:z` 26키, `Zz` 다음 `다음 →` → 영어 피커 복귀(26장 별). 새로고침 후에도 26키 복원.
- **780×360**: Aa·Gg 완주 ✓, 스테이지 698×349·겹침 0(카드↔뒤로·버튼·글리프, 버튼↔뒤로·글리프 모두 0면적; 완성 후 `다시 쓰기`+`다음` 나란히도 서로 0겹침·화면 밖 0).

### 5.4 회귀 (`reg`, 1024×768)
- **허브**: 6타일(`drawcolor·trace·free·number·learn·sketch`), 잘림 0, `picCount 16 / numCount 3 / dcCount 3 / DRAFT_V 3`.
- **학습 숫자 1~10**: 10자 전부 완주·완성, viewBox 100×100·스테이지 613×613 유지, `하나/일` 2칩 유지, 음성 `num-kor-N`→`num-N` 체인 유지.
- **학습 한글 ㄱ~ㅎ**: 14자 전부 완주·완성, 가이드 선 0개(영어 전용), 음성 `ko-*` 유지.
- **자유 색칠 고양이**: 17/17 영역 콕 채우기, 완성 → `winOverlay true`.
- **그리기와 색칠하기 공룡**: 첫 구간 추적 → `stepDone[0] true`, 건너뛰기 → 6단계 완료, 콕 채우기 23/23, `dcFinale true`. (추적 가이드 곡선 보정은 그리며 색칠에도 같이 적용)
- **자유 그리기**: 2획 → `undoLen 2`, 도구 5·색 11, `winOverlay true`.
- **오디오**: `CHAR_AUDIO_B64` 16키 `b64Len 183,456` 무변, `bgmEvents 204`.
- **저장 복원**: `kd_learn_v1`에 `num:1, ko:g, en:a, en:z, bogus:1` 심고 새로고침 → 유효 4키만 복원(`doneCount 4`), `DRAFT_V 3`.

### 5.5 780×360 (`p780`)
- 피커: 숫자 5×2 · 한글 7×2 · 영어 9×3 모두 `scrollH == clientH`, `scrollW == clientW`, 화면 밖 카드 0.
- 영어 Aa/Gg 완주 ✓, `.learn-left/.learn-right` ↔ 뒤로 버튼·글리프 겹침 0.
- 따라 그리기 cat: `baseSvgPaths 17` 파스텔 바탕 유지, 완성까지 정상.
- 숫자로 색칠 나비 q0: 보이는 라벨 `1·3·4` 모두 `data-q 0`, 칩 `1(활성)·3·4`와 일치.

## 6. 스크린샷 (`/workspace/tmp-phase10/`)

- 숫자: `phase10_hub_1024x768.png`(허브 새 물고기 타일) · `number_picker_1024x768.png` · `number_picker_780x360.png` · `number_nfish_1024x768.png`(=`number_nfish_intro_1024x768.png`) · `number_nfish_q0_1024x768.png` · `number_nfish_complete_1024x768.png` · `number_nrocket_intro_1024x768.png` · `number_nbutterfly_intro_1024x768.png` · `number_nbutterfly_q0_780x360.png`
- 따라 그리기: `trace_picker_1024x768.png` · `trace_cat_active_1024x768.png` · `trace_cat_mid_1024x768.png`(첫 구간 50% 추적) · `trace_cat_done_1024x768.png` · `trace_cat_colored_1024x768.png` · `trace_cat_active_780x360.png` · `trace_cat_done_780x360.png`
- 영어: `learn_en_picker_1024x768.png` · `learn_en_Aa_writing_1024x768.png` · `learn_en_Aa_tracing_1024x768.png` · `learn_en_Aa_completed_1024x768.png` · `learn_en_g_writing_1024x768.png` · `learn_en_g_descender_1024x768.png`(=g_writing) · `learn_en_g_completed_1024x768.png` · `en_Aa_completed_settled_1024x768.png` · `learn_en_picker_780x360.png` · `learn_en_Aa_writing_780x360.png` · `learn_en_Aa_completed_780x360.png` · `en_Aa_completed_settled_780x360.png` · `learn_en_g_writing_780x360.png` · `learn_en_Ii_completed_1024x768.png`
- 전/후 비교(Phase 8/9 산출물 복사): `before_number_picker_1024x768.png` · `before_trace_cat_1024x768.png` · `before_learn_en_A_1024x768.png` · `before_learn_en_picker_1024x768.png`
- 검수 시트: `learn_en_preview.png`(Aa~Uu) · `learn_en_preview_tail.png`(Vv~Zz) · `num_preview.png`

## 7. 남은 위험 · 미확인

- **실기기 미확인**: 헤드리스 Chromium만 검증. 아이패드(iPadOS Safari/WebView)·갤럭시 S24+ APK에서 새 대소문자 화면(2:1 스테이지·상단 칩/버튼), 따라 그리기 파스텔 바탕, 숫자 ART8 색칠 반응과 **새 영어 음성(ko-kr-assistant-3 "에이…제트")의 실제 발음·음량**은 실기 확인이 필요합니다.
- **아이패드 글자 크기**: 2:1 가로 스테이지로 바뀌면서 1024×768에서 글자 높이가 325px → 약 262px(단위 6.13 → 4.95px)로 약 20% 작아졌습니다(780×360 폰 가로는 185px로 동일). 화면을 가로 가득 채우기 위한 교환이며 두 글자를 함께 보여 주기 위한 최소 축소입니다. 실기에서 더 크게가 필요하면 스테이지 좌우 여백을 줄이는 추가 조정이 가능합니다.
- **겹침 안내(로켓 q2의 5번)**: 5번은 창 유리(큰 영역, q1)와 작은 점(q2)에 있어, q2에서는 라벨 대신 색 칩과 체커보드만 보입니다(완성에는 문제 없음 — 5번 채움 0.919 확인).
- **소문자 모양 해석**: 필순·모양은 교육부 초등 영어 필기 관행(인쇄체 단일층 a·g, 점 i·j 분리)을 따랐습니다. z의 사선·y의 두 번째 빗금이 내림선까지 내려가는 형태 등 세부 모양은 교재에 따라 다를 수 있어 아이 실제 쓰기 습관과 맞는지 부모님 확인이 좋습니다.
- **M 음성 전사**: Whisper가 M만 "엔"으로 인식했지만 원본 발화·최종 파일 상호상관 0.9926으로 같은 오디오이며, 몽타주 전사에서는 M을 "엘 엔"으로 들었습니다(자동 전사의 한계). 실기 음량·발음 청취 확인 권장.
- **영어 피커 글자 크기**: 카드 라벨이 `Aa` 두 글자가 되어 `--card-font`를 0.40×폭으로 줄였습니다(1024에서 51.7px, 780에서 31px). 카드 안 넘침은 0이지만 Phase 9(64.6px)보다는 작습니다.
- **따라 그리기 저장 초안**: 파스텔 바탕은 열 때마다 `paintDcBase(pic)`로 다시 그리므로 초안 저장 데이터 구조는 바뀌지 않았습니다(`DRAFT_V 3`).

## 8. 배포 기록 (2027-01-02)

- **커밋**: `635da3d` (`feat: Phase 10 — 따라그리기·숫자 색칠 퀄리티 업그레이드 + 영어 한국어 발음(에이·비·씨…) + 대소문자 함께 쓰기(Aa~Zz)`) → `phase5-draw-color` 푸시 완료 (`8e9b0d9..635da3d`)
- **GitHub Actions**
  - Pages build & deployment: run **53231308811** — completed **success** (2027-01-02T01:44:52Z → 01:45:14Z)
  - Build Android APK (Phase 5b): run **53231310255** — `Capacitor 6 · Gradle assembleDebug` completed **success** (2027-01-02T01:44:53Z → 01:46:51Z)
- **APK**: 릴리스 `phase5b-apk` 자산 `kids-drawing-app-phase5b.apk` — **4,403,132 bytes (약 4.20MB)**, 갱신 2027-01-02T01:46:47Z (Phase 9 4,384,689 bytes → +18,443)
- **라이브 Pages**: `https://zlaudrhks.github.io/kids-drawing-app/index.html` — 1,324,377 bytes, SHA-256 `ce9327301d101f96699fc8bf2919f978273edadbaae5f80cde0fcd7520b33fac` = 커밋 `635da3d`의 `src/index.html`·`/workspace/downloads/kids-drawing-app-phase10.html`과 **일치**
- **사본**: `/workspace/downloads/kids-drawing-app-phase10.html` (동일 SHA-256)
