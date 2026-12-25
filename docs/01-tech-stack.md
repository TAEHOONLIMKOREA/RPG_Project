# 01. 기술 스택

## 결론부터

**Unreal Engine 5.8 + C++(시스템) + 블루프린트(콘텐츠)** 로 간다.
목표가 "아주 사실적인 3D"라면 언리얼이 맞는 선택이다. 대신 작업량·학습량·장비 요구가 크게 늘어난다. 이 문서는 그 값을 숨기지 않고 적는다.

## 왜 언리얼인가

| 이 게임에 필요한 것 | 언리얼의 기능 |
|---|---|
| 등불 하나가 주변을 실제처럼 밝힌다 | Lumen (실시간 전역 조명·반사), Virtual Shadow Maps |
| 스캔한 바위·방파제·나무를 그대로 쓴다 | Nanite (고밀도 메시), Megascans 라이브러리 |
| 잿안개가 빛을 머금고, 길등을 켜면 걷힌다 | 볼류메트릭 안개, Local Fog Volume, 빛줄기 |
| 사실적인 사람 | MetaHuman |
| 자연스러운 걷기·달리기·넘기·오르기 | Motion Matching, Game Animation Sample Project (무료 애니메이션 500여 개) |
| 직업과 스킬 | Gameplay Ability System (속성, 효과, 재사용 대기, 태그) |
| 바다 | Water 플러그인 |
| 식생과 소품 흩뿌리기 | PCG 프레임워크 |
| 연출 | Sequencer, Niagara, MetaSounds |

## 치러야 할 값

| 항목 | 내용 |
|---|---|
| 작업량 | 사실적인 에셋은 스타일라이즈드보다 몇 배 손이 간다. 만드는 사람이 한 명이면 에셋 라이브러리 의존이 필수다 ([07](07-art-and-audio.md)) |
| 학습 | C++와 언리얼 프레임워크는 진입 장벽이 높다. 처음이라면 M1~M2가 계획보다 길어진다. 가장 어려운 GAS는 전투가 들어오는 2단계로 미뤘다 |
| 무게 | 엔진 설치만 수십 GB, 프로젝트는 에셋에 따라 100 GB 가까이 간다. 빌드와 셰이더 컴파일을 기다리는 시간이 생긴다 |
| 바이너리 에셋 | 블루프린트·레벨·머티리얼은 바이너리다. Git 비교가 안 되고, Claude Code가 직접 읽거나 고칠 수 없다 |
| 로열티 | 일정 매출을 넘으면 로열티가 붙는다. 공개 전에 현재 조건을 확인한다 |

## 시작 전에 알아야 할 세 가지

### 1. UE5의 마지막 버전, 그리고 UE6

- UE 5.8은 2026년 6월에 나왔고, Epic은 이것을 **UE5의 마지막 주요 버전**이라고 밝혔다 (필요하면 5.9를 낼 여지는 남겨 둠). 이후 수정판이 5.8.4까지 나왔다.
- 2차 보도에 따르면 UE6는 블루프린트, 액터, 기존 C++ 게임플레이 프레임워크를 빼고 Verse와 Scene Graph로 옮겨 가며, 얼리 액세스는 2027년 무렵으로 거론된다. **Epic 공식 문서로 직접 확인한 내용은 아니다.** 시작 전에 공식 발표를 읽어 본다.

**이 프로젝트의 방침**

1. 1장은 **UE 5.8.x에 고정**해서 끝낸다. 진행 중에 엔진 대버전을 올리지 않는다.
2. UE6로 옮길지는 1장을 끝낸 뒤, UE6가 실제로 나와 안정된 것을 보고 정한다.
3. 옮기게 되더라도 살아남도록 **엔진과 무관한 것을 분리**해 둔다: 수치 표(CSV), 대사(JSON), 게임 규칙(순수 함수), 설계 문서, 원본 아트(`art_source/`).
   언리얼에 묶이는 것은 블루프린트, 레벨, GAS 설정이며 이 부분은 다시 만들 각오를 한다.

### 2. 맥에서의 언리얼

현재 개발 기기는 M2 Max, 메모리 64 GB, 여유 디스크 800 GB 이상이다. 사양은 충분하다. 제약은 다음과 같다.

