# Phase 8 — 16종 비미부급 원화 생성 · 순수 SVG 벡터 리디자인(자유 색칠·따라 그리기·그리기와 색칠하기 전면 교체)

- **대상**: 브랜치 `phase5-draw-color`, 기준 커밋 `0fb3537`(Phase 7b 배포 기록), 수정 파일 `src/index.html` · `index.html`(루트, 바이트 동일)
- **결과 파일**: `src/index.html` = `index.html` = `/workspace/downloads/kids-drawing-app-phase8.html` (1,085,829 bytes, 5,677줄 · 이전 685,629 bytes / 6,183줄)
- **SHA-256**: `5292c10c5d5f623534041dd070cd8ec1cefa8cbc5cdad5cef11bbf715eedcd5a`
- **합격 기준**: ① 부드러운 터치감 ② 점선 따라 그리기 쉬움 ③ 색칠 안 삐져나감 — Phase 8은 ③(영역 클립·안 번짐)과 ②(새 윤곽을 따르는 점선 단계)를 새 그림에서 다시 확인하는 작업

---

## 1. 나머지 13종 원화 생성 (`/workspace/downloads/svg-redesign-samples/`)

기존 승인 3종(`dino-ref.png`, `cat-ref.png`, `fairy-ref.png`)과 **같은 winning 프롬프트 골격**으로 13종을 추가 생성했습니다.

- 공통 골격: `Flat 2D vector illustration of an adorable chubby ...` + `Toddler picture-book coloring app style like Bimi Boo.` + `Thick smooth uniform rounded dark brown outlines (#4A3728), clean enclosed flat pastel color fills (...), pure solid white background (#FFFFFF), zero gradients, zero shadows, zero texture, zero text, centered with generous white margin.` + 큰 반짝이는 진갈색 눈·흰 하이라이트·핑크 볼터치·미소(사물·바다 캐릭터도 귀여운 얼굴 포함)
- 신규 13종 파일(모두 `downloads/svg-redesign-samples/`): `dog-ref.png`(강아지), `rabbit-ref.png`(토끼), `fish-ref.png`(물고기), `turtle-ref.png`(거북이), `jelly-ref.png`(해파리), `snail-ref.png`(달팽이), `car-ref.png`(자동차), `rocket-ref.png`(로켓), `train-ref.png`(기차), `flower-ref.png`(꽃), `icecream-ref.png`(아이스크림), `rainbow-ref.png`(무지개), `butterfly-ref.png`(나비)
- 16장 전부 `read_file`로 직접 눈 검수(배경 잡음·텍스트·깨진 모양·잘린 테두리 없음). `icecream`·`fairy`는 세로형(864×1152), 나머지 14종은 1024×1024.
- 13종 생성 완료 시점에 `tell_main`으로 중간 보고(경로 목록·상태).

## 2. 16종 원화 → 순수 SVG 벡터 변환 파이프라인 (`/workspace/tmp-phase8/vec2.py`, `gen.py`, `final_gen.py`)

래스터 `<image>` 임베드 없이 **모든 그림을 `<path>` 벡터**로 변환했습니다(OpenCV contour → approxPolyDP → 중점 2차 베지어 `Q` 닫힌 패스, 768 좌표계 정수 반올림).

1. **분류**: 테두리에 연결된 순백을 배경으로 분리, 어두운 픽셀을 잉크(`#4A3728` 계열) 프로토타입으로, 나머지는 색 히스토그램 클러스터(8단위 양자화·병합 22)로 파스텔 팔레트를 추출하고 최근접 프로토타입으로 픽셀 분류.
   - **안티에일리어싱 리본 제거**: 열림(3×3) 후 거리변환 코어 비율 < 0.06 인 얇은 띠 클러스터는 버림.
   - **같은 계열 명암 병합**: 색상차 ≤ 8°, 채도차 ≤ 0.13, 밝기차 ≤ 0.24 인 그늘·하이라이트 클러스터를 큰 클러스터로 병합(아이스크림 소스 그늘, 달팽이 껍데기 그라데이션 등 → 깔끔한 단색 면).
