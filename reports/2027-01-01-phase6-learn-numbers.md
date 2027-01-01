# Phase 6 — 학습 모드 1단계 (숫자 1~10 따라쓰기 · '일·이·삼…십' 고정 음성 · iPad 최적화)

- **날짜**: 2027-01-01
- **작성**: 피클
- **대상**: `projects/kids-drawing-app`, 브랜치 `phase5-draw-color`, 기준 커밋 `d724ad2` (Phase 5e 문서 커밋)
- **수정 파일**: `src/index.html` = `index.html` (바이트 동일, 404,784B · 5,584줄 · sha256 `f5161064443ea35ea32904045e3d9ea0cdd058ed7bc8ef2c7a9b2751295fa3ed`)
- **번들 증가**: 297,831B → 404,784B (+106,953B). 내역: 고정 음성 MP3 10개 원본 38,072B → base64 50,776B + 학습 엔진·CSS·HTML 마크업 약 56KB
- **결론**: 구현·헤드리스 검증 완료. **실제 iPad Safari/PWA 실기 확인은 아직 없음**(아래 '남은 위험').

## 1. 무엇을 · 왜

사용자 확정: **숫자 1~10 먼저('일·이·삼…십' 고정 음성)** → 확인 후 한글 ㄱ~ㅎ·영어 A~Z 40자 추가. 주 기기 **iPad 가로(Safari/홈 화면 PWA)**, Android APK는 같은 코드로 자동 빌드.

| 요구 | 구현 위치 (`index.html`) | 내용 |
|---|---|---|
| 고정 음성(Web Audio, TTS 없음) | `:4759` `LEARN_AUDIO_B64`, `:4900~4987` (`learnDecodeAudio`·`stopLearnVoice`·`playLearnVoice`) | `num-1..num-10.mp3`를 base64 data URI로 내장 → `decodeAudioData` 1회 디코딩 후 캐시. `speechSynthesis` 미사용. 첫 터치 `unlockAudio()`(기존) 그대로. 재생 중 BGM `bgmBus`를 0.22배로 덕킹 후 `onended`에 복귀, 연타 시 `stopLearnVoice()`로 이전 음성 즉시 정지 + 세대 토큰으로 늦게 끝난 디코딩 무효화 |
| 홈 5개 타일 | `:2436` `renderHub()`, `:5000` `learnTileHTML()` | 기존 4개 + `123·가·A` 밝은 썸네일 학습 타일(라벨 "배우기") 1개. CSS `:534` `#hubScreen .tile{height:min(64dvh, calc((100vw - 12.6dvh)/4.7))}` → 5개가 한 줄에 꼭 맞음(스크롤 0) |
| 학습 피커 | `:848` `#learnPickScreen`, `:5017` `layoutLearnPick()` | 상단 3탭 `123 숫자`(노랑 활성) · `ㄱㄴㄷ 한글`(민트, 준비 중) · `ABC 영어`(하늘, 준비 중). 숫자 1~10 5×2 그리드, JS가 뷰포트를 계산해 카드 크기 고정 → **무스크롤**(1024×768·780×360 모두 실측 fit). 완료 숫자는 진한 색 채움 + 우상단 ★ 배지 |
| 저장 구조 | `:4747` `LEARN_KEY`, `:4883~4896` (`learnLoadDone`·`learnSaveDone`) | 별도 키 `kd_learn_v1`에 `{"num:1":true,…}`. 깨진 JSON·배열·비객체는 폐기 후 초기화. **`DRAFT_V=2`·드래프트 로더/저장/복원 코드는 한 줄도 수정하지 않음**(`git diff`에서 `const DRAFT_V = 2` 변경 0, 학습 완료 후 `DRAFT_KEY` 값 동일 확인) |
| 획 데이터 | `:4776` `LEARN_NUM_DEFS` | `{ id:"num:1", label:"1", reading:"일", audioKey:"num-1", color, strokes:["M …"] }`, viewBox `0 0 100 100`. 10자 총 **13획**(1·2·3·5·6·7·9 = 1획, 4·8·10 = 2획). `learnSamplePath`(M/L/C/Q/Z) → `learnResample`(1.5단위 균등) → `learnBuildDense` 정규화(중심선 높이 53 → 시각 높이 53+7 = **60%**, 가로·세로 중앙). 이후 한글·영어 40자도 같은 배열에 `{id,label,reading,audioKey,strokes}`로 추가하면 됨 |
| 따라쓰기 엔진 | `:5070~5383` (`learnGlyphMarkup`·`learnPlaceMarkers`·`renderLearnAll`·`onLearnDown/Move/Up`) | 현재 **활성 획만 판정**. 가이드: 흰 halo(stroke 9.38) + 연한 트랙 + 굵은 둥근 구슬 점선(획 굵기 7단위 → 1024×768 스테이지 613px에서 **43px**, 40~56px급). 시작점에 맥박 치는 주황 점 + 진행 방향 셰브론 2개(시범). 활성 획 90% 커버 시 자동 완성(남은 자리 채움), 획 완성마다 다음 획의 시작점으로 점·화살표 이동. **빗나가도 빨간 X·경고음 없이 무반응 + 시작점 1회 강조(`emph`)**. `pointerId` 단일 추적, `getCoalescedEvents()` 사용, `pagehide`/`visibilitychange`/`resize`에서 활성 포인터 해제 |
| 완성 피드백 | `:5236~5280` (`learnReplayTap`·`learnCelebrate`·`completeLearnChar`) | 자동 전환 없음. 글자 1회 바운스(`lgBounce` 0.72s) + 별 팝 + DOM 컨페티 30개 + `sfxWin()` + `"일!"~"십!"` 음성 재생 + `다음 →` 버튼 팝. 완성 후 **글자 탭 = 음성 반복 재생**(`learnReplayTap`, `lgTalk`). 왼쪽 `1 일 🔊` 칩은 언제든 발음 재생. 오른쪽 `다시 쓰기`(↻) / 완성 시 `다음 →`. 10 다음은 **피커 복귀**(완성 ★ 모아 보기), 1~9는 다음 숫자로 |
| 개발 훅 | `:5384` `learnInfoReadOnly()`, `:5527` `window.__kd.learnInfo()` | 읽기 전용: 10자 획 수·점 수, 완료 목록(`done`), 현재 숫자·획 인덱스·획별 커버리지, 완성 여부, 음성 호출/재생 카운트·마지막 키·재생 중 여부, BGM 덕킹 비율, 저장 원문, `draftV`, 스테이지 크기, 현재 획의 점 좌표, 시작점 등 |
| iPad 최적화 | `:530` `phase6-style`, `:541`·`:543`·`:602` safe-area 패딩 | `safe-area-inset-*` 여백(피커·쓰기 화면·뒤로 버튼), `.learn-stage`·`.learn-canvas`·학습 버튼에 `touch-action:none; -webkit-touch-callout:none; user-select:none`, 캔버스는 `devicePixelRatio` 최대 2배(613px 스테이지 → 1226px 버퍼), `prefers-reduced-motion`에서 애니메이션 정지 |