| 항목 | 상태 (UE 5.8 문서 기준, 시작 전 재확인) |
|---|---|
| 에디터 | Apple Silicon 네이티브 지원 |
| Lumen | 지원 (소프트웨어 레이 트레이싱). 하드웨어 레이 트레이싱은 실험 단계 또는 미지원으로 문서마다 표기가 다르다 |
| Nanite, Virtual Shadow Maps | M2 이상에서 베타 |
| MetaHuman Creator | 5.7부터 맥 지원, 5.8부터 Animator도 지원 |
| Xcode | **문서가 지정한 버전만** 쓴다. 검색 시점 권장은 26.1.1, 26.4는 비호환으로 표기되어 있고, 더 새 버전에서 충돌했다는 사용자 보고가 있다 |
| Windows 빌드 | 맥에서 만들 수 없다. Windows PC가 필요하다 |
| 화질 검증 | 소프트웨어 Lumen은 반사 품질이 낮다. 최종 화질과 성능은 Windows + 레이 트레이싱 GPU에서 확인해야 정확하다 |

**권장**: 개발은 이 맥에서 시작하되, M0에서 성능 기준선을 재고([02](02-roadmap.md)), 화풍을 확정하는 M5 전까지 **Windows PC를 확보할지 결정**한다.
사실적인 PC 게임의 주 사용자는 Windows이므로 출시를 생각한다면 결국 필요하다.

### 3. 사실적인 화풍과 둘이서 하는 개발

만드는 사람은 개발자 한 사람과 Claude Code뿐이다. Claude Code는 코드와 글을 쓰지만 3D 모델, 텍스처, 애니메이션은 만들지 못한다.
그래서 모든 에셋을 직접 만들 수는 없다. 전략은 [07-art-and-audio.md](07-art-and-audio.md)에 있고, 요점은 이렇다.

- 환경: Megascans와 Fab의 스캔 에셋을 조립하고, 직접 만드는 것은 이 게임만의 랜드마크로 한정한다.
- 사람: MetaHuman.
- 움직임: Game Animation Sample Project. 전투 애니메이션 묶음은 2단계에 구매한다.
- 직접 만드는 것: 1단계에는 길등과 조합의 등, 의상 손질. 2단계부터 몬스터. 여기에 시간을 쓴다.
- **마을부터 만드는 까닭**도 여기에 있다. 마을은 조립으로 되는 것이 대부분이고, 가장 비싼 직접 제작(생물)이 없다.

## 추천 구성

| 영역 | 선택 | 메모 |
|---|---|---|
| 엔진 | Unreal Engine 5.8.x (런처 설치판) | 시작할 때의 수정판 번호로 고정 |
| 언어 | C++ + 블루프린트 | 나누는 기준은 아래 |
| 직업·스킬·수치 (2단계) | Gameplay Ability System (GAS) | 속성, 효과, 어빌리티, 태그, 큐. 직업을 늘릴 때 그대로 확장된다 |
| 입력 | Enhanced Input | 액션과 매핑 컨텍스트 |
| 이동·애니메이션 | CharacterMovementComponent, Motion Matching | Game Animation Sample Project를 출발점으로 |
| 몬스터 AI (2단계) | StateTree + NavMesh | 보스가 복잡해지면 Behavior Tree도 검토 |
| 데이터 | DataTable (CSV·JSON 원본), Primary Data Asset | 수치는 텍스트 원본에서 가져온다 |
| UI | UMG + CommonUI | 게임패드 탐색과 입력 장치별 아이콘 |
| 저장 | `USaveGame` | 버전 필드 포함 |
| 조명·렌더링 | Lumen, Nanite, Virtual Shadow Maps, TSR | 맥에서는 소프트웨어 Lumen |
| 안개·하늘·바다 | 볼류메트릭 안개, Sky Atmosphere, Volumetric Clouds, Water | 잿안개가 이 게임 화면의 핵심 |
| VFX / 오디오 / 연출 | Niagara / MetaSounds / Sequencer | |
| 사람 | MetaHuman | 플레이어와 주요 NPC |
| DCC | Blender (모델·리깅), 텍스처링 도구 (Substance 3D Painter 등) | 조각이 필요하면 ZBrush 또는 Blender 스컬프트 |
| 코드 편집 | Rider 또는 Xcode / VS Code | Rider는 언리얼 지원이 좋다 (유료, 비상업용 조건 확인) |
| 버전 관리 | Git + Git LFS | 아래 참고 |
| 테스트 | Automation 테스트, 데이터 검증 | 명령줄에서 화면 없이 실행 |

### GAS를 쓰는 이유와 물러설 지점

