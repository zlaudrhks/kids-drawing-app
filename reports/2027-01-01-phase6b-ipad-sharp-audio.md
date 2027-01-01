# Phase 6b — iPad 확대 칼선명(viewBox 직접 줌) · iPad 오디오 3종 수정 · 사용자 피드백 4건

- **날짜**: 2027-01-01
- **작성**: 피클
- **대상**: `projects/kids-drawing-app`, 브랜치 `phase5-draw-color`, 기준 커밋 `b42a239` (Phase 6 배포 기록)
- **수정 파일**: `src/index.html` = `index.html` (바이트 동일, 471,134B · 5,767줄 · sha256 `212bc25ecea20d945df19a083170fef2cb4f5496673e723f51a901dff03e3419`)
- **번들 증가**: 404,784B → 471,134B (+66,350B). 내역: 고유어 음성 MP3 10개 원본 39,800B → base64 53,080B + CSS/HTML/JS 약 13KB
- **결론**: 구현·헤드리스 Chromium(1024×768 DPR2 · 780×360) 검증 완료, 오류 0. **실제 iPad Safari 실기 확인은 아직 없음**(아래 '남은 위험').

## 1. 무엇을 · 왜

| 요구(사용자 피드백) | 구현 위치 (`index.html`) | 내용 |
|---|---|---|
| **확대하면 공룡그림이 흐려**(iPad WebKit GPU 비트맵 확대) | `:2695` `applyCamera()`, `:2765` `syncWinLayers()`, `:2748` `winLayout()`, `:2755` `winBlitPaint()`, `:1019~1020` | `#camera`의 CSS `transform: translate+scale`을 **완전히 제거**. `#baseSvg`·`#lineSvg`는 `viewBox="vx vy vw vh"`(vx=cx−768/(2s), vw=768/s)를 매 프레임 직접 갱신 → 벡터 그대로 확대(칼선명). `#camera` 자손에 scale이 있는 한계를 없앰. 축하 애니메이션 `transform-origin`(view-box)은 `--vbx/--vby`(viewBox origin)를 빼 보정(`:211~214`) |
| **붓 선도 확대 시 뭉개짐** | `:1019~1021`, `:2755`, `:3718~3722`, `:3830~3846` | 권위 버퍼 `paintBuf`를 `BUF_SCALE=3`(2304×2304)로. 화면 캔버스 5장(check·paint·trace·guide·fx)은 모두 **보이는 창 버퍼 `WIN_PX=1536`**(스테이지 실픽셀과 1:1)로 통일하고 `winSetTransform()`(k=WIN_PX/(768/s))으로 1:1 매핑. `paintCanvas`는 창 부분만 `paintBuf`에서 블릿, dirty rect flush는 논리 좌표 그대로. `checkCanvas`(체커)·`fxCanvas`(입자)도 창 버퍼 + 카메라 이동 시 재렌더(`drawChecker` `:4073`, `fxRedrawWindow` `:4303`). undo 스냅샷은 `UNDO_PX=1536`(확대 상태에선 undo 불가 → 메모리 절약). `saveGallery`는 viewBox를 `0 0 768 768`로 원복해 직렬화하고 `paintBuf`를 그림 |
| **iPad에서 소리 안 남(무음·효과음·BGM)** | `:1915` `applyAudioSession()`, `:1940` `unlockAudio()`, `:1923~1938` `ensureAudio()` | ① 초기화·unlock마다 `navigator.audioSession.type="playback"`(iOS/iPadOS 16.4+ 무음 스위치 우회, 미지원·예외는 try/catch로 무해) ② `unlockAudio()`에서 **1샘플 무음 버퍼**(`createBuffer(1,1,22050)`→`start(0)`)를 제스처 콜스택에서 1회 동기 실행(`audioUnlocked` 플래그) ③ `suspended`·**`interrupted`**(Safari 통화/다른 앱) 모두 `resume()` ④ `actx.addEventListener("statechange")`로 `running` 복귀 시 BGM 자동 재개·이탈 시 `bgmResync()` ⑤ 제스처 리스너 `pointerdown·pointerup·touchend·click` 4종 `{capture:true, passive:true}` ⑥ `playTone`·`startScratch`·`playLearnVoiceSeq`도 interrupted 포함 |
| **BGM이 너무 작음** | `:2051`, `:2127~2137` | `BGM_BUS_GAIN` 0.55→**0.85**, 개별 음 멜로디 0.085→0.115(사인 0.042→0.055)·아르페지오 0.036→0.05·베이스 0.05→0.068 → 실효 약 **2.1배**(최대 합성 피크 ≈0.21, 클리핑 없음). 학습 음성 덕킹 0.22배는 유지 |
| **음소거 상태가 한눈에** | `:308~310` CSS, `+:4325` `updateMuteUI()` | `#btnMute.muted`를 회색 → **붉은 분홍 젤리 + 붉은 아이콘**으로 강화, `data-muted="1"` 추가. `localStorage muted=1`이 남아 있으면 드로잉 화면 좌상단 버튼이 붉게 표시 |
| 디버그 진단 | `:5704` `window.__kd.audioDiag()` | 읽기 전용 `{ state, sfxOn, mutedKey, unlocked, audioSessionType, bgmOn, bgmGain, bgmNodes, masterGain, bgmBusGain }`. `state`에도 `viewBox`·`baseViewBox`·`cameraTransform`·`winBoxes`·`muteBtn` 추가 |
| **[추가 피드백] 번호로 색칠하기 그림이 잘려 숨음** | `:1828` `NUM_QUAD_S = 1.65` | 2.0 → **1.65**(화면 768/1.65 = 465.45 단위 창). 사분면(384) 밖으로 **81.5단위 여유**가 생겨 경계에 걸친 부위가 덜 잘림. `NUM_QUADS`·`fillQuadNumber`·`beginNumClip`·완료 판정 로직은 한 줄도 바꾸지 않음. `quadCamTarget`의 `half=SIZE/(2*s)`·`cl` 클램핑 자동 반영 |
| **[추가 피드백] 숫자가 너무 큼** | `:156` `.num-label` | `font:900 46px` → **28px**. 1.65× 확대 시 화면 시각 크기 **46.2 CSS px**(기존 92 CSS px) |
| **[추가 피드백] 학습 숫자: 시작점부터 따라 쓰게** | `:4857` `LEARN_SEQ_AHEAD=5`, `:5475` `onLearnDown`, `:5506` `onLearnMove` | 새 획 커서=첫 미커버 점(=0, 시작점). `pointerdown`은 커서에서 `LEARN_START_R(12단위≈73px)` 이내일 때만 추적 시작 — 중간·끝을 누르면 **채우지 않고** `emph-out` 이벤트 + 시작점 펄스 1회(빨간 X·경고음 없음). `pointermove`는 커서에서 `LEARN_SEQ_AHEAD(5점)`·`nr.best+rad` 이내만 **순차로** 채움 → 획 중간/끝으로 점프해도 바로 칠해지지 않음. 90% 커버 자동 마무리·음성·★ 저장·`다음 →` 흐름 유지 |
| **[추가 피드백] 고유어+한자어 이중 읽기** | `:4871~4886` `LEARN_AUDIO_B64`, `:4889~` `LEARN_NUM_DEFS`, `:5060` `playLearnVoiceSeq`, HTML `learnReadCard` | `num-kor-1..10`(하나~열, 39,800B) base64 내장, 각 항목에 `readingKor`·`audioKorKey` 추가(`audioCount 20`, base64 103,856자). 좌측 읽기 카드를 숫자 아래 **`하나 🔊`·`일 🔊` 버튼 2개**로 분리(1024×768 117×63px, 780×360 76×44px). 탭 시 해당 키만 재생·연타 시 이전 음성/체인 즉시 취소. **열기 자동 재생·완성·완성 글자 탭** 모두 `[고유어 → 220ms 쉼 → 한자어]` 체인(`LEARN_CHAIN_GAP_MS=220`), BGM 덕킹은 체인 마지막 음이 끝난 뒤에만 복귀, 세대 토큰으로 연타·이탈 시 체인 전체 취소. 피커 카드는 `1 / 하나 · 일` 표기 |

