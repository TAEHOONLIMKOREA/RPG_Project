# 05. 구조 설계

Unreal Engine 5.8, C++와 블루프린트 기준이다. 프로젝트 이름은 `Mulmaru`, 클래스 접두사는 `Mul`.

## 설계 원칙

1. **데이터와 코드를 나눈다.** 몬스터·아이템·퀘스트·대사는 표다. 새 몬스터를 넣는 데 C++를 고치지 않는다.
2. **로직은 C++, 조립은 블루프린트.** 기반 클래스와 규칙은 C++에 두고, 블루프린트는 상속해서 에셋을 연결하고 값을 조정한다 ([01](01-tech-stack.md)).
3. **직접 참조 대신 이벤트.** UI와 퀘스트는 전투 코드를 직접 알지 못한다. 이벤트 서브시스템의 델리게이트만 듣는다.
4. **규칙은 순수 함수로.** 데미지, 경험치, 드롭 굴림은 액터와 무관한 함수로 두어 테스트할 수 있게 한다.
5. **진행 상태는 한곳에.** 저장해야 하는 값은 진행 서브시스템이 갖는다. 맵 안의 액터는 그 값을 비춰 보여 줄 뿐이다.
6. **엔진에 묶이지 않는 것을 지킨다.** 수치(CSV)와 대사(JSON)의 원본은 `SourceData/`에, 규칙은 `Rules/`에 둔다. 엔진이 바뀌어도 이것들은 남는다.

## 단계별로 만드는 것

| | 1단계 「새벽나루」 (지금) | 2단계부터 |
|---|---|---|
| 뼈대 | 게임 인스턴스, 게임 모드, 컨트롤러, 플레이어 캐릭터, NPC | 플레이어 스테이트, 캐릭터 공통 부모, 몬스터, AI 컨트롤러 |
| 서브시스템 | 이벤트, 진행, 데이터, 저장, 퀘스트, 등불 | 맵 이동 |
| 규칙 함수 | 경험치와 레벨 | 전투, 드롭, 파생 수치 |
| 그 밖 | 상호작용, 대화, 가방, 상점, 데이터 가져오기와 검증 | 어빌리티 시스템(GAS), 직업, 몬스터와 AI, 맵 전환 |

1단계에는 GAS가 없다. 레벨·경험치·닢·불씨는 진행 서브시스템의 값이고, 등 치켜들기와 상호작용은 플레이어 캐릭터의 평범한 함수다.
폴더는 아래 구조대로 두되, 2단계의 폴더(`AbilitySystem/`, `Combat/`, `Job/`, `AI/`)는 필요해질 때 만든다.

## 폴더 구조

```
game/
├─ Mulmaru.uproject
├─ Source/
│  ├─ Mulmaru/                    런타임 모듈
│  │  ├─ Core/                    게임 인스턴스, 게임 모드, 컨트롤러, 태그, 이벤트
│  │  ├─ Rules/                   순수 함수: 전투, 성장, 드롭
│  │  ├─ Data/                    표 행 구조체, 데이터 에셋 클래스, 데이터 서브시스템
│  │  ├─ AbilitySystem/           어빌리티 컴포넌트, 속성 세트, 기반 어빌리티, 계산 클래스
│  │  ├─ Character/               플레이어, 몬스터 기반, 이동
│  │  ├─ Combat/                  무기 궤적 판정, 피격 반응, 데미지 숫자
│  │  ├─ Job/                     직업 데이터와 전직 처리
│  │  ├─ AI/                      AI 컨트롤러, StateTree 태스크·조건
│  │  ├─ Inventory/
│  │  ├─ Quest/
│  │  ├─ Dialogue/
│  │  ├─ World/                   길등, 스폰 구역, 길목, 줍는 물건, 상호작용
│  │  ├─ Save/
│  │  ├─ UI/                      위젯 기반 클래스
│  │  └─ Tests/                   자동화 테스트
│  └─ MulmaruEditor/              에디터 전용: 데이터 가져오기, 검증기 (필요해질 때 추가)
├─ Content/
│  ├─ Mulmaru/
│  │  ├─ Characters/ (Player, NPC)
│  │  ├─ Monsters/
│  │  ├─ Abilities/               GA_, GE_, GC_
│  │  ├─ Jobs/                    DA_Job_Adventurer, DA_Job_Warrior
│  │  ├─ Data/                    DT_ (가져온 표)
│  │  ├─ Maps/                    L_
│  │  ├─ World/                   BP_Waylamp, BP_SpawnZone ...
│  │  ├─ Environment/             이 게임을 위해 만든 환경 에셋
│  │  ├─ UI/                      WBP_
│  │  ├─ VFX/  Audio/  Cinematics/
│  │  └─ _Temp/                   임시 에셋 (M6 끝에 비운다)
│  └─ ThirdParty/                 Fab 등에서 받은 에셋 (받은 구조 그대로)
├─ Config/
├─ Plugins/
└─ SourceData/
   ├─ Tables/                     monsters.csv, items.csv, drops.csv, levels.csv, quests.json, shops.csv
   └─ Dialogues/                  *.json
```