모험가와 전사 두 직업, 스킬 대여섯 개만 보면 GAS는 과해 보인다. 그래도 고른 이유는 재사용 대기·소모·버프·상태 이상·직업별 스킬 묶음을
직접 만들면 결국 GAS를 다시 발명하게 되고, 직업을 늘릴 계획이 있기 때문이다.

**1단계(마을)에는 GAS를 쓰지 않는다.** 전투가 없어서 필요한 값은 레벨·경험치·닢·불씨뿐이고, 진행 서브시스템의 평범한 변수로 충분하다.
GAS는 체력·기력·스킬이 생기는 2단계의 첫 마일스톤(M8)에서 들인다. 그때는 언리얼에 반년쯤 익숙해진 뒤다.

다만 GAS 때문에 M8이 2주 이상 멈춘다면 물러선다. 속성과 어빌리티를 단순한 컴포넌트로 직접 만들고,
규칙 함수(`Rules/`)는 그대로 재사용한다. 설계가 GAS에 과하게 묶이지 않게 [05](05-architecture.md)에서 경계를 정했다.

### 시작 템플릿

- **Third Person (C++) 템플릿**에서 시작한다.
- **Game Animation Sample Project**는 따로 받아 열어 보고, 로코모션과 트래버설(넘기·오르기)을 옮겨 온다.
- **Lyra** 샘플은 GAS와 UI 구조를 공부하는 참고서로만 본다. 그 위에 얹어 시작하지 않는다. 구조가 크고 깊어서 1인 프로젝트에는 짐이 된다.

## C++와 블루프린트 나누기

| C++로 | 블루프린트로 |
|---|---|
| 기반 클래스 (캐릭터, 몬스터, 어빌리티, 컴포넌트) | 기반 클래스를 상속한 콘텐츠 (`BP_Mongdol`, `GA_Cleave`) |
| 게임 규칙과 공식 | 수치 조정, 에셋 연결 |
| 서브시스템 (진행, 퀘스트, 저장, 데이터) | 애니메이션 블루프린트, 몽타주, 노티파이 배치 |
| 데이터 구조체와 표 정의 | UI 배치 (위젯 블루프린트) |
| AI 태스크와 조건 | StateTree 에셋 조립 |
| 테스트 | 레벨, 시퀀스, 머티리얼, 이펙트 |

**원칙: 로직은 글자로, 조립은 에디터에서.** 로직이 C++에 있어야 비교·검토·테스트가 되고 Claude Code가 다룰 수 있다.
블루프린트에는 "무엇을 연결하고 어떤 값으로 조정했는가"만 남긴다. 블루프린트 그래프가 화면 두 장을 넘으면 C++로 옮길 때가 된 것이다.

## 설치 (macOS)

1. **Xcode**: Epic의 macOS 개발 요구 사항 문서에서 5.8.x용 권장 버전을 확인하고 그 버전을 받는다. App Store의 최신판을 그냥 설치하지 않는다.
   옛 버전은 Apple 개발자 사이트의 다운로드 페이지에서 받는다. 설치 후 한 번 실행해 추가 구성 요소를 설치한다.
2. **Epic Games Launcher** → Unreal Engine 5.8.x 설치. 기본 위치는 `/Users/Shared/Epic Games/UE_5.8`.
3. **Git LFS**: `brew install git-lfs && git lfs install`
4. **Blender**: `brew install --cask blender`
5. **코드 편집기**: Rider 또는 VS Code. 프로젝트 파일은 엔진의 스크립트로 생성한다.
6. Fab에서 **Game Animation Sample Project**를 받아 별도 폴더에 둔다.

설치에만 반나절이 걸린다. 첫 실행 때의 셰이더 컴파일도 길다.

## 저장소 구성

```
RPGGameProject/
├─ docs/                계획·설계 문서 (이 폴더)
├─ game/                언리얼 프로젝트
│  ├─ Mulmaru.uproject
│  ├─ Source/           C++
│  ├─ Content/          에셋 (바이너리)
│  ├─ Config/           .ini
│  ├─ Plugins/
│  └─ SourceData/       수치·대사 원본 (CSV, JSON) — 엔진과 무관하게 살아남는 것
├─ art_source/          .blend, 조각 파일, 원본 텍스처, 음악 프로젝트
├─ tools/               데이터 가져오기·검증 스크립트 (Python)
├─ CLAUDE.md
├─ README.md
├─ .gitignore
└─ .gitattributes
```

