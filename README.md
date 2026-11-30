# UIVisualization (Card Factory UI)

Unreal Engine 5.8 기반의 **Card Factory** UI 시각화 및 UMG 위젯 프로젝트입니다.

## 환경 정보

- **Engine**: Unreal Engine `5.8`
- **Project File**: `UIVisualization.uproject`
- **Enabled Plugins**:
  - `ModelingToolsEditorMode` (Editor)
  - `ModelContextProtocol`
  - `AllToolsets`

## 폴더 구조

```text
UIVisualization/
├── Config/                 # 엔진, 입력, 게임 설정 (.ini)
├── Content/
│   ├── CardFactory/        # UMG 위젯 (WBP_CF_MainGameplay, HUD, Encyclopedia, SkillTree, Settings)
│   ├── Fonts/              # UI 폰트 에셋
│   └── Sprites/            # UI 스프라이트 및 텍스처 에셋
├── Previews/               # UI 시안 미리보기 이미지 및 검수 기록 (Preview_Notes.md)
└── UIVisualization.uproject
```

## 미리보기

| 화면 | 설명 |
|---|---|
| `Previews/01_Main_Gameplay.png` | 메인 게임 화면 |
| `Previews/02_Encyclopedia.png` | 생산품 도감 팝업 |
| `Previews/03_Skill_Tree.png` | 스킬 트리 팝업 |
| `Previews/04_Settings_Controls_Demo.png` | 설정 팝업 공용 조작 부품 시연 |
| `Previews/05_Overview.png` | 전체 4화면 종합 미리보기 |

자세한 규격 및 검수 기록은 [`Previews/Preview_Notes.md`](Previews/Preview_Notes.md)를 참고하세요.

## 시작하기

1. 저장소를 클론합니다.
2. **Unreal Engine 5.8**이 설치된 환경에서 `UIVisualization.uproject`를 실행합니다.