### 이름 규칙

| 종류 | 접두사 | 예 |
|---|---|---|
| C++ 클래스 | `AMul`, `UMul`, `FMul`, `EMul` | `AMulMonsterCharacter`, `FMulMonsterRow` |
| 블루프린트 | `BP_` | `BP_Mongdol` |
| 위젯 | `WBP_` | `WBP_Hud` |
| 어빌리티 / 효과 / 큐 | `GA_` / `GE_` / `GC_` | `GA_Cleave`, `GE_Damage`, `GC_Hit_Shell` |
| 데이터 에셋 / 표 | `DA_` / `DT_` | `DA_Job_Warrior`, `DT_Monsters` |
| 스켈레탈 / 스태틱 메시 | `SK_` / `SM_` | `SK_Mongdol`, `SM_Waylamp_A` |
| 머티리얼 / 인스턴스 / 텍스처 | `M_` / `MI_` / `T_` | `MI_Rock_Wet` |
| 애니메이션 블루프린트 / 몽타주 / 시퀀스 | `ABP_` / `AM_` / `AS_` | `AM_Warrior_Combo` |
| 나이아가라 / 사운드 | `NS_` / `MS_`, `SW_` | `NS_LampIgnite` |
| 레벨 | `L_` | `L_Town_Saebyeok` |
| 입력 액션 / 매핑 | `IA_` / `IMC_` | `IA_Attack` |

ID(표의 행 이름)는 소문자와 밑줄: `main_03`, `side_07`, `town_lamp_01`, `rice_ball`, `mongdol_ash`.
한번 배포된 ID는 바꾸지 않는다 (저장 파일이 참조한다).

## 뼈대 클래스

| 클래스 | 역할 |
|---|---|
| `UMulGameInstance` | 게임 내내 유지. 서브시스템들의 집 |
| `AMulGameMode` | 맵에 들어올 때 플레이어 배치, 진행 상태 복원 요청 |
| `AMulPlayerController` | 입력 매핑, UI 열고 닫기, 카메라 모드 |
| `AMulPlayerState` | 플레이어의 어빌리티 시스템 컴포넌트와 속성 세트를 소유 |
| `AMulCharacterBase` | 플레이어와 몬스터의 공통 부모: 어빌리티 인터페이스, 피격 반응, 사망 |
| `AMulPlayerCharacter` | 이동, 카메라, 트래버설, 상호작용, 등 치켜들기, 장비 외형 |
| `AMulNpcCharacter` | 조건에 맞는 대화 고르기, 머리 위 표시, 진행 플래그에 따른 자리와 동작 |
| `AMulMonsterCharacter` | 표의 수치로 초기화, 드롭, 스폰 구역과의 연결 |
| `AMulAIController` | StateTree 실행 |

## 서브시스템

전역 싱글턴 대신 서브시스템을 쓴다. 아래가 전부다.

| 이름 | 종류 | 책임 | 하지 않는 일 |
|---|---|---|---|
| `UMulEventSubsystem` | 게임 인스턴스 | 전역 이벤트 델리게이트 선언 | 로직, 상태 보관 |
| `UMulProgressSubsystem` | 게임 인스턴스 | 저장되는 모든 진행 데이터: 레벨, 직업, 능력치, 가방, 장비, 퀘스트, 길등, 플래그 | 화면 표시 |
| `UMulDataSubsystem` | 게임 인스턴스 | 표와 데이터 에셋을 읽어 ID로 조회 | 진행 상태 보관 |
| `UMulSaveSubsystem` | 게임 인스턴스 | 진행 데이터 ↔ 저장 파일, 버전 변환 | 게임 규칙 |
| `UMulQuestSubsystem` | 게임 인스턴스 | 이벤트를 듣고 퀘스트 목표 갱신, 완료 판정, 보상 | UI |
| `UMulTravelSubsystem` (2단계) | 게임 인스턴스 | 맵 전환, 페이드, 로딩 화면, 도착 지점 | 맵 내부 로직 |
| `UMulLampSubsystem` | 월드 | 현재 맵의 길등·안개 볼륨·주민 배치 묶음(2단계부터 스폰 구역도)을 진행 데이터에 맞춰 갱신 | 저장 |