## 2. 근거 — 헤드리스 Chromium 실측 (2027-01-01, `/workspace/tmp-phase6b/`)

테스트: `test_phase6b.py`(확대·정합·색칠), `test_small_vp.py`(780×360), `test_audio_6b.py`(오디오), `test_learn_seq.py`(순차 따라쓰기), `test_learn_duo.py`·`test_learn_duo_780.py`(이중 읽기), `compare_sharp.py`(구/신 비교). 모든 로그 `errors: []`.

### 2.1 확대 칼선명·정합 (SVG CTM vs `toClient`, 창 캔버스 box vs 스테이지)

| 화면 | cam.s | viewBox | viewBox폭 × cam.s | CTM 오차(px) | 캔버스 box 오차(px) | `#camera` transform |
|---|---|---|---|---|---|---|
| drawcolor dino 1단계 | 3.9543 | `184.89 40.89 194.22 194.22` | 768.005 | 0.002 | 0.03 | `none` |
| **drawcolor dino 2단계(요청 2.2×)** | **2.2458** | `165.96 87.36 341.97 341.97` | 767.997 | 0.005 | 0.03 | `none` |
| trace cat 첫 구간 | 2.1873 | `208.44 136.44 351.11 351.11` | 767.998 | 0.012 | 0.03 | `none` |
| trace cat 다음 구간 | 2.7398 | `243.85 414.66 280.31 280.31` | 768.004 | 0.015 | 0.03 | `none` |
| number nfish 좌상 구역 | 1.65 | `0.00 0.00 465.45 465.45` | 767.992 | 0.006 | 0.03 | `none` |
| free fairy | 1 | `0.00 0.00 768.00 768.00` | 768.0 | 0 | 0.03 | `none` |
| 780×360 (dino/trace/number) | 3.95/2.25/2.19/1.65 | 동일 | 767.99~768.01 | ≤0.005 | 0.047 | `none` |