## 2. 근거 — 헤드리스 Chromium 실측 (2027-01-01)

테스트 스크립트·로그·스크린샷: `/workspace/tmp-phase6/` (`test_trace.py`, `test_layout.py`, `test_regress.py`, `test_audio_touch.py`, `logs_test_regress.log`, `logs_test_layout.log`, `logs_test_audio.log`).

### 2.1 홈 · 피커
- **홈 1024×768**: 타일 5개 `drawcolor/trace/free/number/learn` x=22.3..1001.7, `#hubRow1 scrollWidth 1024 = clientWidth 1024` (스크롤 없음). **780×360**: x=10.5..769.5, `scrollWidth 780 = clientWidth 780`.
- **피커 1024×768**: 카드 10장 186.4×240.0, 첫 카드 (18.4,178.5), 마지막 카드 `num:10` right=1005.6 bottom=684.3 (화면 안). `documentElement scrollHeight 768 = clientHeight 768`, grid `scrollHeight 646 = clientHeight 646` → 무스크롤. 탭 3개 x=243.6..780.4, 뒤로 버튼 right=88.6 → 겹침 없음.
- **피커 780×360**: 카드 137.6×143.1, 첫 카드 (28.8,58.2), 마지막 카드 right=751.2 bottom=353.5, 탭 3개 x=242.8..537.1, 뒤로 버튼 right=52.8 → 겹침 없음·전 카드 노출.
- 탭 클릭: 한글 → `learnGrid.hidden=true`, `ㄱㄴㄷ / 한글은 곧 함께 배워요!` 패널, 영어 → `ABC / 영어는 곧 함께 배워요!` 패널. 숫자 탭 복귀 시 그리드 재계산.
- 완료 카드: `num:1`·`num:4`·`num:8`·`num:10` 완료 후 리로드해도 `done` 유지, 카드 `done=true, star=true`(★ 배지) — 스크린샷 `pick_done_reload_1024x768.png`.

