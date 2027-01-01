# Phase 7a — 요정(공주) 몸통 색칠 버그 수정 · 캐릭터별 소리(진행 중·완성·소리 버튼) · 학습 숫자 "손만 대도 다 그려짐" 수정 · 번호 색칠 라벨(활성 사분면만·겹침 0)

- **날짜**: 2027-01-01
- **작성**: 피클
- **대상**: `projects/kids-drawing-app`, 브랜치 `phase5-draw-color`, 기준 커밋 `4b6233c` (Phase 6b 배포 기록)
- **수정 파일**: `src/index.html` = `index.html` (바이트 동일, **710,093B · 6,018줄** · sha256 `0a3cf620eea235885b2e7b3cb12a821e35fd2ec5e93be18989beaa4d9773e229`)
- **번들 증가**: 471,134B → 710,093B (**+238,959B**). 내역: 캐릭터 MP3 16개 원본 182,400B → base64 221,376자(+`CHAR_AUDIO_B64` 구문 약 252KB) + 그 외 CSS/HTML/JS 약 6KB
- **결론**: 구현·헤드리스 Chromium(1024×768 DPR2 · 780×360) 검증 완료, 오류 0. **iPad/갤럭시 실기 확인은 아직 없음**(아래 '남은 위험').

## 1. 무엇을 · 왜

