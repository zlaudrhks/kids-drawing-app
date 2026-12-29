# 📌 TF 공용 현황판 — 이현이 그리기 앱

> 갱신 담당: 피클 · 최종 갱신: 2026-12-29

## 지금 단계

- **Phase 1 — 고양이(`cat`) 1종 통합 패치 머지 완료** (2026-12-28, PR #2 → `main` `6a82ab2`)
- **남은 관문**: 안드로이드 실기 확인(터치·소리·배지 선명도·성능·C9) → 통과 시 Phase 1 합격 확정
- **다음 단계**: 비미부 68초 녹화 기반 [`docs/BIMIBOO-SPEC.md`](docs/BIMIBOO-SPEC.md) 작성 완료 (2026-12-28) → **Phase 2 방향 확정: 가로 고정(Landscape lock) · 착수 시점은 Phase 1 안드로이드 실기 테스트 완료 후** (2026-12-28, 사용자 `"가로 고정해주고 테스트후 시작하자"`)
- **Phase 3 — 비미부급 리뉴얼 & APK 패키징 구성 완료** (`phase3-polish` `fd620c3`, 2026-12-28) — ① 동화풍 선화·3D 젤리 UI ② 타일 줌인·스프링·완성 리액션 ③ 왁스 크레파스 질감·Web Audio 마찰음/마림바·중간 자동저장 ④ `android-capacitor/`(가로 `sensorLandscape`·몰입형 풀스크린) + GitHub Actions 워크플로(로컬 보관 — App `workflows` 권한으로 푸시 차단). 보고서 [reports/2026-12-28-phase3-polish.md](reports/2026-12-28-phase3-polish.md)
- **Phase 4 — 두께 조절 · 고대비/순차 추적 · 4분할 숫자 색칠 + 마스코트** (`phase4-polish`, 2026-12-29) — ① 글자 없는 3단계 두께 젤리 버튼(0.6×·1×·1.6×) ② 흰 받침 + 진한 파랑 점선 2겹 고대비 가이드·주황 진행 구간·큰 배지 ③ `cursorIdx` 순차 추적(중간/끝 탭·점프 무효, 90% 미통과·95% 통과) ④ 좌상→우상→우하→좌하 4분할 줌인·구역별 번호 칩·구역 완료 꽃가루/패닝·최종 줌아웃 + 오리지널 병아리 마스코트 + 보라 젤리 ↻. 보고서 [reports/2026-12-29-phase4-polish.md](reports/2026-12-29-phase4-polish.md)
- **Phase 5 — 그리기와 색칠하기 · HiDPI 선명 줌인 · 숫자 색칠 확장** (`phase5-draw-color`, 2026-12-29) — ① 허브 `그리기와 색칠하기` 타일 + 오리지널 캐릭터 3종(아기 공룡·우주 로켓·꽃밭 달팽이): Stage 1 무늬 붓 6종(초코·반짝이·하트·별·방울·무지개)으로 점선 따라 그리기(자동 줌인·순차 추적) → Stage 2 전체 보기 줌아웃 + 영역 클립 자유 색칠(크레파스·마커·반짝이·무늬 롤러·지우개·콕 채우기 + 두께 3단계) + 초록 ▶ 젤리 → Stage 3 테마 애니메이션 피날레(노을 공룡·우주 로켓·정원 달팽이, 흔들·깜빡·반짝) ② `BUF_SCALE=2`로 5개 레이어+paintBuf **1536×1536** 내부 해상도(논리 좌표 768 유지)·`will-change` 제거·`shape-rendering=geometricPrecision` ③ 숫자 색칠은 열면 **전체 보기 1.0× 1.4초 인트로 → 좌상 구역 2.0× 줌인**(탭 스킵, 오탭 없음) ④ `nfish` 16영역·6색 / `nrocket` 16영역·6색 / `nbutterfly` 21영역·7색, 구역별 칩 3~4개. HTML `/workspace/downloads/kids-drawing-app-phase5.html` · 스크린샷 27장. [보고서](reports/2026-12-29-phase5-draw-color.md)
- **우선 기기**: 안드로이드 폰 (사용자 확정)
- **기준 원본(3.0)**: Kids Drawing App 3.0 — 1,743줄 · 90,017 bytes · sha256 `3e88d1f0…5014a4` (2026-12-27). git 이력(`32570bf`)에 보존. 현재 `main`의 [`src/index.html`](src/index.html)은 Phase 1 패치 후 1,981줄 · 108,306 bytes · sha256 `f8b300ff…5c3f5dcef7`
- **합격 기준**(사용자 원문 `"3은 부드러운 터치감, 점섬 따라 그리기 쉬움, 색칠 안삐져나감"`): [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)

## 진행 현황

| 항목 | 상태 | 비고 |
|---|---|---|
| 초기 문서·지시서 작성 | ✅ 완료 | README · STATUS · ACCEPTANCE · PHASE1-BRIEF · reports 규칙 |
| GitHub 원격 저장소·푸시 | ✅ 완료 | [zlaudrhks/kids-drawing-app](https://github.com/zlaudrhks/kids-drawing-app) (**private**) — `main` 초기 세팅 `32570bf` (2026-12-27 20:27 KST) |
| Issue #1 생성 | ✅ 완료 | [#1 [Phase 1] 고양이 1종 완성 — 부드러운 터치 · 쉬운 따라그리기 · 안 삐져나가는 색칠](https://github.com/zlaudrhks/kids-drawing-app/issues/1) — **OPEN 유지** (실기 확인 전 닫지 않음) |
| 1차 AI 검토 보고서 반영 | ✅ 완료 | 클로드(착수 전 기술 검토) · 제미나이(UI 제안서) 보고서 2건 커밋 + `PHASE1-BRIEF.md` 1-A/1-B · `ACCEPTANCE.md` 정량 기준 반영 (2026-12-27, `fecaec2`) |
| 고양이 1종 수정 (클로드·제미나이) | ✅ 완료 | `phase1-cat` `88a8b40` — 제미나이 UI 패치(`isCat()` 가드) + 클로드 엔진 개선 통합. [통합 보고서](reports/2026-12-27-phase1-cat-merged.md) |
| 뮤즈 QA 비교 검토 | ✅ 완료 (조건부 가능) | 헤드리스 Chromium 모바일 검증 — ②③ 통과, ① 부분 통과(실기 확인 필요), ④ 320px·스와치 부분 실패(선택 항목), 회귀 대체로 통과. [QA 보고서](reports/2026-12-28-muse-phase1-cat-qa.md) |
| PR #2 (`phase1-cat` → `main`) | ✅ 머지 완료 | **머지 커밋 `6a82ab2`** (2026-12-28 10:47 KST) — https://github.com/zlaudrhks/kids-drawing-app/pull/2 · 뮤즈 수정본 2건 포함 (`22c2de6`) |
| 안드로이드 실기 확인 | 🔲 대기 | 실기 터치·사운드·TTS·배지 선명도·`Path2D evenodd`·`createPattern` 성능·30개월 아동 C9 |
| `docs/BIMIBOO-SPEC.md` | ✅ 완료 | 2026-12-28 작성 — 비미부 68초 녹화(1280×590) 타임라인·캔버스 UI·자유 색칠/숫자로 색칠하기 동작·현재 `main` 차이표·Phase 2 체크리스트·역할별 다음 작업. [문서](docs/BIMIBOO-SPEC.md) |
| Phase 2 방향 결정 | ✅ 확정 (2026-12-28) | 사용자 `"가로 고정해주고 테스트후 시작하자"` — ① **가로 고정(Landscape lock)** 확정 ② **Phase 1 안드로이드 실기 테스트 완료 후 Phase 2 착수** (`downloads/kids-drawing-app-phase1-cat-final.html` 테스트 대기 유지). 나머지 열린 질문(범위·따라 그리기 이동·패널 내용·숫자판 범위·사운드)은 `BIMIBOO-SPEC.md` 부록 B에 미결로 남음 |
| Phase 4 (`phase4-polish`) | ✅ 완료 · 실기 확인 대기 | 2026-12-29 — 두께 3단계(`0.6/1/1.6×`, 선 굵기 36/62/98px, 마찰음 게인 0.70/1/1.32)·고대비 점선(대비 6.45:1)·엄격 순차 추적(중간/끝 탭 0점, 90% 미통과·95% 통과)·숫자 4분할 줌인+마스코트/↻. HTML `/workspace/downloads/kids-drawing-app-phase4.html` · 스크린샷 17장. [보고서](reports/2026-12-29-phase4-polish.md) |
| Phase 5 (`phase5-draw-color`) | ✅ 완료 · 실기 확인 대기 | 2026-12-29 — 그리기와 색칠하기 3단계(무늬 붓 6종 추적 → 영역 클립 색칠 + 무늬·지우개 → 테마 피날레 3종)·HiDPI 1536 캔버스(`BUF_SCALE=2`)·숫자 인트로 전체보기 1.4초→2.0× 줌인·숫자 색칠 16/16/21영역·6/6/7색 확장. `src/index.html` 3,962줄·257,205B·sha256 `d8aee7c7…8c0f7e7`. HTML `/workspace/downloads/kids-drawing-app-phase5.html` · 스크린샷 27장. [보고서](reports/2026-12-29-phase5-draw-color.md) |
| Phase 3 리뉴얼 (`phase3-polish`) | ✅ 완료 · APK 빌드 대기 | `fd620c3` — 그림체·3D 젤리 UI·연출·크레파스 질감/소리/중간저장·`android-capacitor/` 구성. HTML `/workspace/downloads/kids-drawing-app-phase3.html`. **APK**: 로컬 Node/JDK/SDK 없음 + 워크플로 파일 푸시 차단 → `.github/workflows/build-android-apk.yml`을 GitHub 웹에서 커밋하면 Actions 자동 빌드. [보고서](reports/2026-12-28-phase3-polish.md) |

## AI 역할별 상태

| AI | 역할 | 이번 단계 할 일 | 상태 | 최근 보고서 |
|---|---|---|---|---|
| 🎯 **피클** | 총괄 PM | 저장소·초기 문서 세팅, 작업 지시서 작성, 제출 검토·병합, 이 현황판 갱신 | PR #2 리뷰·머지(`6a82ab2`) · 현황판 갱신 · `docs/BIMIBOO-SPEC.md` 작성(2026-12-28) · Issue #1 코멘트 완료 | [2026-12-27-phase1-cat-merged.md](reports/2026-12-27-phase1-cat-merged.md) · [BIMIBOO-SPEC.md](docs/BIMIBOO-SPEC.md) |
| 🧠 **클로드** | 그리기 엔진 · 터치 · 마스킹 · 구조 개선 | `PHASE1-BRIEF.md` 1-A(부드러운 터치감) · 1-B(점선 따라 그리기 쉬움) · 1-C(색칠 안 삐져나감) | ✅ 개선안 통합·머지 완료 — 크레파스 `createPattern`+획당 클립 1회, 겹침 제외 `CAT_EXCL_D`, 75%+빈틈 6점, 화면 기준 터치 반경, 멀티터치 가드 | [2026-12-27-claude-phase1-review.md](reports/2026-12-27-claude-phase1-review.md) → [2026-12-27-phase1-cat-merged.md](reports/2026-12-27-phase1-cat-merged.md) |
| ✨ **제미나이** | UI/UX · 일러스트 · 애니메이션 · 사운드 | `PHASE1-BRIEF.md` 2-A(점선 가이드 시인성·유아 조작감) · 2-B(UI/UX 마감) | ✅ UI 패치 반영·머지 완료 — `.tool-btn.active`, `#startBadge`, `#modeToast`, ≤430px 48dp, `#winModal`, 단계별 사운드·폭죽 | [2026-12-27-gemini-phase1-ui-plan.md](reports/2026-12-27-gemini-phase1-ui-plan.md) → [2026-12-27-phase1-cat-merged.md](reports/2026-12-27-phase1-cat-merged.md) |
| 🔎 **뮤즈** | 기준 원본 제공 · QA 검토 | `ACCEPTANCE.md` 3기준으로 원본 vs 개선본 비교 검증 (`PHASE1-BRIEF.md` 3) | ✅ QA 완료(조건부 가능) + 수정본 2건 반영 — 배지 가림(`placeStartBadge` `.below`·클램프), 획 중 두 번째 손가락 UI 버튼 탭 차단(`blockedPtrs`) | [2026-12-28-muse-phase1-cat-qa.md](reports/2026-12-28-muse-phase1-cat-qa.md) |

## Phase 1 머지 결과 요약 (`6a82ab2`)

- **머지**: PR #2 `phase1-cat` (`22c2de6`) → `main` `6a82ab2` (2026-12-28). 바뀐 파일 4개(+497 / −43): `src/index.html`, `reports/2026-12-27-phase1-cat-merged.md`, `reports/2026-12-28-muse-phase1-cat-qa.md`, `reports/README.md`. 충돌 없음.
- **뮤즈 QA 반영 2건** (`22c2de6`, `src/index.html` 1,929 → 1,981줄)
  1. 몸통 단계 "여기서 시작" 배지 가림 해결 — `placeStartBadge()` `:1813~1833`: 위 공간이 모자라면 `.below`로 손가락 아래 배치, `--badge-dx`/`--badge-dy`로 무대 안 클램프, `ResizeObserver` 크기 캐시 `:1810~1812`
  2. 획 긋는 중 두 번째 손가락 UI 버튼 탭 차단 — `blockedPtrs` `:1767~1783`: 캡처 단계 `pointerdown`/`click`, 키보드(`detail===0`)는 통과
- **QA 판정**: ① 부드러운 터치감 부분 통과·실기 확인 필요(크레파스 600회 이동 처리 원본 약 10.6초 → Phase 1 약 0.7초, `getCoalescedEvents()` 미사용) / ② 점선 따라 그리기 통과(69·74% 미통과, 75% 통과, 빈틈 6점 통과·7점 미통과) / ③ 색칠 안 삐져나감 통과(7영역 픽셀 침범 0) / ④ 모바일 레이아웃 390·430·360px 통과, 320px·스와치 부분 실패 / ⑤ 강아지 회귀 대체로 통과(80% 미진행, 약 96% 진행, 4버튼 모달 유지). 헤드리스 Chromium이라 실기 터치 아님.
- **최종 파일**: `/workspace/downloads/kids-drawing-app-phase1-cat-final.html` (sha256 `f8b300ff…5c3f5dcef7`)

## Phase 2 준비 — `docs/BIMIBOO-SPEC.md` 반영 (2026-12-28)

- **기준 자료**: 비미부 플레이 녹화 68.19초 · 가로 1280×590 (`attachments/2026-12-27/1000049127-26ea21494f4c42e7afcf06000ae82750.mp4`) — 1초 68프레임 + 선별 프레임 직접 판독. 소리는 음량·무음 구간만 측정(내용 미청취).
- **문서 원칙**: 모든 항목을 `[영상]`(직접 확인)·`[추정]`·`[제안]`(영상에 없는 설계)으로 구분. **복제가 아니라 UX·동작 원리 명세**이며 그림·사운드·브랜드 자산은 전부 오리지널 제작.
- **영상 확인 핵심**: 가로 풀스크린 고정 · 2줄 타일(허브 → 팩 → 난이도 → 선화 → 캔버스) · 흰 페이드 전환 · 캔버스 글자 0개 · 좌상단 노란 뒤로 / 좌하단 되돌리기·휴지통 / 우상단 접힘형 도구·색상 2버튼 · 휴지통 X/✓ 그림 모달 · 무지개 크레파스 영역 클립 + 별 반짝이 파티클 · **숫자로 색칠하기**(활성 번호 체커보드 → 영역 클립 채색 → 임계 후 빈틈 자동 채움 → 칩 제거·다음 번호 → 체커보드 원형 확산).
- **현재 `main`(`1f153a1`) 차이**: 세로 기준·글자 다수·하단 도크 8도구+12색 상시 노출·문구 모달·숫자로 색칠하기 없음·자동 완성 없음 → `BIMIBOO-SPEC.md` §5-2 차이표, §5-3 Phase 2-A~F 체크리스트.
- **역할별 다음 작업 포인트**: §6 — 클로드(가로 무대·영역 마스크 데이터 모델·커버리지 측정·자동 완성·상태기계·파티클 비용 / Phase 1 회귀), 제미나이(2줄 타일·오리지널 아이콘 세트·접힘형 패널·체커보드 확산·칩 강조·파티클·전환·사운드), 뮤즈(Phase 2 QA 체크리스트·수치 기준·오리지널 가드·가로 실기 계획).
- **변경 범위**: 문서 2개(`docs/BIMIBOO-SPEC.md` 신규, `STATUS.md` 갱신)만. `src/index.html`·기존 문서·보고서는 건드리지 않음.

## Phase 2 결정 기록 (2026-12-28)

- **사용자 원문**: `"가로 고정해주고 테스트후 시작하자"`
- **결정 1 — 화면 방향: 가로 고정(Landscape lock) 확정.** Phase 2는 비미부 녹화와 같은 가로 풀스크린 고정(기준 1280×590 ≈2.17:1, 폰 가로 844×390·915×412 대응, `@capacitor/screen-orientation` lock `landscape` + `AndroidManifest` `sensorLandscape`)으로 진행. 세로 회전 권장 오버레이 처리 포함(`BIMIBOO-SPEC.md` §5-3 PHASE 2-A).
- **결정 2 — 착수 시점: Phase 1 안드로이드 실기 테스트 완료 후 시작.** `downloads/kids-drawing-app-phase1-cat-final.html`(sha256 `f8b300ff…5c3f5dcef7`) 실기 테스트 결과가 나와 Phase 1 합격이 확정된 뒤 Phase 2 지시서(`PHASE2-BRIEF`) 작성·착수. 그 전까지 Issue #1은 OPEN 유지, `src/index.html` 변경 없음.
- **반영 위치**: `STATUS.md` · `docs/BIMIBOO-SPEC.md` 부록 B(질문 2·3 → ✅ 결정). 나머지 열린 질문 1·4·5·6은 그대로 미결.

## 남은 선택 항목 (머지 후)

1. **320px대 레이아웃** — `.icon-btn` 가로 44px(48dp 미달), 도구 독이 무대를 16px 겹침
2. **스와치 가장자리 탭 가로채기** — 활성 스와치 확대 시 옆 스와치 가장자리 탭을 가로챔
3. **반짝이 펜 `shadowBlur`** — 저사양 실기에서 가장 무거움. 최적화 여부
4. **`getCoalescedEvents()`** — 아직 미도입
5. **안드로이드 실기 확인 (필수)** — 터치 부드러움, 소리·TTS 청음, 배지 글자 선명도, `Path2D evenodd` 클립·`createPattern` 성능, 30개월 아이 C9
6. **전역 변경 회귀 평가** — 크레파스 질감·48dp·활성 도구 표시는 다른 그림에도 적용 (강아지 판정·모달은 회귀 없음 확인)
7. **`#winModal` CTA 조건**(`cat && allTraceDone && 색칠 남음`)·**D5/D6 정책**(도장·반짝이·거울·지우개 무클립) — 원본 유지, 사용자/뮤즈 의견 대기

## 최근 코드 분석 요약 (기준 원본 3.0 `src/index.html` 기준 — 라인은 원본)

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

## Phase 4 — 두께·순차추적·4분할 숫자 색칠 (2026-12-29 · `phase4-polish`)

- **사용자 지시**: `"많이 좋아졌어, 두께를 조절할수 있는 것도 있으면 좋겠고 따라 그릴때 너무 잘안보이고 너무 모든점선을 다 색칠이 되는것같아 녹화영상을 참고해서 이런 내용도 추가할수 있나?"` → 4가지(두께·점선 가시성·순차 추적·4분할 숫자 색칠+마스코트)를 `phase4-polish`에 반영, 테스트 HTML 전달.
- **기준**: `phase3-polish` `474a575` → `src/index.html` 2,827 → 3,223줄 (sha256 `5bdb79ea…79cbca5a`). `main`·`phase1-cat`·`phase2-landscape`·`phase3-polish` 보존. 오리지널 원칙 유지(마스코트는 새로 그린 SVG 병아리).
- **① 두께 3단계**: 도구 패널 아래 글자 없는 점 3버튼 — 선택 시 패널 유지·금색 젤리 링, 크레파스/마커/반짝이 `lastWidth × 0.6/1/1.6`, 마찰음 게인·밴드패스 연동, draft `brushScale` 저장/복원.
- **② 점선 가시성**: 흰 받침 28px + 진한 파랑 `#1C4FD8` 12px 점선 + 주황 진행 구간(6점) + 35px 화살표 + 62px 배지 + 74px 손가락. 가이드는 남은 구간에만 그려 traced 잉크가 보임. 흰 대비 6.45:1.
- **③ 순차 추적**: `cursorIdx` + 윈도우 `[cursor−1, cursor+3]`만 허용. 고양이 1단계(100점)에서 중간 탭 0점·끝 90% 탭 0점·끝점(시작과 같은 닫힌 루프) 탭 1점·살짝 긋기 7점·점프 시도 무효·90% 미통과·95%(커서 94) 통과. 1단계(65점)는 62/65=95.4% 통과.
- **④ 4분할 숫자 색칠**: `NUM_QUADS` 좌상→우상→우하→좌하, 배율 2.0, 구역별 클립·표본·칩 필터(`nrocket` 구역0 칩 `[1,2]`), 72% 자동 채움 유지, 구역 완료 꽃가루 18 → 0.7s 패닝 → 최종 줌아웃(꽃가루 32·불꽃) + 병아리 마스코트(흔들림·눈깜빡임·날개·하트·반짝이) + 보라 젤리 ↻(다시 하기). 숫자 색칠에서는 별 모달을 띄우지 않고 완성 화면 자체가 축하.
- **검증**: 콘솔 오류 0(844×390·915×412) · 크레파스 361 move `clearRect(≥700²)` 0 · `#camera` 변경 0 · 누출 0 · 유휴/드로잉 중 카메라 변경 0 · 중간 저장 복원(두께·4분할 진행) 통과.
- **남은 것**: 안드로이드 실기 확인(두께 버튼 터치감·마찰음 차이·패닝·마스코트), APK 워크플로 푸시 차단 유지, 구역 모서리 라운드 클리핑(0~1표본) 여지.

## Phase 5 — 그리기와 색칠하기 · HiDPI 줌인 · 숫자 색칠 확장 (2026-12-29 · `phase5-draw-color`)

- **사용자 지시**: `"그리기와 색칠하기도 추가해줘 그리고 줌인 했을때 화질이 너무 떨어지는것같은데 보완이 되나? 숫자로 색칠하기는 처음에는 전체 모습을 보여줬다가 줌인해서 각 부분 색칠하는것으로 가고 색칠하는 부분이 너무 적어 늘려줘"` (참고 영상 151초 `attachments/2026-12-29/1000049145-…mp4`).
- **기준**: `phase4-polish` `eff9999` → 브랜치 **`phase5-draw-color`**(`main`·`phase1-cat`·`phase2-landscape`·`phase3-polish`·`phase4-polish` 보존). `src/index.html` 3,223 → **3,962줄 · 257,205 B · sha256 `d8aee7c7107397d0cb57091935dbece172f8152f83a5de71e27b9b28b8c0f7e7`**. `android-capacitor/www/index.html` 동기화. 오리지널 원칙 유지(그림·장면 전부 새 SVG).
- **① 그리기와 색칠하기 (`drawcolor`)**: 허브 타일(아기 공룡 미리보기) → 캐릭터 3종(아기 공룡 7단계·11영역 / 우주 로켓 7단계·16영역 / 꽃밭 달팽이 7단계·13영역).
  - Stage 1: Phase 4 순차 추적 엔진 공유(`cursorIdx`·`TRACE_RATIO=0.95`·2겹 고대비 점선), 오른쪽 컴팩트 무늬 붓 트레이 6종(초코·반짝이·하트·별·방울·무지개 — 점별 `coveredStyle` 기록·빈틈 마무리도 현재 붓으로), 외곽선은 자식이 그린 무늬 선이 그대로 외곽선(얼굴 디테일만 SVG·바탕 실루엣은 `checkCanvas`). 카메라 여백 `drawcolor`만 0.70, `#tracePips pointer-events:none`.
  - Stage 2: 추적선 유지 + `(384,384,1)` 줌아웃, 되돌리기/휴지통·도구/색상 패널(6도구: 크레파스·마커·반짝이·**무늬 롤러**·**지우개**·콕 채우기 + 두께 3단계)·초록 3D 젤리 완성(▶) 버튼, 영역 클립 색칠. `flushDirty`가 dirty 영역 `clearRect` 후 복사하도록 보완(지우개 `destination-out` 반영).
  - Stage 3: 완성(▶) → `#dcFinale` 테마 장면(공룡=노을 능선·화산·야자수 / 로켓=별밤 우주·행성·달·구름 / 달팽이=정원·꽃·해) 속에서 바탕+색칠+무늬 외곽선 스냅샷 + `dcBounce`·`dcBlink`·반짝이, 홈·보라 ↻ 버튼.
  - 중간 저장: `drawcolor` 추적 진행(붓 번호 포함)과 Stage 2 복원 모두 확인.
- **② HiDPI**: `BUF_SCALE=2` → paint/trace/guide/fx/check/paintBuf **1536×1536**, `setTransform(2,0,0,2,0,0)`으로 논리 좌표 768 유지(이중 스케일 없음), dirty-rect 소스 사각형만 ×2, undo/복원 픽셀 수 명시, `#camera.zooming{will-change:auto}`·`shape-rendering:geometricPrecision`. 844×390 DPR 3에서 3.99 px/CSS px, 무늬 획 가장자리 알파 전이 2 device px.
- **③ 숫자 색칠 인트로**: 열면 전체 보기 `(384,384,1.0)` 1.4초(`NUM_INTRO_MS=1400`, 칩 숨김·체커보드 없음) → `endNumIntro()`가 좌상 구역 2.0×로 줌인. 인트로 중 탭은 스킵만(오탭 0). 측정: 0.18초 `s=1.000` → 2.08초 `(192,192,2)`.
- **④ 숫자 색칠 확장**: `nfish` 16영역·6색(구역 칩 `[1,2,3,6]/[2,3,5]/[1,4,5]/[1,4,6]`), `nrocket` 16영역·6색(`[1,2,4,5]/[1,2,4,5]/[3,4,5,6]/[2,3,4,6]`), `nbutterfly` 21영역·7색(`[1,2,3,7]/[1,2,4,7]/[4,5,6,7]/[3,5,7]`). 72% 자동 채움·체커보드 확산·4구역 패닝·최종 줌아웃+병아리 마스코트+↻ 유지. `nfish` 4구역 완주 검증.
- **검증**: 콘솔 오류 0(844×390·915×412) · 크레파스 1,812 pointermove 전체 `clearRect(≥700²)` 0·`#camera` 변경 0 · 따라 그리기 90% 미통과/95% 통과·탭 0점 유지 · 두께 0.6/1/1.6 → 36/61/97 논리 px · `exclAudit()` 0건.
- **남은 것**: 안드로이드 실기 확인(1536 캔버스 성능·붓 트레이 터치·무늬 스탬프 밀도·피날레 애니메이션), Phase 3 APK 워크플로 푸시 차단 유지, `docs/BIMIBOO-SPEC.md`는 3차 녹화 분석으로 대체(보고서 §2).

### Phase 5b — 안내 포인트 축소 · 유휴 손가락 힌트 · 겹침 정리 (2026-12-29 · `phase5-draw-color` 후속)

- **사용자 피드백**: `"저 안내 포인트가 너무커서 그림이 안보여 터치를 일정시간동안 안하는 경우 손가락모양으로 가리키고 사라지는 형식으로 나타내면 좋겠어"` (실기기 스크린샷 `attachments/2026-12-29/1000049153-630fc712dcbe4daaab1e1ab8cd79d38e.jpg`).
- **변경**: ① 시작/현재 커서 링 — 줌 보정(`cam.s`로 나눈 로컬 px)으로 화면 기준 지름 **57.1 → 20.2px**(844×390), 6px 테두리·발광 제거·펄스 완화, 파랑 점선/주황 화살표 유지. ② 손가락 힌트 — 평소 숨김, 무터치 **2.5초** 후 페이드 인·**1.6초** 표시·페이드 아웃, 계속 무입력이면 **4.2초** 간격 반복; 터치/드래그 즉시 숨김·타이머 리셋, 단계 전환·뒤로·화면 가림/이탈 시 타이머 정리. ③ 무늬 붓 트레이/건너뛰기(`>>`) 간격 **9.0 → 24.1px**(800×360), 844×390 37.6px, 915×412 43.5px.
- **검증**: Playwright 844×390·915×412·800×360에서 진입 숨김 → 3.3초 표시 → 5.9초 숨김 → 반복 주기 → 터치 즉시 숨김 → 공룡 Stage 1 전체 추적·Stage 2 크레파스 획 → 고양이 trace 전체 완료, 콘솔 오류 0건. 스크린샷 `/workspace/downloads/kids-drawing-app-phase5-hint-screenshots/` 6장, 보고서 [reports/2026-12-29-phase5b-hint.md](reports/2026-12-29-phase5b-hint.md).
- **남은 것**: 안드로이드 실기기 확인(링·손가락 크기 체감, 유휴 리듬, 강제 다크 테마).

## 다음 액션

0. **(사용자)** `downloads/kids-drawing-app-phase5.html`을 안드로이드 폰에서 열어 Phase 5 실기 확인 — 그리기와 색칠하기(허브 타일 → 아기 공룡 무늬 붓 추적 → 전체 보기 색칠 → ▶ 피날레), 숫자로 색칠하기(전체 모습 1.4초 → 구역 줌인, 확장된 16/16/21영역), 확대 화질.
0-1. **(선택)** Phase 5를 `main`에 머지할지, 누적 브랜치(`phase5-draw-color`)를 그대로 둘지 결정.

0. **(사용자)** `downloads/kids-drawing-app-phase4.html`을 안드로이드 폰에서 열어 Phase 4 실기 확인 — 두께 3단계 버튼(누르기 쉬움·굵기·소리 차이), 따라 그리기 파랑 점선/주황 진행 구간/순차 추적, 숫자 색칠 4분할 줌인·패닝·마스코트·↻.
0-1. **(선택)** Phase 4를 `main`에 머지할지, `phase3-polish`→`phase4-polish` 누적 브랜치를 그대로 둘지 결정.
1. ✅ **(피클)** PR #2 리뷰·머지 (`6a82ab2`, 2026-12-28) · 뮤즈 QA 보고서 커밋 · Issue #1 코멘트 · 현황판 갱신 · 최종 HTML `downloads/kids-drawing-app-phase1-cat-final.html` 전달.
2. **(사용자)** 안드로이드 폰 실기 확인 — `downloads/kids-drawing-app-phase1-cat-final.html`을 폰에서 열어 ACCEPTANCE §A·⑥(터치·소리·TTS·배지 선명도·성능·아이 1단계 3회 중 2회) 확인 결과를 알려 주면 통과 시 Phase 1 합격 확정·Issue #1 닫기.
3. ✅ **(피클)** 비미부 68초 녹화(2026-12-27, `1280×590` 가로 녹화) 기반 **`docs/BIMIBOO-SPEC.md`** 작성 완료 (2026-12-28). Issue #1 코멘트로 업로드 안내.
4. ✅ **(사용자)** Phase 2 방향 결정 — `BIMIBOO-SPEC.md` 부록 B 질문 ②③ 확정(2026-12-28): **가로 고정**, **Phase 1 안드로이드 실기 테스트 완료 후 Phase 2 착수**. 남은 열린 질문(① 범위·따라 그리기 이동, ④ 접힘형 패널 내용, ⑤ 숫자판 그림·난이도·임계값·완성 연출, ⑥ 배경음·사운드 세트)은 실기 테스트와 함께 확인.
5. **(선택)** 남은 항목(320px·스와치·`shadowBlur`·`getCoalescedEvents`)은 사용자·아이 반응과 함께 우선순위 결정 후 다음 브랜치에서 처리.
6. **(Phase 2 — 실기 테스트 통과 후)** 가로 고정·글자 0개·숫자로 색칠하기·Capacitor 패키징 지시서 작성 및 착수.
