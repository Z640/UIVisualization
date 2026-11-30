# CARD FACTORY — 통합 미리보기 검수 및 미확정 사항 기록

## 1. 자료 확인 / 제작 범위
- 입력 ZIP: CRC 오류 없음, 실제 파일 132개 = 승인 PNG 110개 + 규격서 15개(v1.2 및 배치 02~15) + 참고 이미지 3개 + 프롬프트 1개 + CSV 1개 + README 2개.
- 배치 01은 별도 문서가 없으며 v1.2 부록의 v1.1 원문 8·11절 기준. 입력 프롬프트 및 상세 규격의 배치·크기·상태·마진을 적용. 참고 화면 3개를 열어 확인.
- 승인 PNG 110/110개: 작업 후 해상도, 모드, SHA-256 관리표 및 입력 ZIP 원본 바이트 일치. 기존 에셋 재생성/수정 0개.
- 실제 사용한 승인 에셋 66종(나머지는 해당 장면에서 필요 없는 상태/기능으로 미사용). Python Pillow 알파 합성, 비례 축소, 9-slice, 회전과 클리핑만 사용. 승인 배경은 그대로 사용하고 다른 참고 이미지 자체는 최종 화면에 합성하지 않음. 이미지 생성 AI 미사용.
- 5개 PNG 모두 실제 1920×1080, RGBA 8bit, sRGB 청크, 전체 알파 255. 종합 화면 각 사분면은 각 화면을 960×540으로 비례 축소한 실제 픽셀과 완전 일치. 전체 UI의 정적 합성이지 게임/UMG 구현 및 최종 승인이 아님.

## 2. 서체
| 역할 | 승인 서체 | 실제 적용 | 판정 |
|---|---|---|---|
| 카드 제목/수량/보조 문구/팩 문자 | 도현체 Regular | Noto Sans CJK KR Bold (실제 Bold 파일, 인위적 획 추가 없음) | 대체 |
| 일반 UI 본문 | 나눔스퀘어 Regular | NanumSquare Regular (NanumSquareR.ttf) | 일치 |
| 일반 UI 강조 | 나눔스퀘어 Bold | NanumSquare Bold (NanumSquareB.ttf) | 일치 |
| 팝업/패널 제목, 중요 수치 | 나눔스퀘어 ExtraBold | NanumSquare Bold (NanumSquareB.ttf) | 대체 |

폰트 파일은 입력 ZIP에 없음. 작업 환경의 설치 글꼴 확인 결과 도현체/나눔스퀘어 ExtraBold 미확보. 이 두 역할은 대체 서체로만 시연. 규격서 UMG Size 숫자를 래스터 폰트 px로 직접 해석(28→28px 등), DPI/UMG의 실제 pt·크기와 일치한다고 주장하지 않음. 배치 사양의 각 텍스트 역할에 따른 크기를 사용했고 보조 문구 등 미지정 항목은 영역에 맞춰 시연 크기 적용. 모든 렌더 텍스트의 bounding box를 지정 텍스트 영역과 비교한 결과 초과 0개. 원본 참고 화면보다 일부 글자와 아이콘의 시각적 크기가 작아 보일 수 있음; 실제 서체로 재검수 권장. 폰트 파일 자체는 결과에 포함하지 않음.

## 3. 화면별 적용 및 미확정 요소