2. **색칠 영역(region)**: 색 클래스별 연결요소에서 **같은 색이 얇은 잉크선만 사이에 두고 이웃**하면(팽창 반경 `ink_w+1` 겹침) 합침(예: 기차 바퀴 살 사이 조각 → 바퀴 하나, 공룡 등 뾰족이 → 한 영역). 합친 뒤 면적 ≥ 220px(흰색 클래스는 ≥ 1000px)만 색칠 영역으로 사용, 미만은 정적 디테일로 베이크.
3. **겹치지 않는 소유권 분할**: 모든 비배경 픽셀(잉크·작은 디테일 포함)을 유클리드 거리변환(EDT)으로 가장 가까운 영역에 배정 → 영역들이 서로 겹치지 않는 분할이 되어 `excl` 없이도 클릭·드래그 색칠이 이웃/얼굴로 번지지 않음. `regions[i].d`는 구멍(hole) 서브패스를 포함(`fill-rule="evenodd"`).
4. **선화 레이어**: 잉크 마스크 전체(외곽선·눈·입·수염 등)를 하나의 `fill="#4A3728" fill-rule="evenodd"` 패스로 벡터화. 화면에서는 항상 최상단(`lineSvg`)에 그려져 어떤 색을 칠해도 굵은 외곽선이 유지됨. 작은 흰 하이라이트·눈 반짝임 등은 `details`(정적 디테일 패스)로 위에 덧그림.
5. **따라그리기 단계(steps)**: 영역 소유권 마스크에서 반지름 `ink_w/2` 침식한 윤곽을 contour → 9px 등간격 폴리라인으로 리샘플.
   - free/trace 13종: 3단계(가장 큰 영역 → 큰 영역 최대 4 → 나머지 상위 4).
   - drawcolor 3종(dino·drocket·dsnail): 큰 부위(면적 ≥ 1400px)만 6단계로 묶음. 작은 볼터치·혀·작은 점은 정적 디테일(선화)로 남겨 얼굴 위에 굵은 추적선이 얹히지 않게 함.
6. **drawcolor 정적 디테일**: 단계 윤곽 주변 밴드(굵기 `1.9×ink_w+4`)를 뺀 **잔여 잉크**(눈·입·뾰족이 안쪽선·발톱 등) + 작은 디테일 패스를 `details`로 구성 → Stage 1에서 베이스 파스텔 위에 얼굴·장식만 먼저 보이고, 아이가 추적한 선이 외곽선이 됨(기존 drawcolor 메커니즘 그대로).

### 2.1 데이터 구조 (`src/index.html:1110` `ART8`)

```
ART8[key] = { i: 선화 path, r: [[파스텔 색, 닫힌 path d], ...], d: [디테일 SVG markup], s: [따라그리기 단계 [폴리라인, ...], ...] }
```

`art8Pic(id, name, cat, scene)`(`:1137`)이 기존 PICTURES 항목(id·name·cat·scene·strokeW·regions[{name,d,base}]·details[]·steps[{paths}])으로 변환합니다. 16종 키: `cat dog rabbit fish turtle jelly car rocket train flower icecream rainbow fairy`(free/trace 13) + `dino drocket dsnail`(drawcolor 3). `drocket`은 `rocket` 원화, `dsnail`은 `snail` 원화를 사용.

### 2.2 엔진 변경점 (기존 엔진 100% 호환 목적의 최소 패치)

