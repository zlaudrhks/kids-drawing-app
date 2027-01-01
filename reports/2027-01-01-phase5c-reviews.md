# 2027-01-01 · 피클 · Phase 5c 3 AI 검토(뮤즈 QA · 클로드 · 제미나이) 통합 → Phase 5d

## 1. 대상

| 항목 | 값 |
|---|---|
| 저장소 | `zlaudrhks/kids-drawing-app` |
| 기준 브랜치 | `phase5-draw-color` `d37d0f1` (Phase 5c) → Phase 5d 커밋 |
| 수정 파일 | `src/index.html` · `index.html` (바이트 동일) 4,397 → 4,580줄 · 293,858 B · sha256 `9daa9162259c8ffede17b24f788bb4c628f16584ba71842d294bae4840564d92` |
| 추가 파일 | `reports/2027-01-01-phase5c-reviews.md`(이 문서) |
| 검증 스크립트 | `/workspace/tmp-phase5d/test_*.py` · `final_shots.py` (로그 `/workspace/tmp-phase5d/logs/`) |
| 스크린샷 | `/workspace/tmp-phase5d/dino_stage2.png` · `drocket_stage2.png` · `dsnail_stage2.png` · `picker_trace.png` · `picker_trace_780.png` · `picker_trace_640.png` · `picker_free_overflow.png` · `active_trace.png` · `active_drawcolor.png` · `*_finale.png` · 전후 비교 `/workspace/tmp-phase5d/base_crop_*.png` 보관 |

사용자가 2027-01-01 12:5x KST에 Phase 5c(`d37d0f1`)에 대한 세 AI 검토 원문(뮤즈 QA · 클로드 · 제미나이)을 전달했다.

## 2. 세 AI 검토 요약

### 뮤즈 QA (가로 화면 브라우저에서 사이트 직접 점검)
| # | 항목 | 결과 |
|---|---|---|
| ① | 확대 시 점선/바탕 선명도 | 통과 |
| ② | 점선 중간·역방향 시작, 유휴 힌트 | 통과 (정확한 2.5초 시점은 프레임 단위 미측정) |
| ③ | 따라그리기 중 색·붓 변경 | 통과 |
| ④ | 공룡·로켓·달팽이 완성 후 선 겹침 | **보완(경미)** — 굵은 외곽선 이중 겹침은 없으나 **완성 화면에 옅은 회색 곡선이 잔류**(공룡 배·다리, 로켓 창 위·몸통 아래, 달팽이 껍데기 위) |
| ⑤ | 첫 화면 모드 4종 | 통과 |
| ⑥ | BGM 첫 터치·음소거 | 통과 |
| ⑦ | 가로 화면·멀티터치 | **부분 통과** — 레이아웃·세로 회전 안내는 정상, **따라 그리기 목록 오른쪽 끝 카드가 반쯤 잘려 보이고 마우스 드래그로 넘어가지 않음**. 멀티터치는 단일 포인터 환경이라 실기 확인 필요 |

### 클로드 (배포 페이지에서 소스에 접근하지 못해 변경 설명 기준 위험 점검 — 확인된 버그 아님)
1. 따라그리기 판정: 시작점 자유화+48px+95% 조합, subpath 최소치, **48px는 화면 CSS px 기준 고정·world 환산 필요**, 빠른 드래그 보간, **`pointerId` 하나만 추적 + `pointercancel`**.
2. 1536px 윈도우: 메모리·재할당, 진행률/획은 world 좌표, SVG filter/transform 주의.
3. 오디오: **`pointerup`/`touchend`에서도 `resume()`**, **백그라운드 복귀 시 `nextNoteTime`을 `currentTime` 기준 재설정(밀린 음표 폭주 방지)**, **음소거 시 스케줄러 완전 정지**, BGM은 효과음보다 15dB쯤 낮게.
4. `evenodd` 클리핑·드래프트: 겹침 구멍 여부, **`encCovered` 수정 전 버그 상태로 저장된 드래프트 → 포맷 버전을 넣고 구버전 변환/폐기**.
- 먼저 돌릴 테스트 5종: cam 이동 후 재시작 진행률 비교 / 아무렇게나 문질러 완료 여부 / 손바닥 + 그리기 / 화면 잠금 후 복귀 / 고양이 20회 반복.