### A — 메인 게임 화면
- HUD (30,20,140,96), 배지 (130,8,44,44), 재화 (1428,20,240,84), 스킬 (1688,18,96,88), 설정 (1804,18,96,88), 보관함 (10,136,388,932), 정보 패널 (1438,170,472,630) 모두 승인 좌표 적용.
- 보관함 카드 128×160, x44/204, y372/544/716/888, 행 간격 12. 필터 81×44, 간격 8, 카드 슬롯 72. 자원 탭 및 전체 필터 선택. 접기 버튼 위치 미확정으로 생략. 스크롤 손잡이 길이 138px는 시연값.
- 스택 A (550,210), 판매 (904,258), 스택 B (490,638), 가공 (810,680), 출력 예시 (1130,680), 200×250 제목 60, 스택 중첩 62. 스택 제목만 노출되고 최하단 전체가 보이도록 순서대로 합성. 메인 판매/가공 아이콘 112 슬롯은 안내문구와 겹치지 않도록 제목 아래 10px로 이동.
- 스택 A 선택 상태는 우측 정보 패널로 나타냄. 스택 전체 링 방식은 미확정이므로 링 생략; 단일 카드 링도 스택의 위쪽 제목을 가릴 수 있어 생략. 연결선 Normal 3px/화살표 12px, 포트 미노출(드래그나 연결 중이 아닌 예시). 화살표 좌표와 연결선 길이는 카드 사이에 배치한 시연값. 실제 연결 판정이 아님.
- 출력 철판 예시 카드 내부 점선 166×159, 카드 내부 (17,74); + 48px 슬롯, 중심 (100,153.5)에서 정수 픽셀 반올림. 카드 제목/마스터 그대로 유지. 구리→철판은 원본 시연 배치일 뿐 실제 레시피가 아님.
- 상세 스택 (1470,300), 152×190, 중첩 47; 48px 제목 아이콘, 상태 캡슐 112×40, 수량 조작부 (1486,690)/(1562,690)/(1798,690) 규격 적용. 1,240/2개/1개/가동 중은 예시. 상태 판단과 수량 조작은 미구현.
- Point 슬롯 48×48 위치 (1355,916), 권장 표시 핫스폿 (5.5,4.5), 화면 좌표 (1360.5,920.5) 추정. 커서 배치 위치는 예시; 팝업에서는 메인 커서 제거 후 합성. Pinch는 표시하지 않음.

### B — 생산품 도감
- 메인 배경 위 실제 오버레이를 1회 합성(89/255=34.902%). 팝업 (360,140,1200,800), 좌 (388,252,448,660), 우 (852,252,680,660). 목록 행 390×64, 8px 간격 7행. 검색/필터/스크롤 지정 위치 유지. 분류 버튼 폭 76/108/84/124px(간격 8) 및 스크롤 손잡이 128px는 시연값.
- 철/철판 선택/구리/미발견 4행; 자물쇠 별도. 철판 신규 배지 시연, 확인 및 해제 로직 미정. 진행도 3/139 예시. Track 420×28, Fill 416×24, (1002,188)에 폭 9px로 왼쪽 클리핑. 실제 전체 생산품 수 미확정.
- 상세 카드 (876,284,152,190), 이름/분류, 설명, 제작 정보 규격의 구역 유지. 원본 설명 '철을 가공해 만든 판재. 다양한 제작과 조합에 사용되는 기본 가공품이다.' 가공→철판은 설명용 레시피 예시. 분류 및 제작정보 캡슐, 120×150 시연 제작 카드 2장과 연결 화살표는 지정 영역 내 선택한 위치/크기.

### C — 스킬 트리
- 팝업 (80,70,1760,940), 탐색 (112,192,1220,786), 상세 (1360,192,448,786), 중심 (722,585). 해금 카드 96×120, 팩 104×132, 상세 팩 156×198, 선택 링 118×146(팩 중심 일치). 14개 예시 노드, 최소 중심 거리 184.53px. 실제 그래프 아님.
- 해금 예시 생산/철/판매, 직접 연결 미개봉 팩만 정보 공개(구리/가공/석탄/조합/분류), 나머지 6개는 중립 미공개 '?' 표시. 먼 미공개 노드 표시 자체는 시연 선택, 실제 표시 범위 미정. 연결선은 상태별 실제 PNG를 3px로 늘리고 회전했으며 화살표 없음.
- 기능·자원 Top/Body는 원본 208×264 동일 좌표에 합성한 후 한 번에 축소. 원본 레이어 겹침 알파 픽셀 기능/자원 각각 0/0개, Unknown 대비 합성 알파 불일치 0/0개. 미개봉 정적 상태만 보여 주며 개봉 효과 및 파티클은 제외.
- 가공 카드팩 선택, 개봉 버튼(시연), 조건·비용 '미확정' 표시. 재화 1,240은 표시 예시. 실제 해금 관계·경제·조건을 확정하지 않음. 줌/중앙 복귀 3개 버튼의 위치는 승인된 전체 영역 안에서 시연용으로 배분. 줌 기능 미구현.