프로젝트 이름은 `Mulmaru`, C++ 클래스 접두사는 `Mul`로 한다. 내부 구조는 [05-architecture.md](05-architecture.md)를 따른다.

### .gitignore

```gitignore
# Unreal
game/Binaries/
game/Intermediate/
game/Saved/
game/DerivedDataCache/
game/Build/
game/Plugins/*/Binaries/
game/Plugins/*/Intermediate/

# 프로젝트 파일 (엔진 스크립트로 다시 생성)
*.xcworkspace
*.xcodeproj
*.sln
.vs/
.idea/
game/.vscode/

# OS·도구
.DS_Store
*.blend1
```

### .gitattributes (Git LFS)

```gitattributes
*.uasset filter=lfs diff=lfs merge=lfs -text
*.umap   filter=lfs diff=lfs merge=lfs -text
*.blend  filter=lfs diff=lfs merge=lfs -text
*.fbx    filter=lfs diff=lfs merge=lfs -text
*.png    filter=lfs diff=lfs merge=lfs -text
*.tga    filter=lfs diff=lfs merge=lfs -text
*.exr    filter=lfs diff=lfs merge=lfs -text
*.wav    filter=lfs diff=lfs merge=lfs -text
*.psd    filter=lfs diff=lfs merge=lfs -text
```

### 버전 관리에서 주의할 것

- **용량**: 사실적인 에셋은 크다. 원격 저장소의 LFS 용량과 요금을 먼저 확인한다. 받은 스캔 에셋 중 쓰지 않는 것은 커밋하지 않는다.
- **바이너리 충돌**: `.uasset`은 병합이 안 된다. 혼자 작업하면 문제가 적지만, 같은 에셋을 두 브랜치에서 고치지 않는다.
- **레벨**: 레벨의 액터를 파일 하나씩으로 나누는 기능(One File Per Actor)을 켜면 커밋이 잘게 나뉜다.
- **Fab 에셋**: 받은 폴더 구조를 바꾸지 않고 `Content/ThirdParty/` 아래에 둔다. 갱신과 라이선스 추적이 쉬워진다.
- 팀이 생기면 Perforce 같은 잠금 기반 도구를 검토한다.

## 프로젝트 초기 설정

| 설정 | 값 | 이유 |
|---|---|---|
| 전역 조명·반사 | Lumen | 등불 표현의 핵심 |
| 그림자 | Virtual Shadow Maps | Nanite와 짝 |
| Nanite | 켬 | 스캔 에셋 사용 |
| 안티에일리어싱·업스케일 | TSR | 내부 해상도를 낮춰 성능 확보 |
| 목표 성능 | 개발 기기에서 30 fps 이상, 목표 사양(Windows, 중급 레이 트레이싱 GPU)에서 1440p 60 fps | M0에서 실제로 재서 조정 |
| 단위 | 1 단위 = 1 cm (언리얼 기본) | 문서의 미터 값은 ×100 |
| 플러그인 | CommonUI, Pose Search(모션 매칭), Chooser, Water, PCG, MetaHuman, Data Validation | M0에서 켠다. Gameplay Abilities와 StateTree는 2단계(M8)에 |
| 입력 | Enhanced Input, 액션 이름은 [08](08-ui-ux.md) | |
| 충돌 | 커스텀 채널과 프리셋은 [05](05-architecture.md) | |
| 글꼴 | Pretendard 또는 Noto Sans KR (OFL) | 한글 |

## 명령줄

Claude Code가 빌드하고 테스트하려면 에디터를 열지 않고 실행하는 명령이 필요하다. 경로와 옵션은 설치 후 한 번 확인해 `CLAUDE.md`에 고정한다.

```bash
UE="/Users/Shared/Epic Games/UE_5.8"
PROJ="$PWD/game/Mulmaru.uproject"

# 프로젝트 파일 생성
"$UE/Engine/Build/BatchFiles/Mac/GenerateProjectFiles.sh" -project="$PROJ" -game

# 에디터 타깃 빌드 (C++ 컴파일 오류 확인)
"$UE/Engine/Build/BatchFiles/Mac/Build.sh" MulmaruEditor Mac Development "$PROJ"

# 자동화 테스트 (화면 없이)
"$UE/Engine/Binaries/Mac/UnrealEditor-Cmd" "$PROJ" \
  -ExecCmds="Automation RunTests Mulmaru" \
  -unattended -nullrhi -nopause -testexit="Automation Test Queue Empty" -log

# 에디터 Python 스크립트 실행 (예: CSV → DataTable 다시 가져오기)
"$UE/Engine/Binaries/Mac/UnrealEditor-Cmd" "$PROJ" -run=pythonscript -script="$PWD/tools/import_data.py"
```