| 위치(`src/index.html`) | 변경 |
|---|---|
| `:1110~1155` | 옛 손작도 `PICTURES`(12종)·`FAIRY`·`DINO/ROCKET/SNAIL` 데이터를 `ART8` 벡터 데이터 + `art8Pic` 생성으로 교체. `starD·CL·pd·flowerPts` 헬퍼는 `NUM_PICS`가 쓰므로 유지. 고양이 전용 `CAT_EXCL_D`·`exclPaths` 제거(분할 영역이라 불필요) |
| `:2163` `picThumbInner` | `pic.ink`가 있으면 파스텔 면(`r.base`) + 선화 레이어 + 디테일 썸네일(무거운 stroke 반복 없음) |
| `:2273` `openPick` | free/trace 피커 썸네일을 `"white"` 윤곽선 → `"pastel"` 컬러 썸네일로(홈 타일과 통일) |
| `:2539` `lineMarkupForPic` | `pic.ink`가 있으면 `<path class="inkLayer" fill="#4A3728" fill-rule="evenodd">` + details 그룹, 없으면 기존 region stroke 경로 |
| `:2553` `paintDcBase` / `:2561` `paintDcBaseTo` | region path에 `fill-rule="evenodd"` / `ctx.fill(path,"evenodd")` (구멍 있는 새 영역 경로 정확히 채우기) |
| `:3145` `traceWidth` | 추적 붓 굵기 `max(7,min(15,36/cam.s))` → `max(5,min(9.5,24/cam.s))` — 새 원화 외곽선(768 기준 약 5~7px)에 맞춤 |
| `:1932` `DRAFT_V` / `:1936` `loadDraft` | `DRAFT_V 2→3`, 이전(v1·v2) 초안은 복원하지 않고 폐기(그림 좌표·단계가 달라 어긋남) — 새 초안은 v3로 저장·복원 확인 |
| `:5647` `__kd.picInfo()` | 읽기 전용 진단 훅(regions/steps/hasInk 등) 추가 |
| 그대로 유지 | `trace` 점선·완료 로직(`TRACE_RATIO 0.95`), `drawcolor` Stage1/2·`stepRegions` 마스킹(새 그림은 `stepRegions` 없음 → `dcMaskClipFor`가 null 반환, 겹침 없어 불필요), `number` `NUM_PICS` 3종(nfish·nrocket·nbutterfly) 데이터·로직, `sketch`, `learn`, `CHAR_AUDIO_B64` 16종·BGM(`BGM_EVENTS 204`) |

## 3. 종별 요약 (16종)

| key | 모드 | 색칠 영역 | 따라그리기 step(경로) | path 수(면+선화+디테일) | 데이터 char |
|---|---|---|---|---|---|
| cat | free/trace | 17 | 3(6) | 46 (21+21+4) | 28,795 |
| dog | free/trace | 19 | 3(9) | 47 (20+21+6) | 29,898 |
| rabbit | free/trace | 23 | 3(8) | 58 (31+19+8) | 33,744 |
| fish | free/trace | 20 | 3(7) | 73 (31+28+14) | 25,094 |
| turtle | free/trace | 20 | 3(7) | 78 (27+39+12) | 25,909 |
| jelly | free | 15 | 3(7) | 60 (25+26+9) | 21,202 |
| car | free/trace | 14 | 3(7) | 47 (22+23+2) | 20,693 |
| rocket | free/trace | 19 | 3(7) | 71 (28+27+16) | 24,340 |
| train | free/trace | 29 | 3(8) | 131 (45+79+7) | 42,621 |
| flower | free/trace | 12 | 3(9) | 37 (15+17+5) | 21,730 |
| icecream | free/trace | 7 | 3(6) | 29 (9+15+5) | 17,123 |
| rainbow | free | 19 | 3(9) | 43 (25+16+2) | 21,981 |
| fairy | free | 19 | 3(7) | 80 (23+41+16) | 39,163 |
| dino | drawcolor | 23 | 6(8) | 84 (32+31+21) | 31,471 |
| drocket | drawcolor | 19 | 6(10) | 72 (28+27+17) | 28,674 |
| dsnail | drawcolor | 11 | 6(7) | 50 (20+18+12) | 35,422 |

- `ART8` 데이터 합계 약 448k char. HTML 총 1,085,829 bytes(약 1.04MB) — 목표 1.5MB 이하.
- path 좌표는 768 좌표계 정수(0.5px 이하 오차) + 중점 2차 베지어 스무딩. 이미지(`<img>`)·`<image>` 0개.

## 4. 검증 (`/workspace/tmp-phase8/test_phase8.py`, 결과 `test_out2.log` — 전부 콘솔/페이지 오류 0)