### D — 설정 팝업 공용 조작 부품 시연
- 팝업 (560,240,800,600), 내부 여백 32, 제목 34px, 닫기 56×56. 설정 항목 미정 문구 명시. 토글 예시 ON/OFF (80×40), 공용 손잡이 32×32 위치 중심 x20/x60, y20. 슬라이더 예시 0/50/100% (320×24), 채움 316×20, 손잡이 이동 중심 x16~304, y12; 트랙보다 4px씩 돌출. 채움은 비율에 따라 클리핑. 일반 버튼 높이 52. 시연 부품 배치 좌표는 확정 설정 화면이 아님. 음량/해상도 등 임의 항목 추가하지 않음.

## 4. 공통 기술 및 시각 검수
| 항목 | 결과 |
|---|---|
| 입력 132개 / 관리표 110개 / CRC | PASS |
| 승인 PNG 원본 바이트 110개 보존 | PASS |
| 결과 5개 PNG 1920×1080 RGBA/sRGB / 전체 불투명 | PASS |
| 배경 실제 승인 PNG 직접 사용 | PASS |
| 원본 비율 유지 | 카드·아이콘·팩 비례 축소(정수 반올림); 가변 스트립만 길이 조정 |
| 9-slice | 원본 패널 Main/Outer/Work·Detail 마진 52/44/36, 버튼 24, 입력 28, 도감 행 24; 표시 모서리 1/2로 보존; 스크롤 상하20/좌우0, 캡슐 가로44/세로0 적용. Pillow 정적 9-slice이며 Slate 실측 미검증 |
| 색상/알파 | 승인 원본 색상 그대로, 틴트 없음. 축소·회전·AA 및 알파 합성의 혼합색은 정상 |
| 카드 비율/제목/스택 중첩 | 지정 크기·좌표 적용, 화면 육안 검수 완료 |
| 텍스트 잘림 | 지정 영역 bbox 초과 0; 축소본에서 시각 확인, 실제 서체 가독성 보류 |
| 팝업 뒤 오버레이 | 승인 원본 RGBA(0,0,0,89) 전 픽셀 확인, 한 번만 합성 |
| 2×2 비교 | 4화면 각각 960×540 픽셀과 동일 |
| 실제 UMG, DPI, 스크롤, 입력, 포트, 게이지, 개봉 애니메이션 | 미검증 |
| 도현체 및 ExtraBold 실물 적용 | 미검증(대체) |
| 사용자의 최종 화면 승인 | 대기 |

육안 검수에서는 제목 잘림, 의도하지 않은 카드·패널 중첩, 명백한 UI 잔상은 발견하지 못함. 모든 곡선의 외곽선 두께/모서리 반경을 출력 전체에서 전수 측정한 것은 아님. 배치 05/06/13의 예외 승인 및 배치 15 가려진 지형 복원의 한계는 v1.2에 따른 원본 속성으로 유지. 참고 화면 대비 정확한 4:5 카드, 규격 좌표 및 단색 마스터의 차이가 보이는 것은 승인된 실제 에셋 적용 결과임. 다음 검수에서는 실제 도현체/나눔스퀘어 ExtraBold를 적용하고 1920 및 1280 DPI에서 시각적 크기와 간격을 확인할 것을 권장. 스킬 트리와 설정 화면은 별도로 확정할 필요가 있음.

