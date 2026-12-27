# ✨ 제미나이 Phase 1 1차 검토 제안서 — 점선 가이드·터치 영역·사운드·완성 피드백

- **작성**: ✨ 제미나이 (UI/UX · 일러스트 · 애니메이션 · 사운드)
- **날짜**: 2026-12-27
- **단계**: Phase 1 1차 검토 — **제안서**
- **상태**: ⚠️ 원본 HTML 미열람 상태에서 `docs/PHASE1-BRIEF.md`의 지시서 라인 번호(`src/index.html:N`)를 근거로 작성한 제안서. 실제 코드 패치는 원본 HTML 열람 후 라인 매칭으로 받아야 함.
- **대상**: 기준 원본 `src/index.html` (Kids Drawing App 3.0, 1,743줄, sha256 `3e88d1f0…5014a4`) · 커밋 `a522748` (`main`)
- **관련 지시서**: `docs/PHASE1-BRIEF.md` **2-A**(점선 가이드 시인성·유아 조작감) · **2-B**(UI/UX 마감)
- **관련 합격 기준**: ② 점선 따라 그리기 쉬움 — `ACCEPTANCE.md` C1·C2·C8·E1·E4

## 1. 제안 요약 (6건)

| # | 제안 | 원본 위치(지시서 기준) | 기대 효과 · 연결 기준 |
|---|---|---|---|
| 1 | `fingerGuide` 역스케일 보정 — `clamp(baseR / zoom, minR, maxR)`, 지름 52~64px 링 + **`여기서 시작`** 배지 | `applyCamera` `src/index.html:915~916`, CSS `:126~129`, 마크업 `:271~275` | 확대 5.5배(`:906`) 때 약 10px까지 작아지는 시작점 손가락이 화면에서 항상 보이게 → **C1** |
| 2 | 미진행 점선은 연회색·정지, 현재 점선은 고대비, 점선 흐름 속도 0.55~0.7배, `prefers-reduced-motion` 존중 | `tick` `:1635~1644`, `@media(prefers-reduced-motion:reduce)` `:199~202` | 지금 할 부분과 다음 부분이 분명해지고 작은 화면(360~430dp)에서 시인성 개선 → **C2·C6** |
| 3 | `<=430px`에서 `.icon-btn`·`.swatch` 최소 48dp 터치 영역(+`::after` 히트 확장), `.tool-btn` 52px | `.icon-btn` `:73` · `@media(max-width:430px)` `:178~183`(`:180`) · `.swatch` `:153` · `.tool-btn` `:139~145` | 30개월 아이 손가락 오터치 감소 → **C8·E4** |
| 4 | `playTone` `AudioContext.resume()` 보장, 단계별 상승음계, 1~2단계 작은 팝 vs 3단계 풀 폭죽 | `playTone` `:769~781`(`:773`) · `sfxStepOk` `:785` · `sfxAllWin` `:786` · `advanceAfterPart` `:1471~1489` | 단계 완료 피드백의 강약 위계 → **E1** |
| 5 | `#winModal` 행동 유도 문구·버튼 위계(높이 56px+, 간격 12px+) | `#winModal` `:316~333` · `.m-btn` `:174~176` | 완성 모달에서 다음 행동이 분명해짐 → **E1** |
| 6 | 따라 그리기 완료 → `bucket` 자동 전환 토스트(1.8초) + `.tool-btn.active` 외곽 링·`aria-pressed` 강조 | `advanceAfterPart` `:1484~1489`(`selectTool("bucket")` `:1487`) · `.tool-btn.active` `:144` · `buildDock` `:1157~1159` | 왜 색칠 도구로 바뀌었는지 아이가 알 수 있게 → **2-B-2** |

## 2. 항목별 메모