- dino 2.2× 지점은 앱 자체 줌 목표가 `2.2458×`라 `768/2.2458 = 341.97`(요청하신 2.2× 기준값 349.09와 같은 공식, 실제 배율만 2.25×). 숫자 모드 인트로 줌인 애니메이션 중간 프레임에서도 `viewBox폭 × cam.s = 768.0` 유지(`animSamples`).
- 추적 시작 링 중심 vs 시작점 `toClient` 오차 **0.06px**(trace cat), 링 지름 20px·손가락 힌트 56px 유지(문서 px 고정).
- 창 캔버스 5장(paint·trace·check·guide·fx) 모두 스테이지와 일치(`boxErr ≤0.047px`), `paintCanvas` 1536·`paintBuf` **2304**·`trace/guide/check/fx` 1536·undo 1536.
- 색칠 정합: dino 2단계 드래그 후 창 버퍼의 해당 영역 `10,274px` 칠해짐(먼 곳 0). number nfish 1번 완성 시 창 버퍼 픽셀 `rgb(139,92,246)` = 팔레트 1번색, `numDone [1]` → 다음 2번 체커보드 시작. free drag 픽셀 stroke 위치 `rgb(159,80,226,255)`, 먼 곳 투명, undo → `undoLen 0`.
- 칼선명(참고): 2.25× 화면 헤드리스 캡처에서 벡터 외곽선 전이폭 중앙값 **2 device px(=1 CSS px, DPR2 안티에일리어싱 한계)**, Laplacian 분산 489. `sharp_old_b42a239.png`와 `sharp_new_phase6b.png`·`sharp_side_by_side_crop.png` 비교 — 단, Chromium은 CSS scale 벡터 레이어도 재래스터화하므로 흐림 차이는 WebKit 실기에서만 드러남(구조적으로 scale을 제거한 것이 핵심).

### 2.2 번호 색칠 1.65× · 라벨 28px
- 1024×768·780×360 모두 `camS 1.65`, `viewBox 0 0 465.45 465.45`, 창 우하 여유 **81.5단위**(화면 약 80px) — 경계에 걸친 그림이 더 보임. 780 캡처에서도 확인.
- `.num-label` 계산 스타일 `28px`(사용자 단위), 화면 시각 크기 **46.2 CSS px**(`28 × 1.65`), 스테이지 안에 깔끔히 들어가 그림을 덮지 않음.

