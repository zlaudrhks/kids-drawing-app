# 2026-12-29 · 피클 · Phase 5b 안내 포인트 축소 · 유휴 손가락 힌트 · 팔레트/건너뛰기 겹침 정리

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` |
| 기준 브랜치 | `phase5-draw-color` `3139675` (그 위 후속 커밋, `main`·이전 브랜치 보존) |
| 수정 파일 | `src/index.html` 3,963 → 4,056줄 · 262,967 B · sha256 `0992951af8e6998519580928c61161f5dd81c17d5e414714789afb6a7916178a` |
| 동기화 | `android-capacitor/www/index.html` · `/workspace/downloads/kids-drawing-app-phase5.html` · `…-phase5-v2.html` (모두 같은 sha256) |
| 스크린샷 | `/workspace/downloads/kids-drawing-app-phase5-hint-screenshots/` 6장 |
| 검증 스크립트 | `/workspace/tmp/phase5b/verify_hint.py` · `verify_cycle.py` (로그 `verify.log`) |

사용자 피드백(2026-12-29 12:00 KST, Phase 5 실기기 스크린샷 `attachments/2026-12-29/1000049153-630fc712dcbe4daaab1e1ab8cd79d38e.jpg`):
`"저 안내 포인트가 너무커서 그림이 안보여 터치를 일정시간동안 안하는 경우 손가락모양으로 가리키고 사라지는 형식으로 나타내면 좋겠어"`

## 2. 원인

1. `/workspace/projects/kids-drawing-app/src/index.html` `drawGuide()`의 `(e)` 블록이 `startRing`(반지름 62/cam.s, 최소 16px)과 `fingerGuide`(74/cam.s, 최소 14px)를 **항상 표시**했다. 두 요소는 `#camera`(scale(cam.s)) 안에 있어 최소값이 그대로 곱해졌다 — 아기 공룡 Stage 1은 `cam.s≈3.95`라 최소 클램프 때문에 링이 화면 57.1px, 손가락이 74px로 커졌고, phase4 스타일의 6px 테두리 + 9px·22px 발광 box-shadow + `::after` 중앙 점 + 1.12배 펄스가 겹쳐 거대한 과녁처럼 보였다.
2. `#dcBrushTray`(세로 6개)와 `#btnSkip`(우하단)이 낮은 가로 화면에서 시각적으로 맞닿았다 — 800×360에서 트레이 하단 296.4px vs 건너뛰기 상단 305.4px(간격 9px), 활성 붓 scale 1.14와 발광 그림자까지 겹쳐 보였다.

## 3. 변경 내용

- **시작/현재 커서 마커 축소 (`placeGuideMarkers()`)** — 화면 기준을 `cam.s`로 나눈 로컬 px로 계산해 어떤 배율에서도 동일: 지름 `20/cam.s`(화면 20px), 테두리 `3/cam.s`(3px), halo `1.2px + 2.8px/cam.s`(옅은 주황 20% 불투명). CSS `#startRing`의 6px 테두리·강한 radial 배경·22px 발광 제거, 펄스는 `scale(.92~1.08)` + opacity(.82~1)로 완화.
  - 측정(844×390): 과녁 지름 **57.1px → 20.2px**(약 35%, 발광 포함 체감 약 90px → 25px). 915×412 20.4px, 800×360 19.9px. 일반 `trace` 고양이(`cam.s≈2.19`)도 20.7px.
- **유휴(idle) 손가락 힌트** — `HINT_IDLE_MS=2500` · `HINT_SHOW_MS=1600` · `HINT_REPEAT_MS=4200` · `HINT_FADE_MS=320`.
  - 진입·터치 직후에는 `display:none`(숨김). 입력이 없으면 2.5초 뒤 현재 `cursorIdx` 앞지점에 손가락(화면 56px, `56/cam.s`)이 페이드 인 + 살짝 튀는 `fingerIn`/`fingerBob` 모션으로 나타나 1.6초 뒤 페이드 아웃 → `display:none`. 계속 입력이 없으면 4.2초 간격으로 다시 짧게 반복.
  - `pointerdown`/`pointermove`/`pointerup`, UI 버튼 탭(`drawScreen pointerdown`)마다 `noteTraceInput()`으로 즉시 숨기고 타이머 리셋. 파트/단계 전환(`advanceAfterPart`)·건너뛰기(`skipPart`) 시 새 커서 기준으로 재무장.
  - 정리: `resetCanvases()` · `finishTrace()` · `leaveDrawCleanup()` · `tick()` 비추적 분기 · `visibilitychange(hidden)` · `pagehide`에서 `hideFingerHint(true)`로 `clearTimeout` 3종 + 클래스 제거. `pointer-events:none` 유지.
  - `TRACE_RATIO=0.95`·2겹 고대비 파랑 점선·주황 진행 구간/화살표·순차 추적 커서 로직은 변경 없음.