| 요구(사용자 피드백) | 구현 위치 (`src/index.html`) | 내용 |
|---|---|---|
| **"공주 몸통 색칠안돼"** (자유 색칠 `fairy`) | `:1491` `FAIRY` 새 영역 `목·어깨`, `:2992` `lineMarkupForPic`, `:2651` `picThumbInner` | 원인: FAIRY의 12개 영역(왕관·깃·날개·별·얼굴·머리카락·드레스·목/어깨)이 **얼굴 타원 아래(y=382)와 드레스 위(y=436) 사이, 그리고 턱 옆 머리카락-얼굴 사이(y≈336~382) 빈틈**을 전혀 덮지 않았다. `hitRegion(pt)`가 `null`을 돌려주고 `onPaintDown`이 `if(reg===null) return;`으로 끝나 **그 부위는 시작조차 되지 않았다**(드레스·깃·얼굴·머리·날개·왕관 자체는 정상). 재현: 같은 스트로크 10개를 옛 빌드에 그리면 목·어깨 상자(x305~465, y390~430)에 칠해진 픽셀 **0**, 새 빌드 **25,552px**. 수정: 빈틈 전체를 덮는 13번째 영역 `목·어깨`를 추가하되 경계를 기존 외곽선과 정확히 일치시켜 잘라 맞췄다 — 얼굴 아래호는 정확한 타원 호 `A 96 92 0 0 1 301 336.22`(E(384,290,96,92)와 동일), 머리카락 안쪽 베지어를 드레스 옆선과의 교점 t≈0.4012(hair)/0.6726(dress), 좌표 (278.94,545.76)에서 de Casteljau로 분할, 좌우 대칭. `noLine:true`라 **선화·썸네일은 예전 그대로**(스테이지 내부 선화 픽셀 diff 0). regions 맨 뒤(인덱스 12)라 `hitRegion`은 얼굴(9)·머리카락(10)·드레스(11)가 이미 소유한 곳을 먼저 돌려주고 남는 빈틈만 이 영역이 가져간다. |
| **다른 캐릭터 `excl` 중첩 버그 스윕** | `:1576` (그리기와 색칠하기 ROCKET `위 몸통`), `:1740` (숫자 `nrocket` 14 `윗몸통`) | 13개 자유 그림 + 3개 숫자 그림 전수 감사 결과, **nrocket 14 윗몸통과 drawcolor ROCKET 위 몸통의 `excl:[0,1]`이 중첩 제외**였다(창 테두리(1)가 이미 창 유리(0)를 evenodd 디스크로 뺀 것인데 0을 또 더해, 유리 안이 body(1)+ring(1)+glass(1)=홀수로 **다시 포함**). 옛 빌드: 위 몸통에서 시작해 창 유리를 지나는 한 획이 유리까지 칠해짐(글라스 중심 alpha 255). `excl:[1]`로 고침 → 유리 alpha 0, 테두리 0, 몸통만 칠해짐. 숫자 nrocket도 `insideNum(2, 384,300)`(유리 중심)=true(옛) → false(새), 2번 색칠 후 유리 픽셀 alpha 0·몸통 rgb(56,189,248,255)=팔레트 2색. |
| **Phase 7a: 캐릭터별 소리 (진행 중·완성·소리 버튼)** | `:2230` `CHAR_AUDIO_B64`, `:2248` `CHAR_SOUND_KEY`, `:2289` `playCharSound`, `:2333` `charSoundProgress`, `:2342` `charSoundComplete`, `:2349` `scheduleCharEnter`, `:2363` `charButtonBounce`, `:2368` `charSoundButtonTap`, `:2374` `charAudioInfo`, `:316` CSS, `:765` HTML 버튼, `:5025` 클릭, `:5953` 훅 | ① **내장**: 16개 MP3(ko-kr-assistant-3, 182,400B)를 base64 221,376자로 `CHAR_AUDIO_B64`에 내장 → 오프라인 iPad PWA·단일 HTML·APK 100% 재생(외부 파일·네트워크 0). ② **엔진 재사용**: Phase 6b `unlockAudio`/`audioSession="playback"`·`learnDecodeAudio` 캐시·BGM 덕킹(`learnDuck`, 0.85→0.187=×0.22)·연타 시 이전 소리 즉시 정지(세대 토큰)·`sfxOn` 존중. ③ **발동**: 캐릭터 화면 첫 진입 0.42초 뒤 1회(`enter`) / 그리기·색칠 중 — 자유·따라그리기 색칠·그리기&색칠 Stage2 스트로크 완료(`progress:stroke`), 따라그리기·무늬 붓 파트 완성(`progress:part`), 번호 한 칸 완성(`progress:number`) — **쿨다운 `CHAR_CD_MS=14,000ms`** 안에는 최대 1회만(`progressBlocked` 증가) / 완성 축하 — 따라그리기 완주·자유 색칠 완성 버튼(`complete:color`)·그리기&색칠 완주(`complete:trace`)·피날레(`complete:finale`)·숫자 전체 완성(`complete:number`)은 쿨다운과 무관하게 항상 재생. ④ **소리 버튼 `#btnCharSound`**: drawScreen 좌상단 뒤로 버튼 아래(같은 크기 원형 젤리, 음표+반짝이 SVG), 탭 시 즉시 재생 + `charSoundBounce`(0.58s) 통통 튀기 + 재생 중 노란 링(`.playing`), number 모드 포함, 학습 모드는 별도 화면이라 자동 숨김(`buttonShown:false`, `currentKey:null`). ⑤ **훅** `window.__kd.charAudioInfo()`: keys(16)·b64Len(221,376)·mapping 19항목·currentKey·lastKey·lastEvt·calls·started·startedKeys·progressPlays·progressBlocked·completePlays·buttonPlays·enterPlays·byEvt·cooldownMs·sinceLastPlayMs·cooldownRemainingMs·playing·ducked·duck·decoded·button{shown,bounce,playing,rect}·audioState·sfxOn. |
| **긴급: "현재 숫자는 손대면 바로 다 그려져버리는 오류"** (학습 1~10) | `:5097~5100` 상수, `:5694` `learnCover`, `:5721` `onLearnDown`, `:5750` `onLearnMove`, `:5825` `learnInfoReadOnly` | **원인 확정**: `onLearnMove`가 포인터 이벤트마다 손가락이 실제로 이동한 거리와 무관하게 커서를 `LEARN_SEQ_AHEAD=5`점씩 밀었고, `learnCover(a,b)`가 `a>b`일 때 min/max로 구간을 뒤집어 `[b..a]`를 채워 **제자리 미세 흔들림에도 이벤트마다 최소 1점** 전진했다. 해상도가 성긴 `LEARN_PT_STEP=1.5`(num:1이 48점뿐)여서 5점≈7.5단위≈45px — 터치 이벤트 몇 개면 90% 자동완성. 옛 빌드 CDP 터치 재현: 시작점 down + 0.8px씩 24회 미세 이동 → 커버리지 **54.2%**, 0.5px씩 30회 → **66.7%**, 마우스 1.5px 흔들림 12회 → 31.3%. **수정**: `LEARN_PT_STEP 1.5→0.8`(num:1 48→89점, 전체 67~208점으로 해상도↑) · `LEARN_DOWN_PTS=2`(pointerdown은 커서~커서+1 **2점만**) · `LEARN_STEP_PTS=3`(한 이벤트 최대 3점) · `learnCover`는 `hi<lo`면 아무것도 채우지 않음 · `onLearnMove`는 **손가락 최근접점 `nr.best`가 직전(`L.lastIdx`)보다 앞으로 나아간 이벤트에서만** `min(cur+3, best+rad)`(rad=round(2.6/0.8)=3)까지 전진, 허용 거리 밖이면 `L.lastIdx=-1`로 진행 기준 초기화. |
| **번호로 색칠하기: 활성 사분면 번호만 · 라벨 겹침 0** | `:4262` `updateNumLabels`, `:156` `.num-label` CSS, `:1726·1728·1729·1733·1734·1740` nrocket 라벨, `:1754·1760·1762·1764·1766·1770` nbutterfly 라벨 | ① **활성 사분면 번호만**: 현재 사분면의 팔레트 번호(`np._quads.nums[quadIdx]`)에 해당하는 `.num-label`만 표시. 그 번호의 라벨이 활성 사분면 안(`data-q===quadIdx`)에 있으면 그 라벨만, 경계를 걸쳐 사분면 안에 라벨이 없는 번호(nfish 6 가슴지느러미, nrocket 4 창 테두리 등)는 그 번호의 라벨을 보여 **팔레트 번호 ↔ 화면 번호 1:1**. 이미 칠한 번호는 숨김, 인트로·완성 전체 보기에서는 모든 라벨(칠한 번호 제외). ② **겹침 제거**: `.num-label`에 `paint-order:stroke fill; stroke:#fff; stroke-width:5px; stroke-linejoin:round`(계산값 stroke rgb(255,255,255)/5px) + 좌표 조정 — nrocket: 창 테두리 (382,247)·바깥 불꽃 (384,655)·안쪽 불꽃 (384,604)·별 2 (640,420)·별 3 (628,176)·윗몸통 (312,326); nbutterfly: 작은 무늬 (272,344)·꽃잎 4곳 (137,116)/(695,108)/(136,629)/(699,639)·왼 위 날개 (205,345). nfish는 조정 불필요(겹침 0·영역 밖 0). |