### 2.2 따라쓰기 · 음성 (`test_trace.py`, `test_audio_touch.py`)
- 스테이지: 1024×768 → 613×613px (x 205.5..818.5, y 77.5..690.5), DPR2 캔버스 1226px. 780×360 → 349×349px. 좌우 읽기 칩·`다시 쓰기`·`다음 →` 모두 스테이지와 겹침 없음, 화면 안. `--learn-stage` var로 크기 결정.
- 글자 비율: `glyphVisualRatio = 0.600` (중심선 53 + 획굵기 7 = 60%). 굵기 7단위 → 613px 스테이지에서 42.9px.
- 빗나간 터치(스테이지 8%,8%): 커버리지 0 유지, `lastEvent "emph:num:1"`, 경고음 없음(음성 호출 1 그대로).
- 부분 추적(48점 중 26점): 커버리지 0.542 → 손 뗀 뒤 시작점이 첫 미커버 점(idx 26, x56.85 y44.95)으로 이동, 이어 그려 완성.
- 완성(`num:1`): `completed=true`, `storageRaw {"num:1":true}`, 음성 `calls 2 / started 2 / evt "complete"` → 완성 글자 탭 재생 `calls 3 evt "tap"`, `다음 →` 표시. 완성 전 `#btnLearnNext display:none`.
- 다획 숫자: `4`·`8`·`10` 각각 2획 모두 완성(`stroke:num:N:1` → `voice:num-*`), `10` 완성 후 `다음 →` → `screen learnPick`, 10번 카드 ★.
- **CDP 터치 이벤트**(`Input.dispatchTouchEvent`)로 `num:1` 완주 성공 → 마우스·터치 모두 동작.
- **음성 덕킹**: 재생 중 `bgmDuck` 0.226 → 0.22, `onended` 후 0.50→0.71→…→1.0 복귀. `audioState "running"`, `bgmOn true`.
- **연타**: 읽기 칩 3연타 → `calls 4 / started 4`, `playing true`(최신 1개만), 종료 후 `playing false`.
- **pagehide**(추적 중): `activePtr 1→null`, `tracing true→false`, 커버리지 0.375 보존.
- **저장 손상 방어**: `kd_learn_v1`에 `{broken json!!` 넣고 리로드 → 키 삭제·`done []`.
- **초안 무손상**: 학습 전 `DRAFT_KEY`에 넣어 둔 v2 초안이 학습 후에도 바이트 동일, `DRAFT_V=2`, 리로드 후 `draftInfo().v === 2`.

### 2.3 회귀 (`test_regress.py`, 오류 0)
- 홈 5타일 `hubTiles` 정상, 모든 화면 전환 오류 0.
- **따라 그리기(cat)**: 피커 5+5 `fit=true`, 첫 구간 포인터 추적으로 완료(`stepIdx 1`), `#btnSkip`으로 나머지 완료 → `allTraceDone=true`, `celebrating=true`, `doneBtnShown=true`, `#btnDone` → `winOverlay=true`.
- **자유 색칠(fairy)**: 피커 `scrollable=true`(7+6 기존대로), 영역 안 드래그 → `undoOn=true`, `draftInfo v=2 mode=free id=fairy`.
- **그리기와 색칠하기(dino)**: 피커 2+1 `fit=true`, 브러시·색 트레이 표시, 스킵 완주 → Stage 2(`tool crayon`, `mode-color`), 색칠 → `undoOn=true`, `draftInfo v=2 mode=drawcolor`.
- **숫자로 색칠하기(nfish)**: 피커 2+1 `fit=true`, 인트로 후 `activeNum 1`·칩 표시, 표본 경로 드래그로 1번 완성(`numDone [1]`, 다음 번호 2 활성).

## 3. 주요 스크린샷 (`/workspace/tmp-phase6/`)