### 제미나이 (변경점과 비미부 스타일 기준 UX 제안)
1. 트레이 배치·크기: 모드 4종 터치 영역 64~72px 이상 확보, 12색 위계·6붓 압축은 선택 사항(사용자 축소 요청 없음 → 유지), 좌우 트레이 동시 노출 시 캔버스 폭 점검.
2. 캐릭터 이음새: round cap·join, 안티앨리어싱 경계, fill/stroke 서브픽셀 어긋남에서 오는 헤어라인·틈 점검.
3. 색감·피드백: **선택된 색/붓은 외곽 링 확장 + 살짝 떠오르는 스케일/그림자로 즉각 구분**, 추적 중 스냅/반짝임, 트레이 저채도·캐릭터 고채도.

## 3. 원인 분석 (실제 코드·렌더 기준)

### A. 완성 화면 옅은 회색 곡선 잔류 — 원인은 **`details` 레이어(얼굴·장식 SVG)가 추적 외곽선·앤티앨리어싱 위에 그려지던 것**
`lineSvg`(z-index 4)에 들어가는 `pic.details`는 추적 외곽선(`traceCanvas`, z-index 3)과 바탕(`baseSvg`, z-index 1) **위에** 그려진다. 여기 들어 있던 반투명 "음영·하이라이트" 선들이 Phase 5에서 생긴 추적 외곽선(굵기 15 × 1.18 = 17.7 world px, 반폭 ≈ 8.85px)이나 부품 경계를 가로지르면서 흰색/0.3~0.55 알파가 진한 초코색 획 위에 덮여 **옅은 회색 곡선**으로 보였다.

| 그림 | 원인이 된 details 요소 (원래 좌표) | 증상 |
|---|---|---|
| 공룡 | 배 밑선 음영 `M 280 534 C 320 560, 350 566, 384 566 M 480 566 C 516 566, 548 556, 578 534` (opacity .3) | 앞·뒷다리 안쪽을 가로지르는 회색 호 |
| 공룡 | 꼬리 하이라이트 `M 580 448 C 590 438, 604 428, 616 422` (흰색 .55) | 꼬리 뿌리 추적 외곽선 위의 회색 짧은 획 |
| 로켓 | 창 위 하이라이트 `M 324 244 C 350 232, 420 232, 446 244` (흰색 .65) | 창 테두리(r=64) 추적 원 위쪽을 가로지르는 회색 호 |
| 로켓 | 몸통 아래 음영 `M 316 506 C 350 520, 420 520, 454 506` (opacity .3) | 아래 몸통·가운데 날개를 가로지르는 회색 호 |
| 달팽이 | 껍데기 소용돌이 `M 350 420 C 374 394 … 456 490` (opacity .55, 폭 9) — 최대 정규반경 1.38배로 **안쪽 껍데기(rx94·ry90) 밖**까지 확장 | 분홍 껍데기·추적 원·몸통 위까지 넘어온 회색 소용돌이 |
| 달팽이 | 몸통 하이라이트 `M 240 568 C 280 580, 330 586, 380 584` (흰색 .5) | 껍데기 아래·몸통 윗 외곽선과 겹쳐 회색 호 |

### B. 피커 오른쪽 카드 잘림
- `.tile { height: calc(50dvh - 5.6dvh); aspect-ratio:.94 }` — 카드 크기가 **화면 높이(dvh)에만** 비례하고 줄은 가로 스크롤(`overflow-x:auto`)이었다. 780×360 폰(높이 360)에서는 5장이 791px로 11px 넘칠 뿐이었지만, 1024×768 태블릿/데스크톱 브라우저에서는 카드가 341×320px로 커져 5장이 1,689px → **3.3장만 보이고 오른쪽 끝 카드가 반쯤 잘림**(뮤즈 QA 재현 조건). 스크롤바는 숨김이고 마우스 드래그·버튼이 없어 마우스로는 끝 카드에 접근 불가.