### 이벤트

```cpp
// Core/MulEventSubsystem.h
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FMulOnMonsterKilled, FName, MonsterId, FVector, Location);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FMulOnItemAcquired, FName, ItemId, int32, Count);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FMulOnNameEvent, FName, Id);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FMulOnLevelUp, int32, NewLevel);

UCLASS()
class MULMARU_API UMulEventSubsystem : public UGameInstanceSubsystem
{
	GENERATED_BODY()

public:
	UPROPERTY(BlueprintAssignable) FMulOnMonsterKilled OnMonsterKilled;
	UPROPERTY(BlueprintAssignable) FMulOnItemAcquired OnItemAcquired;
	UPROPERTY(BlueprintAssignable) FMulOnLevelUp OnLevelUp;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnWaylampLit;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnNpcTalked;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnAreaReached;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnQuestUpdated;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnQuestCompleted;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnJobChanged;
	UPROPERTY(BlueprintAssignable) FMulOnNameEvent OnFlagSet;
};
```

퀘스트 "몽돌이 8마리 처치"는 `OnMonsterKilled`를 듣고, HUD는 속성 변화와 `OnLevelUp`을 듣는다.
몬스터 코드는 퀘스트도 HUD도 모른다.

1단계의 퀘스트가 듣는 것은 `OnNpcTalked`, `OnAreaReached`, `OnItemAcquired`, `OnWaylampLit` 넷이다. `OnMonsterKilled`와 `OnJobChanged`는 2단계에 더한다.

## 규칙 함수

액터, 컴포넌트, GAS 어느 것도 모르는 순수 함수. 테스트가 쉽고, 엔진이 바뀌어도 옮기기 쉽다.

```cpp
// Rules/MulCombatRules.h
struct FMulDamageInput
{
	float AttackPower = 0.f;
	float SkillMultiplier = 1.f;
	float TargetDefense = 0.f;
	float CritChance = 0.05f;
	float DamageTakenScale = 1.f;   // 버티기 0.3, 약점 노출 2.0 등
};

struct FMulDamageResult
{
	int32 Amount = 0;
	bool bCritical = false;
};

namespace MulCombatRules
{
	MULMARU_API FMulDamageResult ComputeDamage(const FMulDamageInput& In, FRandomStream& Rng);
	MULMARU_API float ComputeAttackPower(float WeaponAttack, float Might, float Finesse);
}

// Rules/MulProgressionRules.h
namespace MulProgressionRules
{
	MULMARU_API int32 ExpToNextLevel(int32 Level);                           // 15 * L * L + 25 * L
	MULMARU_API float MaxHealth(int32 Level, float Grit, float JobScale);
	MULMARU_API float MaxMana(int32 Level, float Wit);
}
```

무작위는 시드를 줄 수 있는 `FRandomStream` 하나를 넘겨받아 쓴다. 테스트에서 결과를 고정할 수 있다.

## 어빌리티 시스템 (GAS) — 2단계

1단계에는 쓰지 않는다. M8에서 들인다.

GAS는 "그릇"으로만 쓰고, 계산은 규칙 함수에 맡긴다. GAS 안에 공식을 흩어 놓지 않는다.

### 속성 세트

| 세트 | 속성 |
|---|---|
| `UMulVitalSet` | Health, MaxHealth, Mana, MaxMana, (메타) IncomingDamage |
| `UMulPrimarySet` | Might(힘), Finesse(재주), Wit(슬기), Grit(끈기) |
| `UMulCombatSet` | AttackPower, Defense, CritChance, MoveSpeed |

- 파생 수치(MaxHealth, AttackPower 등)는 능력치·레벨·장비·직업이 바뀔 때 다시 계산한다. 계산은 규칙 함수를 부르는 커스텀 계산 클래스에서 한다.
- 피해는 `IncomingDamage` 메타 속성으로 받아 속성 세트에서 Health에 반영하고, 사망과 피격 이벤트를 낸다.