| 화면 | 파일 |
|---|---|
| 홈 5타일 (iPad 1024×768, DPR2) | `hub_1024x768.png` |
| 홈 5타일 (폰 가로 780×360) | `hub_780x360.png` |
| 학습 피커 숫자 5×2 + 한글/영어 준비 중 탭 (1024×768) | `pick_1024x768.png` |
| 한글 준비 중 패널 / 영어 준비 중 패널 | `pick_soon_ko_1024x768.png`, `pick_soon_en_1024x768.png` |
| 피커 780×360 | `pick_780x360.png` |
| 피커 완료 ★ (1·4·8·10) | `pick_done_1024x768.png`, `pick_done_reload_1024x768.png` |
| 따라쓰기 가이드 1 / 4 / 8 / 10 (1024×768) | `write_1_1024x768.png`, `write_4_1024x768.png`, `write_8_1024x768.png`, `write_10_1024x768.png` |
| 가이드 780×360 | `write_1_780x360.png`, `write_4_780x360.png`, `write_8_780x360.png`, `write_10_780x360.png` |
| 부분 추적(중간 저장 없이 이어쓰기) | `write_1_partial_1024x768.png` |
| 완성(별 팝·컨페티·다음 버튼) | `write_1_done_1024x768.png`, `write_1_done_late_1024x768.png`, `write_1_done_touch_1024x768.png` |
| 완성(4·8·10) | `write_4_done_1024x768.png`, `write_8_done_1024x768.png`, `write_10_done_1024x768.png` |
| `다음 →` 버튼 노출(780×360) | `write_1_nextbtn_780x360.png` |
| 회귀(따라그리기·자유·그리기색칠·숫자색칠) | `regress_trace_cat.png`, `regress_free_fairy.png`, `regress_drawcolor_dino_stage2.png`, `regress_number_nfish.png` |

## 4. 기기 확인

- **확인 환경**: 헤드리스 Chromium(chromium_headless_shell 1260, Playwright) — 뷰포트 1024×768·780×360, DPR 1·2, `has_touch` 컨텍스트에서 CDP 터치 이벤트 포함. 콘솔 오류·`pageerror` 0.
- **미확인**: 실제 iPad(Safari/홈 화면 PWA)와 Android APK 실기. iOS Safari 고유 동작(`env(safe-area-inset-*)` 실제 값, `-webkit-touch-callout`, 홈 인디케이터 스와이프, 오디오 잠금 해제 타이밍, MP3 `decodeAudioData` 호환, 실기 터치감·소리 크기)은 실기에서 확인 필요.

## 5. 남은 위험 · 미확인

- **실기 터치감**: 시작점 반경 12단위(≈73px), 이동 허용 11단위(≈67px), 커버 반경 2.6단위(≈16px), 완성 90%는 헤드리스 시뮬레이션 기준으로 정한 값. iPad에서 30개월 아이 손가락으로 너무 빡빡하거나 헐거우면 상수(`LEARN_START_R`/`LEARN_MOVE_TOL`/`LEARN_STROKE_RATIO`)만 조정하면 됨.
- **음성 자동 재생**: 숫자 카드를 열면 280ms 후 해당 읽기를 자동 재생하고, 완성 시·글자 탭·읽기 칩에서도 재생. 소리 끄기(`sfxOn=false`) 상태에서는 음성도 재생하지 않으며 학습 화면에는 별도 음소거 버튼이 없다(기존 `btnMute`는 그리기 화면 전용).
- **10 다음 동작**: 10 완성 후 `다음 →`는 피커로 복귀(완성 ★ 확인). 1로 순환하지 않음 — 실기 소감에 따라 바꿀 수 있음.
- **BGM 덕킹**: `bgmBus`가 아직 생성되지 않은 상태(첫 소리 이전)면 덕킹은 무동작. 학습 피커에 들어오면 첫 탭으로 `unlockAudio()`→BGM 시작.
- **iPad 회전·리사이즈**: `resize`/`orientationchange`에서 학습 캔버스 크기를 다시 계산하고 추적 중 포인터를 해제(진행 중 반영된 커버리지는 유지).
- **향후 40자 확장**: `LEARN_NUM_DEFS`와 같은 구조로 `LEARN_KO_DEFS`/`LEARN_EN_DEFS`를 추가하고 `setLearnTab`의 준비 중 패널을 그리드로 교체하면 됨. 음성 파일은 같은 base64 표에 추가.

## 6. 배포

- **커밋**: `0239bbf140e2c954ff6e0d7d9a4660c8089e1ebc` (`phase5-draw-color`, 푸시 완료)
- **GitHub Pages**: `https://zlaudrhks.github.io/kids-drawing-app/` — `pages-build-deployment` run [53114814146](https://github.com/zlaudrhks/kids-drawing-app/actions/runs/53114814146) `success`. 배포본을 내려받아 sha256 `f5161064…fa3ed` = 커밋본과 일치 확인(HTTP 200, 404,784B).
- **Android APK**: `Build Android APK (Phase 5b)` run [53114815688](https://github.com/zlaudrhks/kids-drawing-app/actions/runs/53114815688) `success` (1m33s, Capacitor 6 Gradle assembleDebug). 프리릴리스 `phase5b-apk` 자산 `kids-drawing-app-phase5b.apk` 3,907,965B가 2027-01-01 08:45:51Z에 새 빌드로 갱신됨.