### C. 클로드 지적에 대한 실제 코드 확인
| 항목 | 확인 결과 | Phase 5d 조치 |
|---|---|---|
| 48px 허용 반경 CSS px 고정 | `traceDown`의 `viewK = SIZE/(stageRect.width*cam.s)`로 이미 화면 CSS px 기준 환산(`48*viewK`, move `44*viewK`, cover `16*viewK`). 단 `stageRect` null 방어가 없었음 | `traceViewK()`·`TRACE_START_PX 48 / TRACE_MOVE_PX 44 / TRACE_COVER_PX 16` 상수로 정리, null 방어, `__kd.traceTolerance()`로 검증 |
| 멀티터치 pointerId 단일 추적 + pointercancel | 이미 `S.activePtr !== null` 가드, `onPaintMove/Up` pointerId 일치 검사, `pointercancel → onPaintUp`. 다만 `traceMove()` 자체의 pointerId 검사·`lostpointercapture`·화면 가림 시 정리 없음 | `traceMove` pointerId 가드, `lostpointercapture` 리스너, `releaseActivePointer()`(visibilitychange hidden·pagehide) |
| pointerup/touchend resume | `pointerdown`에만 `unlockAudio` 등록 | `["pointerdown","pointerup","touchend"]` 모두 등록(capture·passive) |
| 백그라운드 복귀 nextNoteTime 재설정 | `hidden → stopBgm`, `visible → tryStartBgm → startBgm`이 `bgmStartT = currentTime + 0.25`, `bgmEvN = 0`으로 이미 재설정. 다만 타이머가 밀렸을 때(간격 > 0.5초)를 직접 방어하는 코드가 없었음 | `bgmResync()` 신설, `bgmSchedule`에서 0.35초 넘게 밀린 음표는 건너뛰고 현재 시각 기준 재시작, 복귀 시 `bgmOn`이면 `bgmResync()` |
| 음소거 시 스케줄러 완전 정지 | `stopBgm`이 인터벌 해제·`bgmOn=false`·게인 페이드. 단 이미 예약된 오실레이터(최대 +0.5초)는 남아 있었음 | `bgmNodes` Set으로 예약 오실레이터 추적 → `stopBgm`·`bgmResync`에서 즉시 `stop()` |
| 드래프트 포맷 버전 | `v`는 1 고정, `encCovered` 고정폭 수정(5c) 이후에도 **버전 구분 없음**. 구버전 가변 길이 `covered`는 복원 시 옛 디코더로 읽혀 비트가 어긋날 수 있음 | `DRAFT_V = 2`, 검증 강화(깨진 JSON·형식 불일치 폐기), **v1 drawcolor/trace 초안은 폐기**, v1 free·number는 손상 없으므로 v2로 변환해 이어 씀, `restoreDraftFor` 예외 격리 |
| 빠른 드래그 보간 | `coverTraceRange(min(lastBestIdx, best) … max)`로 이미 보간, `getCoalescedEvents()` 사용 중 | 변경 없음 |
| evenodd 클리핑 | 전경 부품이 겹치지 않는 현 아트에서는 마스킹 정상(아래 검증). 이론상 전경 두 부품이 겹치면 evenodd 패리티로 클립이 뚫릴 수 있어 남은 위험으로 기록 | 변경 없음(현 아트 영향 0, 완료 화면 확대 캡처로 확인) |
| 95% 기준·12색/6붓 개수 | 사용자 축소 요청 없음 | 유지 |

## 4. Phase 5d 반영 내역

### A. 완성 화면 잔류선·이음새 정리 (`src/index.html` details 데이터)
- **공룡**: 배 밑선 음영 제거(배 타원은 다리 뒤·몸통 밑선이 이미 경계), 꼬리 하이라이트를 꼬리 내부로 이동 — `M 608 452 C 620 444, 634 436, 648 425` (모든 점이 꼬리 경계에서 18~29px 안쪽, 획 반폭 8.85 + 자체 폭 3 < 12).
- **로켓**: 창 위 하이라이트·몸통 아래 음영 제거.
- **달팽이**: 소용돌이+중심 컬을 `<g transform="translate(28.56 70.68) scale(0.82)">`로 축소·재중심(정규반경 최대 1.38 → 0.82, 안쪽 껍데기 획 안쪽 경계 0.906 아래로 여유), 몸통 하이라이트를 `M 242 592 C 286 600, 336 602, 382 596`로 내려 껍데기 아래 획·몸통 윗 외곽선과 분리.
- 외곽선 자체(추적 획·round cap/join)와 마스킹 로직은 그대로 — 이번 잔류선의 원인이 외곽선 겹침이 아니라 details 오버레이였음을 확대 캡처로 확정. 완성 화면(stage2)과 피날레 모두에서 잔류선 0.