### 어빌리티와 효과

| 종류 | 목록 |
|---|---|
| 공통 어빌리티 | `GA_MeleeCombo`, `GA_Dodge`, `GA_RaiseLantern`, `GA_UseItem`, `GA_Interact` |
| 모험가 | `GA_BigSwing` |
| 전사 | `GA_Guard` (정확히 막기 포함), `GA_Cleave`, `GA_ChargeSlash`, 패시브 `GA_SteadyCounter` |
| 몬스터 | `GA_Mongdol_Roll`, `GA_Crab_BubbleShot` ... 종마다 1~2개, 보스는 패턴마다 1개 |
| 효과 | `GE_Damage` (실행 계산 → 규칙 함수), `GE_Cooldown_*`, `GE_Cost_*`, `GE_Heal`, `GE_JobBonus_Warrior`, `GE_Invulnerable`, `GE_Stagger` |
| 큐 | `GC_Hit_*` (재질별 타격), `GC_LevelUp`, `GC_LampIgnite`, `GC_GuardBlock`, `GC_PerfectGuard` |

- 어빌리티의 기반 클래스와 판정 흐름은 C++, 개별 어빌리티는 그것을 상속한 블루프린트에서 몽타주와 수치를 연결한다.
- 재사용 대기와 소모는 효과로 처리한다. UI는 태그와 속성만 본다.

### 게임플레이 태그

```
Job.Adventurer / Job.Warrior
State.Dead / State.Stagger / State.Invulnerable / State.Guarding / State.Weakened
Ability.Attack.Melee / Ability.Skill.* / Ability.Guard / Ability.Dodge
Event.Montage.HitWindow.Begin / End / Event.Guard.Perfect
Attack.Blockable / Attack.Unblockable
Monster.Ash / Monster.Boss
Weapon.OneHand / Weapon.TwoHand
Cooldown.* / Damage.Type.*
```

### 무기 판정 흐름

1. 공격 몽타주에 판정 구간을 나타내는 노티파이를 둔다.
2. 구간 동안 무기 판정 컴포넌트가 매 프레임 무기의 두 소켓 사이를 훑는다 (이전 프레임 위치 → 현재 위치).
3. 맞은 대상은 한 번 휘두르는 동안 한 번만 기록한다.
4. 맞은 정보를 이벤트로 어빌리티에 전달 → 대상이 버티는 중인지, 약점 상태인지 확인 → `GE_Damage` 적용.
5. 맞은 재질에 맞는 큐 실행 (이펙트, 소리, 히트스톱, 카메라 흔들림).

### GAS에서 물러설 경우

GAS를 걷어 내야 한다면, 속성은 단순한 컴포넌트의 변수로, 어빌리티는 상태 머신과 몽타주로 대체한다.
규칙 함수, 표, 직업 데이터, 이벤트 서브시스템은 그대로 쓴다. 이 경계를 지키려고 공식을 GAS 밖에 둔 것이다.

## 직업 (2단계)

직업은 데이터 에셋 하나로 정의한다. 새 직업은 에셋과 어빌리티를 추가하는 것으로 끝나야 한다.

```cpp
// Job/MulJobData.h
USTRUCT(BlueprintType)
struct FMulJobAbilityGrant
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere, BlueprintReadOnly) TSubclassOf<UGameplayAbility> Ability;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) int32 UnlockLevel = 1;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FGameplayTag InputTag;       // 어느 슬롯에 놓이는가
};

UCLASS(BlueprintType)
class MULMARU_API UMulJobData : public UPrimaryDataAsset
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FName JobId;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FText DisplayName;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FGameplayTag JobTag;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FGameplayTagContainer AllowedWeaponTags;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) TArray<FMulJobAbilityGrant> Abilities;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) TArray<TSubclassOf<UGameplayEffect>> PassiveEffects;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float HealthScale = 1.f;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) TSubclassOf<UAnimInstance> AnimLayer;   // 직업별 전투 자세
	UPROPERTY(EditAnywhere, BlueprintReadOnly) TObjectPtr<UAnimMontage> ComboMontage;
};
```

**전직 처리**: 진행 데이터의 직업 ID 변경 → 이전 직업의 어빌리티와 패시브 회수 → 새 직업 것 부여(레벨 조건 확인) → 애니메이션 레이어 교체
→ 파생 수치 재계산 → `OnJobChanged` 발신. 레벨업 때도 같은 함수로 "새로 열린 어빌리티"를 부여한다.