## 5. 결과 PNG 파일 검수
| 파일 | 바이트 | SHA-256 |
|---|---:|---|
| 01_Main_Gameplay.png | 1543113 | `7842128546c692381441134f9e3318c6d465a827c386dffa1bbe44ae9a1359d8` |
| 02_Encyclopedia.png | 781460 | `32eadd98b63bd049a65e27b67a2733bf0b7c98d61fce28d6caa1d685ac6b06b7` |
| 03_Skill_Tree.png | 434017 | `7790abd465f6f2e79500196835f34630a9548654e2fb23fb894b65c1f3760d1b` |
| 04_Settings_Controls_Demo.png | 1077846 | `dd20bee5860a8a6964b327ebc6532fdb71da919c3770f7e7e5611def821dcfe0` |
| 05_Overview.png | 1283841 | `ddbe4813dda5207a1d9f030faff7f8e729e38ef8701ffc89160f7127f1f45416` |

## 6. 실제 합성 파일 및 배치 좌표 기록
좌표는 X,Y,W,H (표시 px). 연결선 회전의 경우 X1,Y1,X2,Y2. 같은 화면에서 동일 파일 반복 사용을 모두 기록. B/C/D에는 A의 메인 화면 합성(커서 제외)이 바탕으로 재사용됨.