### 2.3 iPad 오디오 (자동재생 정책 있는 기본 Chromium, 제스처 필요)
- 첫 제스처 전: `state: none, unlocked: false, silentBuf 0` → 첫 pointerdown/up 후: `state: running, unlocked: true, bgmOn: true, bgmNodes: 11, bgmGain 0.85, masterGain 0.85, bgmBusGain 0.85`, **무음 버퍼 생성 호출 정확히 1회**(2번째 제스처에서도 1 유지).
- **interrupted 모의**: `state`를 `interrupted`로 바꿔 `statechange` → `bgmResync`(예약 노드 0, 오류 0) → 그 상태에서 pointerdown(제스처)+`resume()`이 `running`으로 돌리자 `statechange`로 BGM 자동 재개(노드 11).
- **suspended 모의**: mute On(`sfxOn false, bgmOn false, mutedKey "1"`) → mute Off인데 `suspended`라 BGM 시작 안 함(`bgmOn false`) → `running` `statechange` → **BGM 자동 재개**(`bgmOn true`, 노드 8).
- **audioSession**: 미지원 환경 `"unsupported"` 무오류 / 스텁 `{type:"auto"}` 주입 시 초기화 직후 `"playback"` / 던지는 getter 주입 시 `"error"`로 안전 처리, 페이지 오류 0.
- **음소거 저장**: `muted=1` 넣고 새로고침 → `sfxOn false, mutedKey "1", bgmOn false`, 버튼 `muted` 클래스·`data-muted 1`·배경 `rgb(255,233,236)→rgb(245,138,160)`(붉은색), 그리기 화면에서 표시. 탭 → `sfxOn true, mutedKey "0", bgmOn true`.
- **학습 음성 덕킹**: 재생 중 `bgmBusGain 0.187~0.209`(0.85×0.22) → 끝나면 `0.85`, `bgmDuck 0.22 → 1.0`.
- BGM 실효 음량: 버스 0.55→0.85(×1.545) × 개별 음 ×1.35~1.39 ≈ **2.1배**, 최대 합성 진폭 ≈0.21(클리핑 여유).

### 2.4 학습 순차 따라쓰기 (`test_learn_seq.py`)
- `num:1`(48점): 중간(24번) 탭 → **cov 0**, `lastEvent "emph-out:num:1"`, `activePtr null`, 음성 호출 변화 없음. 중간→끝 드래그 → cov 0. 끝 탭 → cov 0.
- 시작점 누른 뒤 **한 번에 끝으로 점프** → cov **0.188(9/48점)**, 커서 `startIdx 9` — 끝 지점이 아니라 커서에서 이어진 앞쪽만 채워짐.
- 커서부터 순서대로 그리면 **완주**(`completed true`, `done ["num:1"]`, `storageRaw {"num:1":true}`, 음성 `evt "complete"`, `다음 →` 표시).
- 다획 `num:4`: 1획 완주 → `strokeIdx 1` → 2획 중간 탭 **cov 0**·`emph-out:num:4` → 2획 순서대로 완주(`completed true`, `done ["num:1","num:4"]`).

### 2.5 고유어+한자어 이중 읽기 (`test_learn_duo.py`, `test_learn_duo_780.py`)
- 항목 예: `num:1 → readingKor "하나", audioKorKey "num-kor-1"`, `num:10 → "열"/"num-kor-10"`. `audioCount 20`, base64 103,856자.
- **카드 열기 자동 재생**: `startedKeys ["num-kor-1","num-1"]`, `evt "open"`, 두 시작 간격(1번 종료→2번 시작) **224.5ms**. 덕킹은 체인 내내 0.22 유지 → 둘 다 끝난 뒤 `duck 0.999`, `bus 0.849`.
- **좌측 칩**: `하나` 탭 → `startedKeys ["num-kor-1"]`, `evt "chip-kor"`; `일` 탭 → `["num-1"]`, `evt "chip-hanja"`. 빠르게 하나→일→하나 3연타 → 마지막 1개만 남음(`startedKeys ["num-kor-1"]`).
- **완주 체인**: `num:1` 완성 → `startedKeys ["num-kor-1","num-1"]`, `evt "complete"`, 간격 **218.2ms**, 덕킹 0.22 유지 후 체인 종료 시 `duck 1.0 / bus 0.85`, `chain false`.
- **완성 글자 탭**: `evt "tap"`, `startedKeys ["num-kor-1", …]` 체인 재생. `num:10` 완주 체인 `["num-kor-10","num-10"]`, 최종 `duck 1, bus 0.85, chain false`.
- 레이아웃: 1024×768 칩 `117.1×63px` 2개(터치 타깃 충분), 피커 카드 `하나 · 일` 줄바꿈 없음(overflow 0). 780×360 칩 `75.9×44px`(최소 44px), 카드 텍스트 폭 72.5px/카드 138.1px로 넘침 없음, 좌측 카드 화면 안.

### 2.6 Phase 6 회귀
- 홈 5타일 정상, 학습 피커 → `num:1`·`num:10` 완주 → `다음 →` 피커 복귀·★ 저장·음성 정상, 전 화면 오류 0. `test_phase6b.py`의 dino/trace/number/free/learn 전체 흐름 오류 0.