## 몬스터와 AI (2단계)

```
BP_Mongdol  (부모: AMulMonsterCharacter)
├─ 스켈레탈 메시 + ABP_Mongdol
├─ 어빌리티 시스템 컴포넌트 + 속성 세트      표(DT_Monsters)의 수치로 초기화
├─ 무기 판정 컴포넌트                        구르기 공격의 몸통 판정
├─ 드롭 컴포넌트                             DT_Drops를 굴려 줍는 물건 생성
├─ 머리 위 HP 바 위젯
└─ AI 컨트롤러 → StateTree (ST_Monster_Melee)
```

- StateTree의 상태: 배회, 추격, 예고, 공격, 회복, 복귀. 경직과 사망은 태그로 끼어든다.
- 공통 트리 두세 개(근접형, 원거리형, 비행형)를 만들고 종마다 수치와 어빌리티만 바꾼다. 보스는 전용 트리.
- 판단에 쓰는 태스크와 조건은 C++로 만든다 (대상 찾기, 사거리 확인, 어빌리티 실행, 스폰 지점과의 거리).
- 이동은 내비게이션 메시. 비행형은 고도를 유지하는 별도 이동을 쓴다.
- 멀리 있는 몬스터는 AI 갱신 주기를 낮춘다.

## 데이터

### 표와 원본

수치의 원본은 `SourceData/Tables/`의 CSV·JSON이다. 에디터의 DataTable은 그것을 가져온 결과물이다.

```
SourceData/Tables/monsters.csv ──(tools/import_data.py)──→ Content/Mulmaru/Data/DT_Monsters
```

```cpp
// Data/MulMonsterRow.h   (행 이름 = 몬스터 ID)
USTRUCT(BlueprintType)
struct FMulMonsterRow : public FTableRowBase
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere, BlueprintReadOnly) FText DisplayName;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) int32 Level = 1;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float MaxHealth = 20.f;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float Attack = 3.f;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float Defense = 0.f;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float MoveSpeed = 200.f;      // cm/s
	UPROPERTY(EditAnywhere, BlueprintReadOnly) bool bAggressive = false;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float DetectRadius = 800.f;   // cm
	UPROPERTY(EditAnywhere, BlueprintReadOnly) int32 ExpReward = 5;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) float EmberChance = 0.f;      // 잿빛 변종과 등불나방만 0보다 크다
	UPROPERTY(EditAnywhere, BlueprintReadOnly) FName AshVariantId;
	UPROPERTY(EditAnywhere, BlueprintReadOnly) TSoftClassPtr<AMulMonsterCharacter> MonsterClass;
};
```

| 표 | 원본 | 내용 |
|---|---|---|
| `DT_Monsters` | `monsters.csv` | 위 구조체 |
| `DT_Items` | `items.csv` | 이름, 종류, 부위, 무기 태그, 공격·방어, 필요 레벨·직업, 가격, 아이콘·메시 참조 |
| `DT_Drops` | `drops.csv` | 몬스터 ID, 아이템 ID, 확률, 최소·최대 수량 |
| `DT_Levels` | `levels.csv` | 레벨별 필요 경험치 (공식의 결과를 표로도 둔다) |
| `DT_Quests` | `quests.json` | 목표 목록, 선행 조건, 보상 (중첩 구조라 JSON) |
| `DT_Shops` | `shops.csv` | 상점 ID, 아이템 ID, 입고 조건 |
| `DT_Waylamps` | `waylamps.csv` | 길등 ID, 맵, 비용, 먼저 켜져 있어야 하는 길등, 켜면 설정되는 플래그 |

1단계에서 만드는 표는 `DT_Items`(퀘스트 아이템과 소모품), `DT_Levels`, `DT_Quests`, `DT_Shops`, `DT_Waylamps`다. `DT_Monsters`와 `DT_Drops`는 2단계.

- 표가 가리키는 에셋(메시, 블루프린트 클래스, 아이콘)은 소프트 참조로 둔다. 에셋이 아직 없으면 비워 둘 수 있다.
- 열 이름과 구조체 필드 이름을 일치시킨다. [09-data-tables.md](09-data-tables.md)의 표가 사람이 읽는 판본이다.
- 직업, 어빌리티처럼 에셋 참조가 많은 것은 표가 아니라 데이터 에셋으로 둔다.

### 대사

`SourceData/Dialogues/*.json`을 원본으로 두고 가져온다.