## 2. 근거 — 헤드리스 Chromium 실측 (2027-01-01, `/workspace/tmp-phase7a/`)

테스트: `test_fairy.py`·`diff_lines.py`·`shot_before_after.py`(요정), `audit_holes.py`·`audit_num_union.py`(전수 스윕), `test_char_audio.py`(소리), `test_learn_all.py`·`probe_learn.py`·`probe_learn_touch.py`(학습), `test_number.py`·`probe_labels.py`·`audit_quad_labels.py`·`shot_number_quads.py`(번호), `test_regression.py`·`test_layout_modes.py`·`test_small_780.py`(회귀·780×360). 모든 실행 로그 `errors: []`.

### 2.1 요정(`fairy`) 몸통 색칠
- 재현(옛 빌드 `4b6233c`): `hitRegion` 그리드에서 y=382~436 가운데(x≈300~468)가 전부 소유자 없음(`.`), 턱 옆 x300~330·438~467(y336~382)도 빈틈. 프로브 13점 중 `neck_mid(384,410)`·`shoulderL(318,402)`·`shoulderR(450,402)`·`gap_chinL(318,370)`·`gap_chinR(450,370)`·`body_low(384,430)` 6점이 **paintGen 증가 없음 = 시작 불가**.
- 수정 후 같은 13점: 위 6점 모두 `painted:true`(근처 70단위 상자 5,935~9,175px 칠해짐, 얼굴 중심 50단위 상자 **0px** = 안 번짐). 드레스(9,551)·깃(6,616)·얼굴(9,524)·머리카락(9,422)·왼날개(8,471)·왕관(6,053) 그대로 동작, 배경(30,384)은 `painted:false`. 새 `목·어깨` 그리드 소유자 `C`가 y≈350~545, x≈270~498 빈틈을 덮고, 얼굴(9)·머리카락(10)·드레스(11)·깃(1)이 우선권 유지.
- 선화 무변: 옛/새 빌드의 무색 `fairy` 스테이지 내부(종이결 끄고, 1024×768 DPR2, device box (400,40)~(1720,1480)) 픽셀 차이 **0** (`cmp_fairy_old.png` = `cmp_fairy_new.png`).
- 같은 스트로크 10개(목·어깨 가로지르기 3 + 드레스·깃·머리카락·왕관·날개·얼굴): 옛 빌드는 목·어깨 상자 0px, 새 빌드 25,552px.
- 전수 빈틈 감사(자유 13종, 192×192 그리드 홀 플러드필): fairy 20,768단위²(고침), icecream 704단위²(스쿱과 콘 사이 작은 빈틈, bbox 360~408×424~452 — 선화 변경 없이 고칠 방법이 마땅치 않아 **미수정·기록만**), cat 272단위²(경계 안티에일리어싱 슬리버 1~2칸), 나머지 10종 0.