### 2-1. `fingerGuide` 역스케일 보정 (2-A-1)
- 원본은 `applyCamera` `:915~916`에서 손가락 크기를 `54/cam.s`px로 정한다. 카메라가 최대 5.5배(`updateCameraTarget` `:906`)까지 확대하면 약 10px까지 작아진다.
- 제안: `clamp(baseR / zoom, minR, maxR)`로 화면상 최소·최대 크기를 보장하고, 지름 52~64px 링 + **`여기서 시작`** 배지를 붙여 시작점임을 알린다.
- 확인 필요: `fingerGuide`는 SVG(`#fingerGuide` `:271~275`)이고 CSS `:126~129`에 크기 54px·`bounce` 애니메이션이 있다. 링·배지는 `guideCanvas` 또는 `fingerGuide` 내부 SVG로 구현.

### 2-2. 점선·화살표 시인성 (2-A-2)
- 제안: 미진행(다른 부분) 점선은 연회색으로 두고 **정지**, 현재 부분 점선은 고대비로 둔다.
- 점선 흐름(`lineDashOffset=-t*42` `:1643`) 속도는 원본의 **0.55~0.7배**로 낮춘다.
- `prefers-reduced-motion:reduce`(`:199~202`)에서는 흐름·애니메이션을 멈춘다.

### 2-3. 버튼 터치 영역 48dp 이상 (2-A-3)
- 원본 `@media(max-width:430px)` `:178~183`에서 `.icon-btn`이 40×46px로 줄어든다(`:180`). `.swatch` 44×44(`:153`), `.tool-btn` min-height 50(`:139`).
- 제안: 430px 이하에서 `.icon-btn`·`.swatch` 최소 48dp, `.tool-btn` 52px. `::after` 히트 확장.
- 확인 필요: `.swatch::after`는 이미 하이라이트 장식(`:156~157`)으로 쓰이고 있어, 히트 확장용 가상 요소를 겹치지 않게 배치해야 한다(`::before` 대체 등).

### 2-4. 사운드·단계 피드백 (2-A-4)
- 원본 `playTone` `:769~781`에 `actx.state==="suspended"`일 때 `actx.resume()` 호출이 이미 있다(`:773`). 다만 Promise 완료를 기다리지 않고 곧바로 소리를 스케줄링하므로, 첫 입력에서 `resume()`이 보장되도록 처리할 것을 제안.
- 단계별 상승음계를 쓴다. 1~2단계 완료는 작은 팝, 3단계 완료는 풀 폭죽으로 강약을 준다(`advanceAfterPart` `:1474`의 `spawnFirework`, `:1476`/`:1482`의 `sfxStepOk`).

### 2-5. `#winModal` 위계 (2-B-1)
- 원본 `#winModal` `:316~333`은 `참 잘했어요!` + `winText` + 2×2 버튼(`계속 칠하기`·`그림 저장`·`그림 고르기`·`다음 그림 ▶`).
- 제안: 행동 유도 문구를 넣고, 버튼 높이 56px+, 버튼 간격 12px+로 위계를 정리한다.

### 2-6. 자동 전환 안내 (2-B-2)
- 따라 그리기 마지막 단계를 마치면 `selectTool("bucket")`(`:1487`)으로 자동 전환된다.
- 제안: 1.8초 토스트로 전환 이유를 알리고, `.tool-btn.active`(`:144`)에 외곽 링을 더하고 `aria-pressed`를 붙여 강조한다(`buildDock` `:1157~1159`에는 아직 `aria-pressed` 없음).

## 3. 기기 확인

- 미확인 — 제안서 단계. 안드로이드 폰 실기(360 / 393 / 412 / 430dp) 확인은 패치·뮤즈 QA 단계에서 수행.

## 4. 남은 위험·미확인

- **원본 HTML 미열람**: 위 라인 번호는 `docs/PHASE1-BRIEF.md` 기준이며, 패치 전 `src/index.html`과 실제 라인 매칭이 필요함.
- `.swatch::after`(`:156~157`) 충돌, `buildDock`(`:1157~1159`)의 `aria-pressed` 부재는 패치 시 함께 정리.
- 시인성 수치(대비, 속도 0.55~0.7배)와 터치 영역 수치는 실기 확인 전까지 제안값.

## 5. 다음 액션

- 원본 HTML(`src/index.html`) 첨부 후 **실제 라인 매칭 패치**를 수령할 예정.