```json
{
  "id": "hansol_register",
  "start": "greet",
  "nodes": {
    "greet": {
      "speaker": "hansol",
      "lines": ["안개를 뚫고 들어온 배는 오랜만이군.", "모험가라고? 마침 일손이 모자랐어."],
      "choices": [
        { "text": "무엇부터 할까요?", "next": "accept" },
        { "text": "잠깐 둘러보고 올게요.", "next": "later" }
      ]
    },
    "accept": {
      "speaker": "hansol",
      "lines": ["장부에 이름부터 올리지. 이건 섬 지도야. 젖지 않게 품에 넣어 둬."],
      "effects": [{ "give_item": "island_map" }, { "complete_objective": "main_02:talk_hansol" }]
    },
    "later": { "speaker": "hansol", "lines": ["그래, 멀리는 가지 말고."] }
  }
}
```

- `conditions`(플래그·퀘스트·직업에 따른 분기)와 `effects`(아이템 지급, 퀘스트 진행, 플래그 설정)를 지원한다.
- NPC는 "지금 조건에 맞는 대화 ID"를 우선순위 목록에서 고른다. 마을이 변하는 지점([03](03-world-and-story.md))은 이 목록으로 구현한다.
- 번역을 염두에 둔다면 대사 문자열에 키를 붙여 스트링 테이블로 내보낸다. 1장이 한국어만이면 그대로 둔다.

### 데이터 검증

콘텐츠가 늘수록 값어치가 커진다. M3에서 만든다.

- 퀘스트의 아이템·NPC·길등 ID, 상점의 아이템 ID가 실제로 있는가 (2단계부터 드롭 표와 몬스터 ID도)
- 소프트 참조가 가리키는 에셋이 있는가 (2단계부터 몬스터의 잿빛 변종 ID도)
- 대사의 `next`가 가리키는 노드가 있는가, 막다른 노드가 의도된 것인가
- 원본 CSV와 가져온 DataTable의 행 수가 같은가

## 저장

`USaveGame`을 상속한 클래스에 진행 데이터를 담는다. 맵 안 액터의 상태(몬스터 위치 등)는 저장하지 않는다.

```cpp
// Save/MulSaveGame.h
UCLASS()
class MULMARU_API UMulSaveGame : public USaveGame
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Version = 1;
	UPROPERTY() FDateTime SavedAt;
	UPROPERTY() float PlaySeconds = 0.f;

	UPROPERTY() FMulPlayerRecord Player;              // 레벨, 경험치, 직업 ID, 능력치, 남은 포인트, 체력·기력, 닢, 불씨
	UPROPERTY() FName MapId;
	UPROPERTY() FName RespawnId;

	UPROPERTY() TArray<FMulItemStack> Inventory;
	UPROPERTY() TMap<FName, FName> Equipment;         // 부위 → 아이템 ID
	UPROPERTY() TMap<FName, FMulQuestRecord> ActiveQuests;
	UPROPERTY() TSet<FName> CompletedQuests;
	UPROPERTY() TSet<FName> LitWaylamps;
	UPROPERTY() TSet<FName> Flags;
};
```

- 슬롯 3개. 형식이 바뀌면 `Version`을 올리고 저장 서브시스템이 옛 버전을 새 버전으로 변환한다.
- **자동 저장 시점**: 맵 전환, 퀘스트 완료, 길등 점등, 레벨업, 전직, 게임 종료. 수동 저장은 일시정지 메뉴에서.
- 저장은 비동기로 한다. 저장 중 끊김이 없어야 한다.

## 맵 전환 (2단계)

1단계는 맵이 하나라 전환이 없다. 타이틀에서 마을 레벨을 여는 것이 전부다. 아래는 사냥터가 생기는 2단계의 설계다.

맵은 지역마다 별도 레벨이다. 1장에서는 가장 단순한 방식인 레벨 열기를 쓴다.

1. 플레이어가 길목 영역에 들어가 상호작용한다.
2. 이동 서브시스템이 조작을 잠그고 화면을 어둡게 한 뒤 진행 데이터를 갱신·자동 저장한다.
3. 로딩 화면을 띄우고 새 레벨을 연다.
4. 게임 모드가 도착 지점에 플레이어를 세우고, 진행 데이터로 속성·장비·직업을 복원한다.
5. 등불 서브시스템이 길등·안개·스폰 구역을 진행 데이터에 맞춘다.
6. 화면을 밝히고 조작을 푼다. 맵 이름을 잠깐 띄운다.