### A — 메인
| 사용 승인 PNG | X | Y | W | H | 방식 |
|---|---:|---:|---:|---:|---|
| T_CF_BG_Main.png | 0 | 0 | 1920 | 1080 | direct |
| T_CF_Panel_Outer.png | 30 | 20 | 140 | 96 | 9-slice (44, 44) |
| T_CF_Panel_Outer.png | 1428 | 20 | 240 | 84 | 9-slice (44, 44) |
| T_CF_Panel_Outer.png | 1688 | 18 | 96 | 88 | 9-slice (44, 44) |
| T_CF_Panel_Outer.png | 1804 | 18 | 96 | 88 | 9-slice (44, 44) |
| T_CF_HUD_Book.png | 60 | 28 | 80 | 80 | resize/direct |
| T_CF_HUD_Coin.png | 1444 | 38 | 48 | 48 | resize/direct |
| T_CF_HUD_Skill.png | 1704 | 30 | 64 | 64 | resize/direct |
| T_CF_HUD_Gear.png | 1820 | 30 | 64 | 64 | resize/direct |
| T_CF_HUD_Badge.png | 130 | 8 | 44 | 44 | resize/direct |
| T_CF_Panel_Outer.png | 10 | 136 | 388 | 932 | 9-slice (44, 44) |
| T_CF_Button_General_Normal.png | 30 | 156 | 170 | 60 | 9-slice (24, 24) |
| T_CF_Button_Resource_Normal.png | 208 | 156 | 170 | 60 | 9-slice (24, 24) |
| T_CF_Input_Normal.png | 30 | 232 | 348 | 48 | 9-slice (28, 28) |
| T_CF_Icon_Search.png | 38 | 240 | 32 | 32 | resize/direct |
| T_CF_Button_Filter_Resource_Normal.png | 30 | 296 | 81 | 44 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 119 | 296 | 81 | 44 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 208 | 296 | 81 | 44 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 297 | 296 | 81 | 44 | 9-slice (24, 24) |
| T_CF_Card_Resource.png | 44 | 372 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Iron.png | 72 | 435 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 204 | 372 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_IronPlate.png | 232 | 435 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 44 | 544 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Copper.png | 72 | 607 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 204 | 544 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_CopperPlate.png | 232 | 607 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 44 | 716 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Coal.png | 72 | 779 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 204 | 716 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Steel.png | 232 | 779 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 44 | 888 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Wood.png | 72 | 951 | 72 | 72 | resize/direct |
| T_CF_Card_Resource.png | 204 | 888 | 128 | 160 | resize/direct |
| T_CF_Icon_Resource_Lumber.png | 232 | 951 | 72 | 72 | resize/direct |
| T_CF_Scroll_Track.png | 358 | 372 | 18 | 676 | 9-slice (0, 20) |
| T_CF_Scroll_Thumb_Normal.png | 358 | 374 | 18 | 138 | 9-slice (0, 20) |
| T_CF_Card_Function.png | 550 | 210 | 200 | 250 | resize/direct |
| T_CF_Card_Resource.png | 550 | 272 | 200 | 250 | resize/direct |
| T_CF_Card_Function.png | 550 | 334 | 200 | 250 | resize/direct |
| T_CF_Card_Function.png | 904 | 258 | 200 | 250 | resize/direct |
| T_CF_Icon_Function_Sell.png | 948 | 328 | 112 | 112 | resize/direct |
| T_CF_Link_Line_Normal.png | 758 | 382 | 137 | 3 | resize/direct |
| T_CF_Link_Arrow_Normal.png | 886 | 377 | 12 | 12 | resize/direct |
| T_CF_Card_Function.png | 490 | 638 | 200 | 250 | resize/direct |
| T_CF_Card_Resource.png | 490 | 700 | 200 | 250 | resize/direct |
| T_CF_Card_Function.png | 490 | 762 | 200 | 250 | resize/direct |
| T_CF_Card_Function.png | 810 | 680 | 200 | 250 | resize/direct |
| T_CF_Icon_Function_Processing.png | 854 | 750 | 112 | 112 | resize/direct |
| T_CF_Card_Resource.png | 1130 | 680 | 200 | 250 | resize/direct |
| T_CF_Card_Inner_Dashed.png | 1147 | 754 | 166 | 159 | resize/direct |
| T_CF_Icon_Plus_Placeholder.png | 1206 | 810 | 48 | 48 | resize/direct |
| T_CF_Link_Line_Normal.png | 698 | 804 | 103 | 3 | resize/direct |
| T_CF_Link_Arrow_Normal.png | 792 | 799 | 12 | 12 | resize/direct |
| T_CF_Link_Line_Normal.png | 1018 | 804 | 103 | 3 | resize/direct |
| T_CF_Link_Arrow_Normal.png | 1112 | 799 | 12 | 12 | resize/direct |
| T_CF_Panel_Outer.png | 1438 | 170 | 472 | 630 | 9-slice (44, 44) |
| T_CF_Icon_Stack.png | 1462 | 195 | 48 | 48 | resize/direct |
| T_CF_Divider.png | 1462 | 266 | 424 | 2 | resize/direct |
| T_CF_Card_Function.png | 1470 | 300 | 152 | 190 | resize/direct |
| T_CF_Card_Resource.png | 1470 | 347 | 152 | 190 | resize/direct |
| T_CF_Card_Function.png | 1470 | 394 | 152 | 190 | resize/direct |
| T_CF_Divider.png | 1644 | 363 | 242 | 2 | resize/direct |
| T_CF_Divider.png | 1644 | 433 | 242 | 2 | resize/direct |
| T_CF_Stack_Status_Active.png | 1774 | 445 | 112 | 40 | resize/direct |
| T_CF_Divider.png | 1462 | 608 | 424 | 2 | resize/direct |
| T_CF_Button_General_Normal.png | 1486 | 690 | 64 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Minus.png | 1502 | 706 | 32 | 32 | resize/direct |
| T_CF_Input_Normal.png | 1562 | 690 | 224 | 64 | 9-slice (28, 28) |
| T_CF_Button_General_Normal.png | 1798 | 690 | 64 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Plus.png | 1814 | 706 | 32 | 32 | resize/direct |
| T_CF_Cursor_Point.png | 1355 | 916 | 48 | 48 | resize/direct |