## 3. 주요 스크린샷 (`/workspace/tmp-phase6b/`)
- 확대 칼선명: `dino_zoom_2_25x_1024x768_dpr2.png`, `dino_zoom_part0_1024x768_dpr2.png`, `dino_stage2_painted_1024x768_dpr2.png`, `trace_cat_zoom_1024x768_dpr2.png`, `trace_cat_part2_1024x768_dpr2.png`, `trace_cat_idle_hint_1024x768_dpr2.png`, `number_nfish_quad0_zoom_1024x768_dpr2.png`, `number_nfish_after_paint_1024x768_dpr2.png`, `free_fairy_painted_1024x768_dpr2.png`, `sharp_side_by_side_crop.png`
- 780×360: `hub_780x360.png`, `dino_zoom_780x360_dpr2.png`, `dino_zoom_part1_780x360_dpr2.png`, `trace_cat_zoom_780x360_dpr2.png`, `number_nfish_780x360_dpr2.png`, `learn_pick_780x360.png`, `learn_open_duo_780x360.png`, `learn_pick_duo_780x360.png`
- 학습: `learn_open_duo_1024x768_dpr2.png`, `learn_num1_completed_duo_1024x768_dpr2.png`, `learn_num10_open_duo_1024x768_dpr2.png`, `learn_num10_completed_duo_1024x768_dpr2.png`, `learn_pick_duo_1024x768_dpr2.png`, `learn_tap_middle_no_fill_1024x768_dpr2.png`, `learn_after_jump_partial_1024x768_dpr2.png`
- 소리: `muted_button_persisted_1024x768_dpr2.png`, `sound_on_button_1024x768_dpr2.png`
- 로그: `logs_phase6b.json`, `logs_small_vp.json`, `logs_audio_6b.json`, `logs_learn_seq.json`, `logs_learn_duo.json`

## 4. 남은 위험 · 미확인 (실기 iPad 확인 권장)
- **iPad Safari 실기 미확인**: 헤드리스 Chromium은 WebKit의 GPU 레이어 흐림을 재현하지 못함. `#camera`의 CSS scale을 없애고 SVG viewBox·창 버퍼로 바꾼 구조가 실기에서 칼선명인지, 확대 애니메이션 중 프레임이 충분한지 확인 필요.
- **iPad 무음 스위치/AudioSession**: `navigator.audioSession.type="playback"`은 iPadOS 16.4+에서만 동작(스텁으로만 검증). 무음 스위치 ON 상태에서 효과음·음성·BGM이 실제로 나는지, 통화·다른 앱 후 interrupted 복귀가 실기에서 되는지 확인 필요. iPadOS 16.3 이하라면 무음 스위치를 켜면 여전히 무음일 수 있음(앱 내 음소거 버튼은 영향을 주지 않음).
- **BGM 체감 음량**: 실효 약 2.1배로 올렸으나 iPad 스피커에서 효과음·학습 음성과 밸런스가 맞는지 실기 확인 필요(필요 시 `BGM_BUS_GAIN`·개별 음 조정).
- **메모리**: `paintBuf` 2304²(21MB)·창 캔버스 5장 1536²(9.4MB×5)·undo 최대 6×1536²(56MB)·피날레 2×2304²(42MB) → 피크 약 160~170MB. iPad 구형(2GB) 실기에서 장시간 사용 시 확인 필요.
- **번호 색칠 1.65×**: 사분면 경계 여유 81.5단위로 늘었지만 화면 가장자리(그림 0/768 쪽)는 스테이지 둥근 모서리에 닿을 수 있음. 색칠 영역 판정(`NUM_QUADS`)은 기존 그대로라 진행·완료 판정 변화 없음(검증 완료).

## 5. 배포 기록 (2027-01-01)
- 커밋 **`af60df2`** → `phase5-draw-color` 푸시 완료 (기준 `b42a239`).
- **GitHub Pages** run `53116842773` **success** — 라이브 `https://zlaudrhks.github.io/kids-drawing-app/` 내려받은 `index.html` 471,134B · sha256 `212bc25ecea20d945df19a083170fef2cb4f5496673e723f51a901dff03e3419` = 저장소 파일과 일치 확인.
- **Android APK** run `53116843958` **success** — artifact `kids-drawing-app-phase5b-apk` / prerelease `phase5b-apk`.