### 4.1 1024×768 (dsf 2, has_touch)
- **hub**: 6타일 `drawcolor·trace·free·number·learn·sketch`, 잘림 0, `picCount 16 / numCount 3 / dcCount 3`, `DRAFT_V 3`.
- **free 피커**: 13종(`fairy cat dog rabbit fish turtle jelly car rocket train flower icecream rainbow`), 타일 SVG 경로 최소 13개, `<img>` 0개(전부 벡터).
- **free 색칠(고양이 17/17 · 요정 19/19 · 강아지 19/19)**: 모든 영역을 `콕 채우기`로 채움 — 17/17, 19/19, 19/19 성공, 채우기 전 빈 상태(`alpha 0`) 전부 확인(이전 영역 채움이 다음 영역에 번지지 않음 = `allBeforeEmpty true`). 크레파스 클립: 영역 안에서 캔버스 밖(24,24)까지 드래그 → 안쪽 `alpha 255`, 바깥 `[0,0,0,0]`, 상단 배경 `[0,0,0,0]`(안 삐져나감).
- **free 13종 전부 열기**: `regions 7~29`, `steps 3`, `hasInk true`, 오류 0.
- **trace 고양이**: 첫 구간(dense 321점)을 실제 드래그로 따라  `stepIdx 0→1`, `stepDone [true,false,false]`, 이후 건너뛰기로 `allTraceDone true`, `stepDone [true,true,true]`, 완료 후 색칠 드래그 → `#btnDone` → `winOverlay true`, `celebrating true`.
- **drawcolor dino / drocket / dsnail**: `steps 6`(dino 경로 8, drocket 10, dsnail 7), dino 첫 구간(dense 487) 실제 드래그 → `stepDone[0] true` → 끝까지 `allTraceDone true`; Stage 2에서 영역 채우기 dino 23/23 · drocket 19/19 · dsnail 11/11; `#btnDone` → `dcFinale true`(dino 피날레 SVG path 21개·배경 씬 존재).
- **number 회귀**: `nfish 16영역·6색·라벨 16`, `nrocket 16·6·16`, `nbutterfly 21·7·21`(기존 유지). `nfish` 열고 1번 칩으로 1번 영역 실제 드래그 → `numDone [1]`, `quadIdx 0`, 활성 사분면 라벨 6개 표시.
- **sketch**: 자유 그리기 2획 → `undoLen 2`, `hasPic false` → 완료 → `winOverlay true`.
- **learn**: 숫자 1 카드 열고 `trace_precise` → `completed true`, `done ["num:1"]`, 완료 음성 `complete`, BGM 덕킹 0.978→1.
- **draft 가드**: 구버전 v2 초안(localStorage) 넣고 고양이 열기 → `draftInfo null`(폐기), 새로 그리면 v3 저장(`v 3, mode free, id cat`), 새로고침 후 복원 시 픽셀 `[135,235,226,219]` 확인.
- **오디오 무변경**: `CHAR_AUDIO_B64` 키 16종 매핑 그대로(`b64Len 183456`), `BGM_EVENTS 204`, `bgmOn` 기본 동작 유지.

### 4.2 780×360 (dsf 2, has_touch)
- hub 6타일 잘림 0, free 피커(`fit false, cols 7` 가로 스크롤 정상), free 요정 진입·drawcolor dino `steps 6` 진입, 오류 0.

## 5. 스크린샷 (`/workspace/tmp-phase8/`)

**After**
- `hub_after_1024x768.png`
- `free_picker_after_1024x768.png`
- `free_cat_start_1024x768.png` / `free_cat_colored_1024x768.png`
- `free_fairy_colored_1024x768.png` / `free_dog_colored_1024x768.png`
- `sample_dino_cat_fairy_1024x768.png`(대표 3종 합성)
- `trace_picker_after_1024x768.png` / `trace_cat_start_1024x768.png` / `trace_cat_done_1024x768.png` / `trace_cat_win_1024x768.png`
- `dc_picker_after_1024x768.png` / `drawcolor_dino_stage1_1024x768.png` / `drawcolor_dino_tracing_1024x768.png` / `drawcolor_dino_stage2_1024x768.png` / `drawcolor_dino_colored_1024x768.png` / `drawcolor_dino_finale_1024x768.png` / `drawcolor_drocket_finale_1024x768.png` / `drawcolor_dsnail_finale_1024x768.png`
- `number_picker_1024x768.png` / `number_nfish_1024x768.png` / `number_nfish_num1_1024x768.png`
- `sketch_1024x768.png` / `learn_picker_1024x768.png` / `learn_num1_1024x768.png`
- `hub_780x360.png` / `free_picker_780x360.png` / `free_fairy_780x360.png` / `drawcolor_dino_780x360.png`