### 2.2 캐릭터 소리 (`test_char_audio.py`)
- 내장: `audioCount 16`, `b64Len 221,376`, 키 `cat·dog·rabbit·dino·fish·turtle·jelly·snail·car·rocket·train·flower·icecream·rainbow·fairy·butterfly`.
- **첫 진입**: free `fairy` 열기 → `lastEvt "enter"`, `startedKeys ["fairy"]`, `enterPlays 1`, `audioState "running"`, 재생 종료 후 `duck 0.999`(원음량 복귀).
- **소리 버튼 탭**: `calls 1→2`, `started 1→2`, `lastEvt "button"`, `lastKey "fairy"`, 직후 `bounce:true`·`animationName "charSoundBounce"`, 120ms 뒤 `playing:true`·`duck 0.239`(목표 0.187로 하강 중), 800ms 뒤 `bounce:false`, 복귀 중 `duck 0.949`.
- **연타**: 버튼 2연타(40ms 간격) → `calls +2`, `started +2`(이전 소리 즉시 정지 후 새로 시작), `playing:true`.
- **음소거 존중**: `#btnMute`로 `sfxOn:false` → 버튼 탭 `calls +1`, `started +0`, `playing:false`.
- **진행 중 쿨다운**: 새로 연 `cat`(진입 소리 후) 바로 스트로크 → `progressBlocked +1`, `calls +0`, `progressPlays 0` → **14.5초 뒤** 스트로크 → `progressPlays 1`, `lastEvt "progress:stroke"`, `started +1` → 바로 다음 스트로크 → `progressBlocked +1`, `progressPlays 1` 유지, `calls +0` ("연달아 그릴 때 1회만 울림").
- **완성**: `#btnDone` → `completePlays 1`, `lastEvt "complete:color"`, `started +1`, 950ms 뒤 `winOverlay:true`.
- **매핑 18/18**: trace `cat→cat`·`rabbit→rabbit`; drawcolor `dino→dino`·`drocket→rocket`·`dsnail→snail`; number `nfish→fish`·`nrocket→rocket`·`nbutterfly→butterfly`; free `jelly·rainbow·icecream·flower·train·car·rocket·turtle·fish·dog` 각 자기 키 — 열자마자 `lastEvt "enter"`·`lastKey` 일치.
- **버튼 위치·비겹침** (`test_layout_modes.py`, free/trace/number/drawcolor 추적 4모드 × 2해상도): 1024×768 `(14.6, 97)` **74×74px**, 780×360 `(6.8, 56.8)` **46×46px**. 보이는 `#btnBack·#btnMute·#btnDone·#btnSkip·#leftPills·#topRight·#traceColorTray·#dcBrushTray·#chipTray·#toolPanel·#colorPanel·#tracePips·#btnToolPanel·#btnColorPanel·#btnNumReplay·#stageWrap` 어느 것과도 **겹침 0**(`overlaps {}`), 스테이지(1024: x133.4~, 780: x212.5~) 밖 좌상단 열.
- **학습 모드**: `screen:"learn"` → `currentKey:null`, `buttonShown:false`, 소리 호출 0.

### 2.3 학습 숫자 1~10 (`test_learn_all.py`, 1024×768 DPR2 · `probe_learn_touch.py`)

