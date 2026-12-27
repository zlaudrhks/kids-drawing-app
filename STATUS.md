# 📌 TF 공용 현황판 — 이현이 그리기 앱

> 갱신 담당: 피클 · 최종 갱신: 2026-12-27

## 지금 단계

- **Phase 1 — 고양이(`cat`) 1종 완성** (합격 기준 3가지 충족까지 집중)
- 합격 후: 그림 11종 확장 → 숫자 → 한글 → 영어 (자세한 순서는 [README](README.md) 로드맵)
- **우선 기기**: 안드로이드 폰 (사용자 확정)
- **기준 원본**: [`src/index.html`](src/index.html) — Kids Drawing App 3.0, 1,743줄, 90,017 bytes, sha256 `3e88d1f0…5014a4` (2026-12-27, 수정 금지)
- **합격 기준**(사용자 원문 `"3은 부드러운 터치감, 점섬 따라 그리기 쉬움, 색칠 안삐져나감"`): [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)

## 진행 현황

| 항목 | 상태 | 비고 |
|---|---|---|
| 초기 문서·지시서 작성 | ✅ 완료 | README · STATUS · ACCEPTANCE · PHASE1-BRIEF · reports 규칙 |
| GitHub 원격 저장소·푸시 | ✅ 완료 | [zlaudrhks/kids-drawing-app](https://github.com/zlaudrhks/kids-drawing-app) (**private**) — `main` 브랜치 푸시 완료 (초기 세팅 커밋 `32570bf`, 2026-12-27 20:27 KST) |
| Issue #1 생성 | ✅ 완료 | [#1 [Phase 1] 고양이 1종 완성 — 부드러운 터치 · 쉬운 따라그리기 · 안 삐져나가는 색칠](https://github.com/zlaudrhks/kids-drawing-app/issues/1) |
| 1차 AI 검토 보고서 반영 | ✅ 완료 | 클로드(착수 전 기술 검토) · 제미나이(UI 제안서) 보고서 2건 커밋 + `PHASE1-BRIEF.md` 1-A/1-B · `ACCEPTANCE.md` 정량 기준 반영 (2026-12-27) |
| 고양이 1종 수정 (클로드·제미나이) | ⏳ 원본 반영 수정본 대기 | 두 AI 모두 원본 HTML 미열람 상태의 1차 검토 완료 → 원본 기준 라인 매칭 패치·수정본 제출 대기 |
| 뮤즈 QA 비교 검토 | 🔲 대기 | ACCEPTANCE 체크리스트로 원본 대비 비교 |

## AI 역할별 상태

| AI | 역할 | 이번 단계 할 일 | 상태 | 최근 보고서 |
|---|---|---|---|---|
| 🎯 **피클** | 총괄 PM | 저장소·초기 문서 세팅, 작업 지시서 작성, 제출 검토·병합, 이 현황판 갱신 | 초기 세팅·Issue #1 등록·1차 검토 보고서 2건 반영 완료 / 클로드·제미나이 원본 반영 수정본 대기 | [claude-phase1-review](reports/2026-12-27-claude-phase1-review.md) · [gemini-phase1-ui-plan](reports/2026-12-27-gemini-phase1-ui-plan.md) (반영) |
| 🧠 **클로드** | 그리기 엔진 · 터치 · 마스킹 · 구조 개선 | `PHASE1-BRIEF.md` 1-A(부드러운 터치감) · 1-B(점선 따라 그리기 쉬움) · 1-C(색칠 안 삐져나감) | 🧠 1차 기술 검토 완료(원본 미열람) → 원본 반영 수정본 대기 | [2026-12-27-claude-phase1-review.md](reports/2026-12-27-claude-phase1-review.md) — 보완점 4가지 |
| ✨ **제미나이** | UI/UX · 일러스트 · 애니메이션 · 사운드 | `PHASE1-BRIEF.md` 2-A(점선 가이드 시인성·유아 조작감) · 2-B(UI/UX 마감) | ✨ 1차 UI 제안서 완료(원본 미열람) → 라인 매칭 패치 대기 | [2026-12-27-gemini-phase1-ui-plan.md](reports/2026-12-27-gemini-phase1-ui-plan.md) — 제안 6건 |
| 🔎 **뮤즈** | 기준 원본 제공 · QA 검토 | `ACCEPTANCE.md` 3기준으로 원본 vs 개선본 비교 검증 (`PHASE1-BRIEF.md` 3) | ⏳ QA 요청 대기 | 없음 |

## 최근 코드 분석 요약 (`src/index.html` 원본 기준)

- **형태**: 외부 의존성 없는 단일 HTML. `<style>` `:9~203`, 마크업 `:204~360`, `<script>` `:362~1741`. 그림 12종 데이터 `PICTURES` `:393~700`(고양이 `cat` `:394~441` — 영역 7개 `:396~402`, 따라 그리기 3단계 `:405~407`), 단계 이름 `STEP_LABELS.cat = 머리 → 몸통 → 꼬리` `:709`.
- **캔버스 4장** `:265~270` — `paintCanvas`(색칠) · `traceCanvas`(따라 그린 선) · `guideCanvas`(점선·화살표 가이드) · `fxCanvas`(반짝이), 모두 768×768. 카메라(`#camera` `:92`)가 현재 부분을 최대 5.5배 자동 확대(`updateCameraTarget` `:901~910`).
- **① 부드러운 터치감**
  - 크레파스: 질감 `crayonNoise`(40×40, `:1340~1350`)를 7px 간격으로 반복 `drawImage`(`drawSegment` `:1392~1398`) — `pointermove`마다 수십 회 호출.
  - 붓: 같은 획 2회 stroke(`:1379~1381`). 반짝이: `shadowBlur=16`(`:1382~1386`).
  - `pointermove` `:1558~1582`: 이벤트당 점 1개, `getCoalescedEvents()` 미사용.
- **② 점선 따라 그리기 쉬움**
  - `checkAdvance` `:1464~1470`: 덮은 비율 **95%** 이상이어야 다음 단계(`:1468`).
  - `markNear` `:1452~1455` `best±4`(±36px), `markBetween` `:1457~1461` 14점(≈126px) 초과 점프 무시(`:1458`).
  - 시작 허용 반경 `max(16, 92/cam.s)`(`:1510`), 이동 허용 반경 `max(13, 64/cam.s)`(`:1563`) — 확대 배율이 커지면 화면상 좁아짐. 이탈 시 `guideBoost=1`만(`:1519`, `:1570`).
- **③ 색칠 안 삐져나감**
  - `hitRegion` `:1357~1362`이 `regions` 배열 순서로 첫 일치 영역 반환(고양이: 방울→귀 안쪽→배→머리→몸→꼬리, `:396~402`) — 겹치는 부분은 먼저 나온 영역이 차지.
  - 크레파스·붓은 `pointerdown` 때 잡은 `activeRegion`으로 `ctx.clip(regionPaths[...])`(`:1376~1377`, `:1546~1549`). 콕콕은 clip 후 `fillRect`(`:1522~1535`).
  - 도장은 **클리핑 없음**(`:1537~1543`), 반짝이·거울·지우개도 영역 클리핑 없음.
- **UI/터치 영역**: `.icon-btn` 44×48, 430px 이하 **40×46**(`:73`, `:180`), `.swatch` 44×44(`:153`), `.stage-btn` 54×54(`:103`), `.tool-btn` min-height 50(`:139`) — 48dp 미만 후보 존재.

## 1차 AI 검토 핵심 (2026-12-27 · 원본 HTML 미열람 상태)

- **🧠 클로드 — 착수 전 기술 검토** · [보고서](reports/2026-12-27-claude-phase1-review.md)
  1. 75% 완화 시 **빈 구멍 위험** → `checkAdvance`(`:1464~1470`)에 **"연속 미커버 구간 길이 상한"** 조건 병행 필수
  2. `getCoalescedEvents()`는 처리할 점을 늘림 → **크레파스 `drawImage` 비용 절감이 선행**
  3. `shadowBlur`·반복 `drawImage`가 병목인지 **수정 전 프레임 시간(ms) 계측** 후 비교
  4. 합격 기준 **정량화** (예: 도움 없이 고양이 1단계 3회 중 2회 이상 완료)
- **✨ 제미나이 — UI 제안서** · [보고서](reports/2026-12-27-gemini-phase1-ui-plan.md)
  - `fingerGuide` 역스케일 보정(`clamp(baseR / zoom, minR, maxR)`, 지름 52~64px 링 + `여기서 시작` 배지)
  - 미진행 점선 연회색 정지 vs 현재 점선 고대비, 속도 0.55~0.7배, `prefers-reduced-motion` 존중
  - `<=430px` `.icon-btn`·`.swatch` 최소 48dp(+`::after` 히트 확장), `.tool-btn` 52px
  - `playTone` `AudioContext.resume()` 보장, 단계별 상승음계, 1~2단계 작은 팝 vs 3단계 풀 폭죽
  - `#winModal` 행동 유도 문구·버튼 위계(56px+, 간격 12px+)
  - 따라 그리기 완료 → `bucket` 자동 전환 토스트(1.8초) + `.tool-btn.active` 외곽 링·`aria-pressed` 강조

## 다음 액션

1. ✅ **(피클·사용자)** private 저장소 [`zlaudrhks/kids-drawing-app`](https://github.com/zlaudrhks/kids-drawing-app) 연동 · `main` 원격 푸시 · [Issue #1](https://github.com/zlaudrhks/kids-drawing-app/issues/1) 등록 완료 (2026-12-27 20:27 KST).
2. ✅ **(피클)** 클로드·제미나이 1차 검토 보고서 2건 커밋 → `docs/PHASE1-BRIEF.md`(1-A 계측·크레파스 최적화 선행, 1-B 연속 미커버 구간 상한) · `docs/ACCEPTANCE.md`(정량 기준 초안) 반영 완료 (2026-12-27).
3. **(클로드)** 원본 `src/index.html` 기준으로 1-A·1-B·1-C 수정본 작성(수정 전/후 프레임 시간 포함) → 브랜치/PR + `reports/YYYY-MM-DD-claude-*.md`. — 원본 HTML을 클로드에 전달 필요.
4. **(제미나이)** 원본 `src/index.html` 라인 매칭 패치(2-A·2-B) → 브랜치/PR + `reports/YYYY-MM-DD-gemini-*.md`. — 원본 HTML을 제미나이에 전달 필요.
5. **(뮤즈)** `docs/ACCEPTANCE.md` 체크리스트로 원본 vs 개선본 QA → `reports/YYYY-MM-DD-muse-*.md`.
6. **(피클)** 제출 검토·병합 → 이 문서와 Issue #1 갱신 → 사용자에게 Phase 1 결과 보고.