**Before (기준 커밋 0fb3537)**
- `hub_before_1024x768.png` / `free_picker_before_1024x768.png` / `free_fairy_before_1024x768.png`

**벡터 변환 검수 자료**
- `preview.png`, `pv1~4.png`, `q1~q5.png`(원화 vs 파스텔 벡터 vs 라인 페이지 비교), `pv_dino_dc2.png`(drawcolor 레이어), `residual_dbg.png`
- 원화 16장: `/workspace/downloads/svg-redesign-samples/{key}-ref.png`

## 6. 남은 위험 · 미확인

- **실기기 미확인**: 헤드리스 Chromium(1024×768·780×360, dsf2)만 검증. 갤럭시 S24+ / 아이패드 실기·Capacitor APK WebView 확인은 다음 단계.
- **drawcolor 추적 붓 굵기**: 자동 벡터 선화(≈5~7px)에 비해 아이가 따라 그리는 붓 선(≈9.5×1.18=11.2 world)이 다소 굵은 편. `건너뛰기`(자동 완성)는 기본 단색 붓으로 남은 구간을 칠하므로 최종 그림 외곽선이 원화보다 굵게 보임(아이가 실제로 따라 그리면 그 선이 외곽선이 됨 — 기존 drawcolor 설계 그대로).
- **자동 평탄화로 원화와 미세 차이**: 아이스크림 콘 와플 격자 → 단색 콘, 달팽이 껍데기 부드러운 그라데이션 → 노랑·살구 2색, 눈 주변 흰 하이라이트 헤일로는 작은 정적 디테일로 베이크(색칠 불가). 큰 얼굴 요소(눈·반짝임·볼터치·입)는 원화와 동일하게 유지.
- **영역 수**: 기차 29개(바퀴·창문 등)로 가장 많음, 나머지 7~23개. 아주 작은 조각(면적 < 220px)은 색칠 영역이 아니라 정적 디테일(파스텔 고정)로 베이크됨 — 예: 물고기 작은 방울 일부, 해파리 작은 점, 강아지 작은 혀 끝.
- **number 3종(nfish·nrocket·nbutterfly) 미변경**: 요청대로 회귀 검증만 수행(기존 그림·데이터 유지). `butterfly-ref.png`는 16종 원화 세트로 생성했으나 현재 앱 그림에는 사용되지 않음(number 디자인 유지).
- **free/trace 피커 썸네일 변경**: 기존 흰 윤곽선 썸네일 → 원화 파스텔 컬러 썸네일(홈 타일과 통일). 아이 패드 실기에서 색 대비·가독성 확인 권장.
- **STEP_LABELS 빈 객체**: 추적 단계별 이름 표시는 현재 코드에서 사용하지 않아 `{}`로 비움(기능 영향 없음).

## 7. 배포 기록 (2027-01-01)

- **커밋**: `7dac890` (`feat: Phase 8 — 16종 비미부급 원화 생성·순수 SVG 벡터 리디자인…`) → `phase5-draw-color` 푸시 완료 (`0fb3537..7dac890`)
- **GitHub Actions**
  - Pages build & deployment: run **53145944299** — `build success` · `deploy success` · `report-build-status success` (completed success)
  - Build Android APK (Phase 5b): run **53145945666** — `Capacitor 6 · Gradle assembleDebug success` (completed success)
- **APK**: 릴리스 `phase5b-apk` 자산 `kids-drawing-app-phase5b.apk` — **4,266,558 bytes (약 4.07MB)**, 갱신 2027-01-01T13:37:10Z
- **라이브 Pages**: `https://zlaudrhks.github.io/kids-drawing-app/index.html` — 1,085,829 bytes, SHA-256 `5292c10c5d5f623534041dd070cd8ec1cefa8cbc5cdad5cef11bbf715eedcd5a` = 커밋 `7dac890`의 `src/index.html`과 **일치**
- **사본**: `/workspace/downloads/kids-drawing-app-phase8.html` (동일 SHA-256)