| 숫자 | 점 수(획별) | 시작점 탭만 | 제자리 흔들기(14회 ±1.6px) | 시작→끝 점프 | 절반 따라그리기 | 끝까지 그리기 |
|---|---|---|---|---|---|---|
| 1 | 89 | 2.2% (미완성) | 2.2% | 6.7% | 53.9% | 완성 ✓ |
| 2 | 174 | 1.1% | 1.1% | 3.4% | 52.3% | 완성 ✓ |
| 3 | 188 | 1.1% | 1.1% | 3.2% | 52.1% | 완성 ✓ |
| 4 | 113 / 67 | 1.8% (2획 탭 3.0%) | 4.4% | 5.3% | 53.1% (2획 55.2%) | 완성 ✓ |
| 5 | 195 | 1.0% | 1.0% | 3.1% | 51.8% | 완성 ✓ |
| 6 | 208 | 1.0% | 1.0% | 2.9% | 51.9% | 완성 ✓ |
| 7 | 122 | 1.6% | 1.6% | 4.9% | 53.3% | 완성 ✓ |
| 8 | 116 / 124 | 1.7% (2획 1.6%) | 1.7% | 1.7% | 53.4% (2획 53.2%) | 완성 ✓ |
| 9 | 197 | 1.0% | 1.0% | 3.0% | 51.8% | 완성 ✓ |
| 10 | 87 / 169 | 2.3% (2획 1.2%) | 2.3% | 6.9% | 54.0% (2획 52.1%) | 완성 ✓ |

- 10개 모두 완성 시 `done` 저장·`voice.evt "complete"`·덕킹 0.22 유지 확인. 옛 빌드와 비교: num:1 마우스 1.5px 흔들림 12회 **31.3%→2.2%**, CDP 터치 down+0.8px×24 **54.2%→6.7%**, 0.5px×30 버스트 **66.7%→5.6%**.
- 780×360: 시작점 탭 2.2%·절반 53.9%·미완성 확인. `learnInfo()`에 `ptStep/downPts/stepPts/coverR/moveTol/startR/strokeRatio/lastBestIdx` 추가(읽기 전용).

### 2.4 번호 색칠 라벨 (`probe_labels.py`·`test_number.py`, 1024×768 DPR2)
- **겹침(마진 3단위 포함 bbox 교차)**: 옛 빌드 nrocket 2쌍 — 5(창 유리 380,300)↔2(윗몸통 380,300) ox20·oy34.4, 3(바깥 불꽃 380,620)↔4(안쪽 불꽃 380,610) ox20·oy24.4 / nbutterfly 1쌍 — 7(작은 무늬 270,340)↔3(날개 250,310) oy4.4 / nfish 0 → **수정 후 3종 모두 0쌍**.
- **라벨 스타일**: `stroke rgb(255,255,255)`, `paint-order stroke`, `stroke-width 5px`, `fill #3F4A5C`.
- **활성 사분면 1:1** (우측 팔레트 칩 ↔ 화면에 보이는 번호 집합, `test_number.py` 3종 × 4사분면 전부 일치):
  - nfish: q0 [1,2,3,6]→화면 [1,2,3,6,6] · q1 [2,3,5]→[2,2,3,3,5,5] · q2 [1,4,5]→[1,4,4,5] · q3 [1,4,6]→[1,4,4,6,6,6]
  - nrocket: q0 [1,2,4,5]→[1,2,2,4,5] · q1 [1,2,4,5]→[1,2,4,5,5] · q2 [3,4,5,6]→[3,4,5,5,6,6] · q3 [2,3,4,6]→[2,3,4,6]
  - nbutterfly: q0 [1,2,3,7]→[1,1,2,3,3,7,7] · q1 [1,2,4,7]→[1,2,4,4,7,7] · q2 [4,5,6,7]→[4,5,6,6,7] · q3 [3,5,7]→[3,5,5,5,7]
  - 인트로 전체 보기 16/16 라벨 표시, 세 그림 모두 4사분면 완주(`numAllDone:true`, 마스코트·↻ 표시) 후 **화면에 남은 번호 0**.
- 라벨 자체가 영역 밖을 스치는 잔여(흰 외곽선으로 읽힘): nrocket 창 테두리(382,247) 8점 중 6점(22단위 얇은 띠라 28px 글자가 넘침 — `crop_nrocket_ring2.png`에서 선 위에서도 또렷), 별3 1점, nbutterfly 꽃잎 2곳 1~2점. nfish 0.