### B — 도감
| 사용 승인 PNG | X | Y | W | H | 방식 |
|---|---:|---:|---:|---:|---|
| T_CF_Overlay_Dim.png | 0 | 0 | 1920 | 1080 | resize/direct |
| T_CF_Panel_Main.png | 360 | 140 | 1200 | 800 | 9-slice (52, 52) |
| T_CF_HUD_Book.png | 388 | 166 | 64 | 64 | resize/direct |
| T_CF_Progress_Track.png | 1000 | 186 | 420 | 28 | resize/direct |
| T_CF_Progress_Fill.png | 1002 | 188 | 416 | 24 | clip 9 |
| T_CF_Button_General_Normal.png | 1476 | 162 | 56 | 56 | 9-slice (24, 24) |
| T_CF_Icon_Close.png | 1488 | 174 | 32 | 32 | resize/direct |
| T_CF_Panel_Detail.png | 388 | 252 | 448 | 660 | 9-slice (36, 36) |
| T_CF_Panel_Detail.png | 852 | 252 | 680 | 660 | 9-slice (36, 36) |
| T_CF_Input_Normal.png | 404 | 268 | 416 | 48 | 9-slice (28, 28) |
| T_CF_Icon_Search.png | 412 | 276 | 32 | 32 | resize/direct |
| T_CF_Button_Filter_Resource_Normal.png | 404 | 328 | 76 | 40 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 488 | 328 | 108 | 40 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 604 | 328 | 84 | 40 | 9-slice (24, 24) |
| T_CF_Button_Filter_General_Normal.png | 696 | 328 | 124 | 40 | 9-slice (24, 24) |
| T_CF_Row_Encyclopedia_Normal.png | 404 | 384 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Resource_Iron.png | 416 | 390 | 52 | 52 | resize/direct |
| T_CF_Row_Encyclopedia_Selected.png | 404 | 456 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Resource_IronPlate.png | 416 | 462 | 52 | 52 | resize/direct |
| T_CF_HUD_Badge.png | 748 | 470 | 36 | 36 | resize/direct |
| T_CF_Row_Encyclopedia_Normal.png | 404 | 528 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Resource_Copper.png | 416 | 534 | 52 | 52 | resize/direct |
| T_CF_Row_Encyclopedia_Locked.png | 404 | 600 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Lock.png | 426 | 616 | 32 | 32 | resize/direct |
| T_CF_Row_Encyclopedia_Locked.png | 404 | 672 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Lock.png | 426 | 688 | 32 | 32 | resize/direct |
| T_CF_Row_Encyclopedia_Locked.png | 404 | 744 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Lock.png | 426 | 760 | 32 | 32 | resize/direct |
| T_CF_Row_Encyclopedia_Locked.png | 404 | 816 | 390 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Lock.png | 426 | 832 | 32 | 32 | resize/direct |
| T_CF_Scroll_Track.png | 802 | 384 | 18 | 512 | 9-slice (0, 20) |
| T_CF_Scroll_Thumb_Normal.png | 802 | 386 | 18 | 128 | 9-slice (0, 20) |
| T_CF_Card_Resource.png | 876 | 284 | 152 | 190 | resize/direct |
| T_CF_Icon_Resource_IronPlate.png | 910 | 359 | 85 | 85 | resize/direct |
| T_CF_Divider.png | 1048 | 350 | 460 | 2 | resize/direct |
| T_CF_Label_Capsule.png | 1048 | 370 | 80 | 40 | resize/direct |
| T_CF_Divider.png | 876 | 480 | 632 | 2 | resize/direct |
| T_CF_Divider.png | 876 | 588 | 632 | 2 | resize/direct |
| T_CF_Label_Capsule.png | 876 | 608 | 144 | 40 | 9-slice (44, 0) |
| T_CF_Card_Function.png | 876 | 680 | 120 | 150 | resize/direct |
| T_CF_Icon_Function_Processing.png | 902 | 739 | 67 | 67 | resize/direct |
| T_CF_Card_Resource.png | 1052 | 680 | 120 | 150 | resize/direct |
| T_CF_Icon_Resource_IronPlate.png | 1078 | 739 | 67 | 67 | resize/direct |
| T_CF_Link_Line_Normal.png | 1006 | 753 | 37 | 3 | resize/direct |
| T_CF_Link_Arrow_Normal.png | 1034 | 748 | 12 | 12 | resize/direct |
| T_CF_Divider.png | 1192 | 680 | 2 | 150 | resize/direct |