- **우하단 팔레트/건너뛰기 겹침** — `#dcBrushTray` `gap .85dvh`·`padding .95dvh .85dvh`, `.dc-brush` `clamp(32px,8.0dvh,52px)`, `#drawScreen.mode-drawcolor #btnSkip` `calc(var(--btn)*.9)`·`right:2.2dvh`·`bottom:1.8dvh`.
  - 측정(간격 = 건너뛰기 상단 − 트레이 하단): 800×360 **9.0 → 24.1px**, 844×390 **22.1 → 37.6px**, 915×412 **26.2 → 43.5px**. 겹침 0.
- `window.__kd.state`에 `hintOn`·`hintPending`·`hintTimers`·`hintDisplay`·`hintShown`·`hintOpacity`·`ringBox`·`fingerBox` 읽기 전용 필드 추가(검증용).

## 4. 검증 (Playwright Chromium, 가로 모바일 844×390 · 915×412 · 800×360)

| 항목 | 결과 |
|---|---|
| ① 진입 직후 | `hintOn=false`, `hintDisplay=none`, 과녁 20.2px, 그림·점선 온전 |
| ② 무터치 3.3초 | `hintOn=true`, `hintShown=true`, 손가락 56px opacity 1, 현재 커서 부근 |
| ③ 약 5.9초(1.6초 표시 종료 후) | `hintOn=false`, `hintDisplay=none`, opacity 0 |
| 반복 주기 | SHOW 2.07s → HIDE 3.66s → SHOW 7.75s → HIDE 9.42s → SHOW 13.59s (844×390) / 동일 패턴 800×360 |
| ④ 터치·드래그 | down 즉시 `hintOn=false`·`display=none`; 드래그 40%에서 `cursorIdx 0→14`, `coverage 0.405`; 뗀 뒤 1.3초 숨김 유지 → 3.6초에 다시 표시; 표시 중 드래그 시 즉시 숨김 |
| 건너뛰기 | 클릭 0.2초 뒤 숨김·타이머 재무장, 3.4초 뒤 새 위치에 표시 |
| 단계 완료 | 공룡 Stage 1 7단계 전체 추적 → `allTraceDone=true`, `hintPending=false`, Stage 2 크레파스 획 `undoOn=true`(1,625ms/98프레임), 콘솔 오류 0 |
| 일반 trace 고양이 | 진입 숨김·20.7px, 3.3초 표시, 6.2초 숨김, 첫 구간 추적 후 다음 단계, 전체 완료·축하 연출 정상 |
| 화면 이탈 | 뒤로 → `hintOn=false`, `hintPending=false` |
| 콘솔 오류 | 844×390 **0건**, 915×412 **0건** |

스크린샷: `01-dc-dino-clean-start.png` · `02-dc-dino-idle-finger-show.png` · `03-dc-dino-idle-finger-hide.png` · `04-trace-cat-clean.png` · `05-dc-dino-idle-finger-show-915x412.png` · `06-trace-cat-idle-finger-915x412.png`.

## 5. 남은 위험·미확인

- 안드로이드 실기기 확인 대기(다크 강제 테마 포함 실제 기기에서 링·손가락 크기 체감, 2.5초/1.6초/4.2초 리듬이 아이에게 적절한지).
- 실기기 스크린샷의 어두운 동심원은 브라우저 강제 다크 변환으로 보이며, 이번 변경은 원인인 요소 크기·발광 자체를 줄인 것 — 실기에서 확인 필요.
- 낮은 화면(360px)에서 24px 간격은 활성 붓 확대(1.14배)와 그림자까지 포함하면 시각적 여유가 10px 안팎.