### 2.5 회귀 (`test_regression.py`, `test_small_780.py`, errors 0)
- 홈 타일 5개 `drawcolor·trace·free·number·learn` 유지. 따라그리기 cat: 파트 진행→`allTraceDone`→`complete:trace`(cat)·`winOverlay`→색칠 후 `#btnDone`→`complete:color`. 그리기와 색칠 dino: Stage1 완주 `complete:trace`→Stage2→`#btnDone`→`dcFinale:true`·`complete:finale`. 번호 nrocket 2번 완료 시 유리 0·몸통 rgb(56,189,248,255). 학습 num:1 완성 체인 `startedKeys ["num-kor-1","num-1"]`, 덕킹 복귀 `duckAfter 1`. 780×360에서 free/trace/number/learn·소리 버튼 모두 오류 0.

## 3. 주요 스크린샷·로그 (`/workspace/tmp-phase7a/`)
- 요정: `fairy_before_full.png`, `fairy_after_full.png`, `fairy_before_colored.png`(목·어깨 흰 채), `fairy_after_colored.png`(목·어깨·드레스·머리카락·왕관·날개·깃 칠해짐), `cmp_fairy_old.png`/`cmp_fairy_new.png`(선화 diff 0), `fairy_neck_painted_780x360.png`
- 소리: `char_sound_button_1024x768.png`, `char_sound_button_bounce_1024x768.png`, `char_sound_button_780x360.png`, `char_sound_winoverlay_1024x768.png`
- 번호: `number_nfish_quad0_1024x768.png`, `number_nfish_intro_1024x768.png`, `number_nfish_completed_1024x768.png`, `number_nrocket_quad0_1024x768.png`, `number_nbutterfly_quad0_1024x768.png`, `crop_nrocket_ring2.png`, `number_nfish_quad0_780x360.png`
- 학습·회귀: `learn_num1_after_phase7a_1024x768.png`, `learn_num1_780x360.png`, `hub_780x360.png`, `trace_cat_780x360.png`, `regression_dino_finale_1024x768.png`, `regression_drocket_stage2_1024x768.png`
- 로그: `char_audio_result.json`, `learn_all_result.json`, `number_result.json`, `regression_result.json`

## 4. 남은 위험 · 미확인
- **실기 iPad/갤럭시 미확인**: 캐릭터 MP3 16개 디코딩·재생이 iPad Safari/Android WebView에서 실제로 들리는지, 14초 쿨다운이 체감상 시끄럽지 않은지(필요 시 `CHAR_CD_MS` 조정), 버튼 74px이 손가락에 편한지 확인 필요. `CHAR_AUDIO_B64` 221KB 추가로 첫 로딩은 늘었으나(총 ~710KB) 여전히 단일 파일.
- **icecream 미세 빈틈 704단위²**: 스쿱 3개와 콘 사이 작은 무색 영역 — 누르면 반응 없음. 선화를 바꾸지 않고는 덮기 어려워 이번에는 기록만(원하면 다음 단계에서 콘/스쿱 영역 재정의).
- **번호 라벨 흰 외곽선**: 창 테두리처럼 22단위 얇은 띠에서는 글자가 띠를 살짝 넘어 두꺼운 선 위에 얹히지만 흰 테두리로 또렷하게 읽힘(실기 가독성 확인). 경계를 걸친 번호(nfish 6, nrocket 4 등)는 활성 사분면 안에 라벨이 없어 인접 사분면 라벨(화면 창 안)을 보여 주는데, 그 부위는 기존대로 활성 사분면 사각형 밖이라 칠해지지 않는다(로직 미변경).
- **학습 빠른 드래그**: 한 이벤트 3점 상한이라 아주 빠르게 쓸면 커서가 손가락을 잠깐 뒤쫓는다(이어 그리면 됨, 자동완성은 90% 그대로). 실기 터치 샘플링(120Hz 코얼레스드)에서 체감 확인 권장.

## 5. 배포 기록 (2027-01-01)
- 커밋 **`ea1cc37`** → `phase5-draw-color` 푸시 완료 (기준 `4b6233c`).
- **GitHub Pages** run `53121509647` **success** — 라이브 `https://zlaudrhks.github.io/kids-drawing-app/` 내려받은 `index.html` **710,093B · sha256 `0a3cf620eea235885b2e7b3cb12a821e35fd2ec5e93be18989beaa4d9773e229`** = 저장소 파일과 일치 확인(`tmp-phase7a/live_pages_index_7a.html`).
- **Android APK** run `53121510870` **success** — artifact `kids-drawing-app-phase5b-apk`/prerelease `phase5b-apk`, 자산 `kids-drawing-app-phase5b.apk` **4,122,978B** (2027-01-01T09:50:19Z 갱신).