### C — 스킬 트리
| 사용 승인 PNG | X | Y | W | H | 방식 |
|---|---:|---:|---:|---:|---|
| T_CF_Overlay_Dim.png | 0 | 0 | 1920 | 1080 | resize/direct |
| T_CF_Panel_Main.png | 80 | 70 | 1760 | 940 | 9-slice (52, 52) |
| T_CF_HUD_Skill.png | 112 | 94 | 64 | 64 | resize/direct |
| T_CF_Panel_Outer.png | 1480 | 94 | 240 | 64 | 9-slice (44, 44) |
| T_CF_HUD_Coin.png | 1492 | 102 | 48 | 48 | resize/direct |
| T_CF_Button_General_Normal.png | 1752 | 94 | 56 | 56 | 9-slice (24, 24) |
| T_CF_Icon_Close.png | 1764 | 106 | 32 | 32 | resize/direct |
| T_CF_Panel_Work.png | 112 | 192 | 1220 | 786 | 9-slice (36, 36) |
| T_CF_Panel_Detail.png | 1360 | 192 | 448 | 786 | 9-slice (36, 36) |
| T_CF_Skill_Line_Unlocked.png | 722 | 585 | 505 | 490 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unlocked.png | 722 | 585 | 910 | 710 | endpoints; 3px rotated |
| T_CF_Skill_Line_Revealed.png | 722 | 585 | 710 | 370 | endpoints; 3px rotated |
| T_CF_Skill_Line_Revealed.png | 722 | 585 | 947 | 450 | endpoints; 3px rotated |
| T_CF_Skill_Line_Revealed.png | 505 | 490 | 307 | 389 | endpoints; 3px rotated |
| T_CF_Skill_Line_Revealed.png | 505 | 490 | 466 | 721 | endpoints; 3px rotated |
| T_CF_Skill_Line_Revealed.png | 910 | 710 | 1110 | 780 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 710 | 370 | 480 | 275 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 947 | 450 | 961 | 266 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 947 | 450 | 1172 | 362 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 466 | 721 | 267 | 645 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 466 | 721 | 686 | 842 | endpoints; 3px rotated |
| T_CF_Skill_Line_Unknown.png | 1110 | 780 | 1260 | 570 | endpoints; 3px rotated |
| T_CF_Card_Function.png | 674 | 525 | 96 | 120 | resize/direct |
| T_CF_Icon_Function_Production.png | 695 | 572 | 54 | 54 | resize/direct |
| T_CF_Card_Resource.png | 457 | 430 | 96 | 120 | resize/direct |
| T_CF_Icon_Resource_Iron.png | 478 | 477 | 54 | 54 | resize/direct |
| T_CF_Card_Function.png | 862 | 650 | 96 | 120 | resize/direct |
| T_CF_Icon_Function_Sell.png | 883 | 697 | 54 | 54 | resize/direct |
| T_CF_Pack_Resource_Body.png + T_CF_Pack_Resource_Top.png | 658 | 304 | 104 | 132 | same-canvas composite then resize |
| T_CF_Pack_Ring.png | 888 | 377 | 118 | 146 | resize/direct |
| T_CF_Pack_Function_Body.png + T_CF_Pack_Function_Top.png | 895 | 384 | 104 | 132 | same-canvas composite then resize |
| T_CF_Pack_Resource_Body.png + T_CF_Pack_Resource_Top.png | 255 | 323 | 104 | 132 | same-canvas composite then resize |
| T_CF_Pack_Function_Body.png + T_CF_Pack_Function_Top.png | 414 | 655 | 104 | 132 | same-canvas composite then resize |
| T_CF_Pack_Function_Body.png + T_CF_Pack_Function_Top.png | 1058 | 714 | 104 | 132 | same-canvas composite then resize |
| T_CF_Pack_Unknown.png | 909 | 200 | 104 | 132 | resize/direct |
| T_CF_Pack_Unknown.png | 1120 | 296 | 104 | 132 | resize/direct |
| T_CF_Pack_Unknown.png | 215 | 579 | 104 | 132 | resize/direct |
| T_CF_Pack_Unknown.png | 634 | 776 | 104 | 132 | resize/direct |
| T_CF_Pack_Unknown.png | 1208 | 504 | 104 | 132 | resize/direct |
| T_CF_Pack_Unknown.png | 428 | 209 | 104 | 132 | resize/direct |
| T_CF_Button_General_Normal.png | 132 | 894 | 64 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Minus.png | 148 | 910 | 32 | 32 | resize/direct |
| T_CF_Button_General_Normal.png | 212 | 894 | 64 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Plus.png | 228 | 910 | 32 | 32 | resize/direct |
| T_CF_Button_General_Normal.png | 292 | 894 | 64 | 64 | 9-slice (24, 24) |
| T_CF_Icon_Center.png | 308 | 910 | 32 | 32 | resize/direct |
| T_CF_Skill_Line_Unlocked.png | 874 | 942 | 26 | 3 | resize/direct |
| T_CF_Skill_Line_Revealed.png | 1022 | 942 | 26 | 3 | resize/direct |
| T_CF_Skill_Line_Unknown.png | 1170 | 942 | 26 | 3 | resize/direct |
| T_CF_Pack_Function_Body.png + T_CF_Pack_Function_Top.png | 1506 | 272 | 156 | 198 | same-canvas composite then resize |
| T_CF_Divider.png | 1388 | 574 | 392 | 2 | resize/direct |
| T_CF_Divider.png | 1388 | 692 | 392 | 2 | resize/direct |
| T_CF_Button_Positive_Normal.png | 1388 | 874 | 392 | 76 | 9-slice (24, 24) |