- 사실적인 에셋은 로딩이 길다. 맵마다 로딩 시간을 재고, 길면 텍스처 스트리밍 설정과 에셋 구성을 손본다.
- 지역 사이를 이음매 없이 잇는 방식(레벨 스트리밍, 월드 파티션)은 1장 이후에 검토한다. 그때는 지역 사이 공간까지 만들어야 한다.
- 먼 곳의 랜드마크(옛 등대)는 각 맵에 원경용 단순 메시로 따로 둔다.

## 충돌

| 채널 / 프리셋 | 쓰는 곳 |
|---|---|
| `Pawn` (기본) | 플레이어와 몬스터의 캡슐. 서로는 겹침 처리해 밀려서 갇히지 않게 한다 |
| `Weapon` (트레이스 채널) | 무기 궤적 판정이 맞히는 대상 |
| `Interactable` (트레이스 채널) | NPC, 길등, 상자, 길목 |
| `Pickup` (오브젝트 채널) | 떨어진 아이템 |
| `Traversal` (트레이스 채널) | 넘을 수 있는 장애물, 잡을 수 있는 턱 |
| `Projectile` (오브젝트 채널) | 거품, 솔방울. 무기에 맞으면 터지거나 되돌아간다 |

1단계에 필요한 것은 `Pawn`, `Interactable`, `Traversal`이다. 카메라 스프링 암의 충돌은 기본 `Camera` 채널을 쓰고,
천막·깃발·밧줄처럼 얇은 것은 카메라를 막지 않게 설정한다.

## 코딩 규칙

- Epic의 C++ 코딩 표준을 따른다. 탭 들여쓰기, 파스칼 표기, 불리언은 `b` 접두사.
- 조정할 수치는 `UPROPERTY(EditAnywhere)`로 꺼낸다. 코드 안에 숫자를 직접 적지 않는다.
- 블루프린트에서 부를 함수만 `BlueprintCallable`로 연다. 전부 열지 않는다.
- 에셋을 코드에서 경로 문자열로 직접 불러오지 않는다. 표의 소프트 참조나 데이터 에셋으로 받는다.
- `GetPlayerCharacter(0)` 같은 "플레이어는 하나"라는 가정을 줄인다. 대상을 인자로 받는다.
- 헤더에는 전방 선언, 포함은 최소로. 컴파일 시간이 곧 작업 속도다.
- 한 클래스가 500줄을 넘으면 나눌 때가 된 것이다.

## 테스트

| 대상 | 방법 |
|---|---|
| 규칙 함수 (데미지, 경험치, 파생 수치) | 자동화 테스트. 경계값 포함 |
| 드롭 확률 | 시드를 고정해 여러 번 굴려 기대 범위 확인 |
| 가방 (추가, 쌓기, 제거, 가득 참) | 자동화 테스트 |
| 퀘스트 진행 (이벤트 → 목표 갱신 → 완료 → 보상) | 자동화 테스트. 이벤트를 직접 쏘아 검증 |
| 전직 (어빌리티 부여·회수, 수치 재계산) | 자동화 테스트 (2단계) |
| 길등 (비용, 순서 조건, 점등 뒤 플래그) | 자동화 테스트 |
| 저장 왕복, 옛 버전 변환 | 자동화 테스트 |
| 데이터 무결성 | 검증기 (에디터와 명령줄 양쪽에서 실행) |
| 맵이 열리는가, 길목이 이어지는가 | 기능 테스트 맵 (M10부터) |
| 손맛, 카메라, 난이도, 화면 | 직접 플레이, 플레이테스트 기록 |

명령줄 실행 방법은 [01-tech-stack.md](01-tech-stack.md)에 있다.

## 나중의 멀티플레이를 위해 지금 지킬 것

지금 네트워크 코드를 넣지는 않는다. 언리얼과 GAS는 복제를 기본으로 지원하므로, 아래만 지키면 길이 막히지 않는다.

1. 플레이어의 어빌리티 시스템 컴포넌트는 플레이어 스테이트에 둔다.
2. 게임 규칙은 `Rules/`의 순수 함수로 둔다.
3. 무작위는 한 곳에서만 뽑는다.
4. 진행 데이터를 바꾸는 일은 한 통로(진행 서브시스템)로만 한다.
5. "플레이어는 하나"라고 가정하는 코드를 줄인다.