### B. 피커 목록 — 전 카드 한눈에 + 넘칠 때 드래그·버튼·휠 (`#phase5d-style`, `openPick`, `updatePickScroll`)
- **맞춤(fit) 규칙**: `openPick`이 한 줄 최대 카드 수를 `--cols`로 넘기고 `cols ≤ 5`(trace 5+5, drawcolor 2+1, number 2+1)면 타일 높이를 `min(50dvh-5.6dvh, (100vw - 4.4dvh - (cols-1)*1.7dvh) / cols / 0.94 - 1px)`로 제한 → 화면 폭에 맞춰 전 카드 표시, 줄 가운데 정렬.
- **넘치는 목록**(free 7+6 등): `can-scroll`로 좌우 패딩·`scroll-padding`을 화살표 폭만큼 확보, `#pickPrev/#pickNext` 원형 젤리 화살표(넘칠 때만 표시, 끝에서 흐리게), **마우스·펜 드래그 스크롤**(터치는 기본 스와이프, `touch-action:pan-x`), **휠(세로 휠→가로)**, 두 줄 스크롤 위치 동기화, `scroll-snap-type:x proximity` 유지, 드래그 직후 320ms 오클릭 차단.
- 창 크기 변경(`resize`) 시 재계산.

### C. 방어 보강
- `traceViewK()` + `TRACE_*_PX` 상수로 CSS px 고정 반경 명시(cam.s 배율과 무관하게 48px 유지 검증).
- `traceMove()` pointerId 가드, `lostpointercapture → onPaintUp`, `releaseActivePointer()`를 `visibilitychange(hidden)`·`pagehide`에서 호출.
- 오디오: `pointerup`·`touchend`에서도 `unlockAudio`; `bgmNodes` 추적으로 음소거 시 즉시 정지; `bgmResync()`와 스케줄러 지연 가드(0.35초); `stopBgm` 게인 페이드 시정수 0.12→0.08.
- 드래프트: `DRAFT_V = 2`. `loadDraft`가 깨진 JSON·잘못된 paint를 삭제, v1 drawcolor/trace는 폐기(점선 진행률 신뢰 불가), v1 free/number는 v2로 변환, `restoreDraftFor` 예외 격리(`restoreDraftForInner`).

### D. 활성 선택 대비 (제미나이)
- 색 트레이 `.tcolor.active`: scale 1.16→**1.2**, 링 `.56dvh → .78dvh`(흰 테두리+초코 링), 황금 발광 + 그림자, `z-index:2`.
- 붓 트레이 `.dc-brush.active`: scale 1.14→**1.15**, 링 `.68dvh → .8dvh`, 발광·그림자 강화, `z-index:2`.

### 보류 (하지 않은 것)
- 95% 완료 기준, 12색·6붓 개수, subpath 최소치 — 사용자 요청 없음, 유지.
- BGM 상대 음량(현재 BGM_BUS_GAIN 0.55, 효과음 대비 약 -7dB) — 뮤즈 QA ⑥ 통과 상태라 변경하지 않음, 실기기에서 조정 여지로 기록.
- `dcMaskClipFor`의 evenodd 패리티(전경 부품 상호 겹침) — 현 3종 아트에서 겹침 없음(검증), 남은 위험으로 기록.
- 워크플로 파일 `.github/workflows/*.yml` — 지시대로 손대지 않음.

## 5. 검증 (Playwright Headless Chromium · 가로 모바일 780×360 DPR2, 픽커는 640×360~1280×800 추가)