### D — 설정
| 사용 승인 PNG | X | Y | W | H | 방식 |
|---|---:|---:|---:|---:|---|
| T_CF_Overlay_Dim.png | 0 | 0 | 1920 | 1080 | resize/direct |
| T_CF_Panel_Main.png | 560 | 240 | 800 | 600 | 9-slice (52, 52) |
| T_CF_Button_General_Normal.png | 1272 | 264 | 56 | 56 | 9-slice (24, 24) |
| T_CF_Icon_Close.png | 1284 | 276 | 32 | 32 | resize/direct |
| T_CF_Divider.png | 592 | 336 | 736 | 2 | resize/direct |
| T_CF_Panel_Detail.png | 592 | 404 | 736 | 326 | 9-slice (36, 36) |
| T_CF_Toggle_On.png | 1216 | 432 | 80 | 40 | resize/direct |
| T_CF_Control_Thumb.png | 1260 | 436 | 32 | 32 | resize/direct |
| T_CF_Divider.png | 616 | 487 | 680 | 2 | resize/direct |
| T_CF_Toggle_Off.png | 1216 | 504 | 80 | 40 | resize/direct |
| T_CF_Control_Thumb.png | 1220 | 508 | 32 | 32 | resize/direct |
| T_CF_Divider.png | 616 | 559 | 680 | 2 | resize/direct |
| T_CF_Slider_Track.png | 976 | 578 | 320 | 24 | resize/direct |
| T_CF_Control_Thumb.png | 976 | 574 | 32 | 32 | resize/direct |
| T_CF_Slider_Track.png | 976 | 628 | 320 | 24 | resize/direct |
| T_CF_Slider_Fill.png | 978 | 630 | 316 | 20 | clip 158 |
| T_CF_Control_Thumb.png | 1120 | 624 | 32 | 32 | resize/direct |
| T_CF_Slider_Track.png | 976 | 678 | 320 | 24 | resize/direct |
| T_CF_Slider_Fill.png | 978 | 680 | 316 | 20 | clip 316 |
| T_CF_Control_Thumb.png | 1264 | 674 | 32 | 32 | resize/direct |
| T_CF_Button_General_Normal.png | 1108 | 752 | 220 | 52 | 9-slice (24, 24) |

## 7. 출력 ZIP
최종 PNG 5개와 이 문서만 포함(6개). 원본 승인 에셋, 미리보기 중간 파일, 폰트 파일 제외. CRC 및 파일 목록 검수 통과.