## Claude Code와 함께 작업하는 방식

언리얼에서는 "글자로 된 것"과 "에디터에서만 만질 수 있는 것"의 경계가 분명하다. 그 경계에 맞춰 일을 나눈다.

| Claude Code가 하는 일 | 개발자가 에디터에서 하는 일 |
|---|---|
| C++ 클래스와 서브시스템 (2단계에는 어빌리티·속성·효과 계산) | 블루프린트 자식 클래스 만들기와 에셋 연결 |
| 규칙 함수와 자동화 테스트 | 레벨 배치, 조명, 안개, 머티리얼 |
| `SourceData/`의 CSV·JSON 작성과 갱신 | 에셋 고르기, 받기, 조립 |
| 대사와 퀘스트 글의 초안 | 애니메이션 블루프린트, 시퀀서 연출 |
| 데이터 가져오기·검증 Python 스크립트 | 위젯 배치와 스타일 |
| `.ini` 설정, 빌드 오류 해결 | 손맛·화면 조정 (값은 `UPROPERTY`로 노출) |
| 문서 갱신 | 플레이, 플레이테스트, 최종 판단 |

**Claude Code가 하지 못하는 일**

- 3D 모델, 텍스처, 애니메이션, 음악을 만드는 일
- 블루프린트, 레벨, 머티리얼처럼 바이너리로 저장되는 에셋을 직접 읽거나 고치는 일 (MCP 플러그인이 쓸 만하면 일부 달라질 수 있다)
- 게임을 직접 플레이하고 느끼는 일. 화면은 스크린샷을 건네면 의견을 낼 수 있다

그래서 **에디터 작업은 전부 개발자의 시간**이고, 이것이 일정의 병목이다. 설계는 에디터에서 할 일을 줄이는 쪽으로 잡았다:
수치와 대사는 텍스트 원본에서 가져오고, 로직은 C++에 두고, 블루프린트는 연결과 조정만 한다.

- **흐름**: 요청 → C++ 작성 → 명령줄 빌드로 컴파일 확인 → 테스트 실행 → 에디터를 열어 블루프린트 연결과 플레이 확인 → 느낀 점 전달.
- **에디터에서 한 작업을 알려 준다.** Claude Code는 블루프린트 안을 볼 수 없다. "BP_Waylamp에 점광원과 점화 이펙트를 붙였다"처럼 한 줄로 남기거나,
  에셋 목록을 텍스트로 내보내는 스크립트를 `tools/`에 둔다.
- **MCP 플러그인**: UE 5.8에는 Claude 같은 모델을 프로젝트에 연결하는 MCP 플러그인이 실험 단계로 들어 있다.
  에디터 안의 에셋을 다룰 수 있게 될 가능성이 있으므로 M0에서 한번 시험해 본다. 실험 기능이니 핵심 흐름을 여기에 의존하지는 않는다.
- `CLAUDE.md`에는 엔진 버전, 위 명령, 폴더·이름 규칙, C++/블루프린트 경계, 오리지널리티 원칙을 적는다.

## 참고 링크

시작 전에 직접 읽어 볼 것.

- [Unreal Engine 5.8 출시 발표](https://www.unrealengine.com/news/unreal-engine-5-8-is-now-available)
- [Unreal Engine 5.8 릴리스 노트](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes)
- [macOS 개발 요구 사항 (Xcode·macOS 버전, 기능 지원 표)](https://dev.epicgames.com/documentation/en-us/unreal-engine/macos-development-requirements-for-unreal-engine)
- [State of Unreal 2026 요약](https://www.unrealengine.com/news/state-of-unreal-2026-top-news-from-the-show)
- [Game Animation Sample Project 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/game-animation-sample-project-in-unreal-engine)
- [MetaHuman 하드웨어 요구 사항](https://dev.epicgames.com/documentation/metahuman/hardware-requirements)
- UE6 관련 2차 보도 (공식 확인 필요): [The Future of Unreal Engine 6](https://gamefromscratch.com/the-future-of-unreal-engine-6/)
- Megascans 무료 전환 보도 (Fab에서 조건 확인 필요): [Quixel Megascans free again](https://digitalproduction.com/2026/11/13/quixel-megascans-free-again)