| 항목 | 결과 |
|---|---|
| 공룡·로켓·달팽이 stage2·finale | 확대 캡처에서 이전 회색 잔류선(배·다리, 꼬리 뿌리, 창 위, 몸통 아래, 껍데기 소용돌이·몸통) 전부 사라짐. 추적 외곽선·이음새 틈 0. `tmp-phase5d/dino_stage2.png` · `drocket_stage2.png` · `dsnail_stage2.png`(+ `*_finale.png`) |
| 피커 trace | 640×360·780×360·844×390·915×412·1024×768·1280×800 모두 `fit=true`, 마지막 카드 완전 표시(`lastFullyVisible [true,true]`), 화살표 불필요 → 미표시. `tmp-phase5d/picker_trace.png`(1024×768) · `picker_trace_780.png` · `picker_trace_640.png` |
| 피커 free(넘침) | 640~1280 모두 `scrollable=true`, 좌우 화살표 표시, 마우스 드래그 ±300px 이동·휠·다음 2회에 끝 카드 완전 노출·이전/다음 비활성 경계 정상, 드래그 후 오클릭 0, 타일 클릭 정상. `picker_free_overflow.png` |
| 48px CSS px 고정 | cam.s 3.954에서 `startWorld 26.26`·viewK 0.5472 → 화면 47.99px, cam.s 2.246에서 `46.24`·0.9634 → 47.997px (world는 cam.s 배율만큼 0.568배로 축소, 화면 px 일정) |
| 멀티터치·pointercancel(추적) | 11번 down→move 커버 0→13, 12번 down/move/up 무시(13 유지), 11번 move 재개 17, `pointercancel` 후 move 무시, 새 13번 down 커버 22. 자유 색칠: 21번 active 중 22번 무시, cancel 후 23번으로 정상 시작(`undoLen 1→2`) |
| BGM 음소거·재개 | 첫 탭에서 `audio running·bgmOn true·nodes 13`; 음소거 → `on=false·timer=false·nodes=0·evN 11 고정`(스케줄러 정지); 해제 → `on=true·timer=true·evN 6·startT=now+0.25` |
| BGM 숨김·복귀 | hidden → `on=false·timer=false·nodes=0`; visible → `startT = currentTime + 0.25`, `evN 4`. `currentTime`을 +3초 점프시켜 tick → `evN 0`, `startT = now+0.08` 재설정(폭주 없음) |
| 드래프트 v2 | drawcolor 부분 추적 저장 `v:2`, `covered` 길이 = `ceil(dense/8)*2` 전 단계 일치, 재로드 후 `stepIdx 1·coverage 0.3385` 동일 복원 |
| 드래프트 방어 | v1 drawcolor(깨진 covered) 폐기·키 삭제·새 추적 시작; 깨진 JSON 삭제·오류 0; v2 필드 손상(`covered:["!!",null,123]`, `stepIdx:99`, `subIdx:"x"`) → `stepIdx 6` 클램프·오류 0; v1 free → `tool marker·color #FF6B6B·brushScale 1.6` 복원; v1 number → `numDone [1,2]`·`activeNum 3` 복원 |
| 회귀 | hub 4타일, drawcolor 3종 skip-all→stage2→finale, trace 고양이 skip-all→완성 오버레이, free 요정 획·되돌리기·완성, number 물고기 인트로→2.0×→칩 선택 모두 정상 |
| 콘솔·페이지 오류 | 전 테스트 **0건** (error·warning·pageerror) |

활성 대비 캡처: `tmp-phase5d/active_trace.png`(빨강+하트 붓), `active_drawcolor.png`(무지개+별 붓).

## 6. 남은 위험·미확인

- **실기기 확인 대기**: 30개월 아이 손가락 멀티터치(손바닥 대고 그리기), 화면 잠금 후 복귀 시 BGM 재개, 소리 음량 체감, 피커 카드 크기(640×360에서 119×127px, 1024×768에서 187×199px), 활성 링 확대(1.2·1.15배)가 트레이 이웃과 살짝 겹쳐 보이는 정도.
- free 모드 피커는 카드가 7장/줄이라 fit하지 않고 스크롤(드래그·휠·화살표)로 유지 — trace(5장/줄)만 fit. 필요 시 free도 fit하는 규칙 조정 가능.
- `evenodd` 마스크 클립은 전경 부품이 서로 겹치는 아트가 추가되면 패리티 문제가 생길 수 있음(현 3종은 안전).
- 클로드가 요청한 "아무렇게나 문질러 완료되는지"·"고양이 20회 반복 메모리/프레임" 테스트는 이번 범위에서 수행하지 않음(시작점 자유화는 Phase 5c 설계 그대로, 95%·gap 8점 기준 유지).
- 아이패드 Safari·갤럭시 실기에서 피커 터치 스와이프와 `scroll-snap` 체감은 헤드리스에서 완전히 재현하지 못함.
